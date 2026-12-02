# Problem 8: GCP Terraform Plan Policy Checker

A small Python guardrail that reads a Terraform JSON plan and blocks selected risky Google Cloud Storage changes before deployment.

## The problem

A Terraform plan can be valid and still propose a bucket with public access, missing ownership labels, or an IAM grant to a public principal. These issues should be visible before anyone applies the plan.

## The solution

`check_plan.py` checks planned managed resources for three rules:

1. Cloud Storage buckets set `public_access_prevention = "enforced"`.
2. Buckets have nonempty `environment` and `owner` labels.
3. Bucket IAM members, bindings, and policies do not grant access to `allUsers` or `allAuthenticatedUsers`.

The checker reports every finding in one run. Values it cannot verify fail closed, and resources being deleted are skipped. It reads a local JSON file; it does not connect to Google Cloud or apply infrastructure.

## Try the examples

The checker uses only Python's standard library. The synthetic examples run with Python 3.9 or newer and do not require a Google Cloud project.

```bash
python check_plan.py examples/pass-plan.json
# PASS: GCP storage policy checks passed

python check_plan.py examples/fail-plan.json
# Reports three policy violations; exits with status 1
```

Run the automated checks with:

```bash
python -m unittest discover -s tests -v
```

GitHub Actions runs the tests and both sample plans on pushes and pull requests.

## Check a generated plan

The example Terraform configuration is in `examples/main.tf`. After configuring your Google Cloud credentials and supplying a project and unique bucket name, create and inspect a plan:

```bash
terraform -chdir=examples init
terraform -chdir=examples plan -var="project_id=YOUR_PROJECT_ID" \
  -var="bucket_name=GLOBALLY_UNIQUE_BUCKET_NAME" -out=tfplan
terraform -chdir=examples show -json tfplan > plan.json
python check_plan.py plan.json
```

This workflow stops at plan inspection. It does not run `terraform apply`. Saved plans and JSON output can contain sensitive values; keep them local and do not commit them. [Terraform `terraform show -json` documentation](https://developer.hashicorp.com/terraform/cli/commands/show)

## Project layout

- `check_plan.py` — policy checker and command-line entry point.
- `tests/` — focused policy and input checks.
- `examples/` — Terraform configuration and passing/failing fixtures.
- `.github/workflows/ci.yml` — offline checks on GitHub Actions.
- `DESIGN.md` — problem statement, rules, architecture, and boundaries.
- `PRODUCTION_LEVEL_ADJUSTMENTS.md` — proposed real-plan CI flow and safeguards.
- `presentation/` — editable slides and presentation script.

## References

- [Terraform plan JSON output](https://developer.hashicorp.com/terraform/cli/commands/show)
- [Cloud Storage public access prevention](https://cloud.google.com/storage/docs/public-access-prevention)
- [Google Cloud IAM principals](https://cloud.google.com/iam/docs/principals-overview)
- [Terraform Google Cloud Storage bucket resource](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/storage_bucket)
