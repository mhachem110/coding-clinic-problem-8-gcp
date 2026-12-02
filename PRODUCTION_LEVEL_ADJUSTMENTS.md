# Production-Level Adjustments

## Current workflow

The current GitHub Actions workflow runs the unit tests and the committed sample plans. It does not authenticate to Google Cloud, create a Terraform plan, export plan JSON, or apply infrastructure. The sample JSON files are fixtures for demonstrating the checker.

This document describes a production direction. It does not mean that the live-plan workflow is already implemented.

## Proposed CI flow

Add the following steps after configuring Terraform and authenticating the runner to Google Cloud:

1. Initialize the real Terraform root module.
2. Create a saved plan in the runner's temporary directory.
3. Export the saved plan to JSON in that same temporary directory.
4. Run `check_plan.py` against the temporary JSON file.
5. Stop the job on policy findings; keep any later approval and apply in a separate protected deployment step.

For this repository's example configuration, the Bash command sequence would look like this:

```bash
plan_dir="$(mktemp -d "$RUNNER_TEMP/problem-8.XXXXXX")"
trap 'rm -rf "$plan_dir"' EXIT

terraform -chdir=examples init -input=false
terraform -chdir=examples plan \
  -input=false \
  -var="project_id=$PROJECT_ID" \
  -var="bucket_name=$BUCKET_NAME" \
  -out="$plan_dir/tfplan"
terraform -chdir=examples show -json "$plan_dir/tfplan" > "$plan_dir/plan.json"
python check_plan.py "$plan_dir/plan.json"
```

Replace `examples` and the input variables with the Terraform root and variables used by the real deployment. The checker accepts a JSON file path, so CI writes the JSON to a temporary file before invoking it. A policy finding returns exit code `1`, which fails this real-plan check step.

## Authentication and permissions

- Authenticate the runner before Terraform commands. Prefer the organization's approved short-lived identity approach, such as Google Cloud Workload Identity Federation with GitHub Actions OIDC, instead of storing a long-lived service-account key in the repository.
- Grant the plan job only the Google Cloud and remote-state permissions it needs. Do not give this pre-deployment check permission to apply changes.
- Keep the workflow's GitHub token permissions narrow. If OIDC is used, add only the identity-token permission required by the authentication step.
- Do not make Google Cloud credentials or saved plans available to untrusted fork pull requests. Restrict credentialed plan runs to trusted events and protect changes to the workflow.

## Keep plan data private

Saved plans and JSON exports can contain sensitive values. Keep both files in temporary runner storage, do not commit them, and do not print the full JSON or upload it as a public workflow artifact. The cleanup trap above removes the temporary files when the script exits. The repository `.gitignore` also excludes common local plan files as a backstop.

## Keep review and apply separate

Make the policy check a required CI status check before merge or deployment. A later deployment job should require the policy check and any required human approval. If the deployment uses the saved plan from CI, protect that artifact and apply only the plan that was reviewed; do not expose it to untrusted pull-request code.

## Confirm the policy scope

Before adopting this checker for production, decide whether its explicit rules match the organization's policy. The current code checks bucket public-access prevention, the `environment` and `owner` labels, and public principals in the supported bucket IAM resources. It does not resolve inherited organization policy, check ACLs, or cover every GCP resource type. Add and test any required rules before making the check a required gate.

Keep the synthetic fixtures and unit tests as fast offline checks. Add sanitized examples of real Terraform plan JSON only when they contain no sensitive data.

## References

- [Terraform `plan` command and saved plans](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Terraform `show -json` output](https://developer.hashicorp.com/terraform/cli/commands/show)
- [Google Cloud Workload Identity Federation for deployment pipelines](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines)
