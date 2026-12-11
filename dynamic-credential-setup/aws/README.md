# Setup Terrakube Dynamic Credentials (AWS)

## Requirements

Make sure to mount your public and private key to the API container as explained [here](https://docs.terrakube.io/user-guide/workspaces/dynamic-provider-credentials#generate-public-and-private-key)

> Mare sure the private key is in ***"pkcs8"*** format

Validate the following endpoints are working:

- https://terrakube-api.mydomain.com/.well-known/jwks
- https://terrakube-api.mydomain.com/.well-known/openid-configuration

Set terraform variables using: ***"variables.auto.tfvars"***

```terraform
terrakube_token = "TERRAKUBE_PERSONAL_ACCESS_TOKEN"
terrakube_api_hostname = "TERRAKUBE-API.MYCLUSTER.COM"
terrakube_federated_credentials_audience="aws.workload.identity"
terrakube_organization_name="simple"
terrakube_workspace_name = "dynamic-workspace-aws"
aws_region = "us-east-1"
```

> To generate the API token check [here](https://docs.terrakube.io/user-guide/organizations/api-tokens)

Run Terraform apply to create all the federated credential setup in GCP and a sample workspace in terrakube for testing

To test the following terraform code can be used:


```terraform
terraform {

  cloud {
    organization = "terrakube_organization_name"
    hostname = "terrakube-api.mydomain.com"

    workspaces {
      name = "terrakube_workspace_name"
    }
  }
}

provider "aws" {


}

# The role created by this setup is scoped by the terrakube:workspace session tag,
# so it can only access the prefix that matches the workspace name.
# The bucket "my-terrakube-bucket" is expected to already exist.
resource "aws_s3_object" "example" {
  bucket  = "my-terrakube-bucket"
  key     = "dynamic-workspace-aws/example.txt"
  content = "hello from terrakube dynamic credentials"
}
```

## Session tags (ABAC)

The AWS web identity token issued by Terrakube can also carry AWS session tags. This lets you scope IAM roles with `aws:PrincipalTag` (attribute-based access control) instead of creating one role per workspace.

Session tags are opt-in. They are only added when the workspace sets the `ENABLE_AWS_SESSION_TAGS` environment variable to `true`. This is required because emitting session tags needs `sts:TagSession` in the role trust policy; without it `AssumeRoleWithWebIdentity` fails. Leaving the variable unset keeps the token unchanged, so existing workspaces are not affected. Each tag value must be the name itself, so Terrakube never rewrites a name to fit: rewriting would let `prod#eu` and `prod,eu` share the tag `prod_eu`. An organization, workspace or project name gets a tagged token only if it is 1 to 256 characters of letters, digits, spaces and `_ . / = + @ -`, and not only spaces; otherwise Terrakube issues no token. AWS also allows `:` in tag values, but a name containing `:` never gets dynamic credentials, because `:` separates the parts of the token subject.

The following tags are sent as transitive principal tags:

- `terrakube:org` - organization name
- `terrakube:workspace` - workspace name
- `terrakube:project` - project name (only when the workspace belongs to a project)
- `terrakube:run_phase` - `"plan"` or `"apply"` (when the instance enables run phases and the workspace sets `ENABLE_DYNAMIC_CREDENTIALS_RUN_PHASE=true` or enables the provider with `TFC_AWS_PROVIDER_AUTH=true` or `TFC_AWS_PROVIDER_AUTH_<tag>=true`)

Two things are required in the role trust policy:

- The `sts:TagSession` action must be allowed, otherwise the assume call fails.
- A `ForAllValues:StringEquals` condition on `aws:TagKeys` restricts which tag keys are accepted. This prevents Terrakube from setting any tag key other than the ones listed. The `main.tf` in this folder already applies this guardrail:

The `main.tf` in this folder trusts only the subject of its own workspace:

```json
"Action": [
  "sts:AssumeRoleWithWebIdentity",
  "sts:TagSession"
],
"Condition": {
  "StringEquals": {
    "terrakube-api.mydomain.com:aud": "aws.workload.identity",
    "terrakube-api.mydomain.com:sub": "organization:my-org:workspace:my-workspace"
  },
  "ForAllValues:StringEquals": {
    "aws:TagKeys": [
      "terrakube:org",
      "terrakube:workspace",
      "terrakube:project",
      "terrakube:run_phase"
    ]
  }
}
```

Once the tags are set, you can reference them in permission policies. For example, this policy (used in `main.tf`) allows access only to the S3 prefix that matches the caller workspace:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "arn:aws:s3:::my-terrakube-bucket/${aws:PrincipalTag/terrakube:workspace}/*"
    }
  ]
}
```

The subject joins names with `:`, so Terrakube issues no credentials when an organization or workspace name contains `:`. The same applies to a project name when the project is part of the subject. Otherwise a workspace named `prod:run_phase:apply` would get the subject of the `prod` workspace's apply phase. Such a job fails with an error that names the field to rename.

To share one role across every workspace of an organization, you can relax the subject to `"StringLike": { "...:sub": "organization:my-org:workspace:*" }`. Then any workspace in the organization, including one created later, can assume the role, and only the `terrakube:workspace` tag in the permission policy separates them. Use it only when every policy attached to the role is scoped by that tag.

You can also restrict the accepted tag values (not only the keys) with `aws:RequestTag/<key>` in the trust policy if you want to pin a role to a specific organization or workspace.

## Separating Plan and Apply Identities (`run_phase`)

You can give plan steps a read-only IAM role while reserving write permissions for apply and destroy steps:

1. Ensure the instance-level kill switch `DynamicCredentialRunPhaseEnabled` (`io.terrakube.dynamic.credentials.run-phase.enabled`) is `true` (its default).
2. On the workspace, set:
   - `ENABLE_DYNAMIC_CREDENTIALS_RUN_PHASE=true` — when set strictly to `"true"` (case-insensitive; other values such as `no` or `off` leave it disabled), appends `:run_phase:<phase>` (`:run_phase:plan` or `:run_phase:apply`) to the JWT `sub` claim and adds `terrakube:run_phase` to AWS session tags (when `ENABLE_AWS_SESSION_TAGS=true`).
   - `WORKLOAD_IDENTITY_ROLE_AWS_PLAN` — the read-only IAM role ARN used for `plan` steps (falls back to `WORKLOAD_IDENTITY_ROLE_AWS` when unset).
3. Enforce the phase in your AWS IAM trust policies (without this, a plan step token could still assume the apply role if the apply role accepts both phases):
   - **Plan role trust condition**: `"StringEquals": { "<host>:sub": "organization:<org>:workspace:<ws>:run_phase:plan" }` (or `"aws:RequestTag/terrakube:run_phase": "plan"` with `ENABLE_AWS_SESSION_TAGS=true`).
   - **Apply role trust condition**: `"StringEquals": { "<host>:sub": "organization:<org>:workspace:<ws>:run_phase:apply" }` (or `"aws:RequestTag/terrakube:run_phase": "apply"` with `ENABLE_AWS_SESSION_TAGS=true`).

Terrakube also injects `TERRAKUBE_RUN_PHASE` and `TF_VAR_terrakube_run_phase` (`"plan"` or `"apply"`) into every step of a workspace with dynamic credentials enabled. `terraformApply`, `terraformDestroy`, and `customScripts` steps that follow an apply or destroy step in the same flow receive `"apply"`; `terraformPlan`, `terraformPlanDestroy`, `policyEvaluation`, and pre-apply or standalone `customScripts` steps receive `"plan"`. Note that `TeamPlanJob` still allows users with plan-only rights to queue templates that include an apply step without approval; the separation protects plan steps of admin-controlled templates, and enforcement relies on the IAM trust policy.

### Multiple AWS providers in one workspace

Terrakube writes one AWS shared config file per enabled tag. The tag suffix in each workspace environment variable is the exact key in `var.tfc_aws_dynamic_credentials.aliases`. In this example, `hub` uses separate plan and apply roles, and `central_dev` uses one role for both phases.

```dotenv
TFC_AWS_PROVIDER_AUTH_hub=true
TFC_AWS_PLAN_ROLE_ARN_hub=arn:aws:iam::111111111111:role/terraform-plan
TFC_AWS_APPLY_ROLE_ARN_hub=arn:aws:iam::111111111111:role/terraform-apply
TFC_AWS_PROVIDER_AUTH_central_dev=true
TFC_AWS_RUN_ROLE_ARN_central_dev=arn:aws:iam::222222222222:role/terraform
```

Declare the workspace input and select a file for each provider. Regional providers for the same account can share a tag:

```hcl
variable "tfc_aws_dynamic_credentials" {
  type = object({
    default = object({ shared_config_file = string })
    aliases = map(object({ shared_config_file = string }))
  })
}

provider "aws" {
  alias               = "hub"
  region              = "us-east-1"
  shared_config_files = [var.tfc_aws_dynamic_credentials.aliases["hub"].shared_config_file]
  allowed_account_ids = ["111111111111"]
}

provider "aws" {
  alias               = "hub_west"
  region              = "us-west-2"
  shared_config_files = [var.tfc_aws_dynamic_credentials.aliases["hub"].shared_config_file]
  allowed_account_ids = ["111111111111"]
}

provider "aws" {
  alias               = "central_dev"
  region              = "us-east-2"
  shared_config_files = [var.tfc_aws_dynamic_credentials.aliases["central_dev"].shared_config_file]
  allowed_account_ids = ["222222222222"]
}
```

An alias-only workspace needs only tagged auth flags. To configure a default provider as well, set `TFC_AWS_PROVIDER_AUTH=true`, configure its untagged role variables, and use `var.tfc_aws_dynamic_credentials.default.shared_config_file`. An existing Terrakube workspace can keep its native AWS role and audience settings for the default entry while adding tagged aliases. Configure each provider through its shared config file when using aliases. Process-wide AWS credentials can take precedence over the files.

Terrakube resolves each setting from its tag-specific variable, then from the corresponding `TFC_DEFAULT_AWS_*` variable. For each enabled tag it selects the current phase's role, falling back to the run role. When the instance disables run phases, it uses the run role. An enabled configuration with no matching role stops dispatch. To override the default audience of `aws.workload.identity`, set `TFC_AWS_WORKLOAD_IDENTITY_AUDIENCE_<tag>` for one configuration or `TFC_DEFAULT_AWS_WORKLOAD_IDENTITY_AUDIENCE` for all of them.

Use the Terrakube OIDC issuer in each AWS account. Pin each role's trust policy to its configured audience and the workspace and phase as described above. Tagged configurations enable the phase suffix automatically when the instance enables run phases. For project-only subjects, use the workspace and phase request tags with `ENABLE_AWS_SESSION_TAGS=true`. Deploy the API and executor changes together.
