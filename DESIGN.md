# Design: GCP Terraform Plan Policy Checker

## Problem

Terraform previews infrastructure changes, but a valid plan can still propose a Cloud Storage bucket that allows public access, omits basic ownership labels, or grants access to a public IAM principal. The challenge is to catch those conditions before an apply step.

## Goal

Read the JSON representation of a Terraform plan and return a clear pass or fail result for a small, explicit set of Cloud Storage policies.

## Scope

- Input is a complete plan JSON file produced by `terraform show -json`.
- The checker inspects planned managed resources in `resource_changes`.
- It checks direct bucket configuration and the supported bucket IAM resource types.
- It reports all findings in one run.
- It does not create a plan, call Google Cloud, or apply changes.

## Policy rules

| Planned resource | Rule |
| --- | --- |
| `google_storage_bucket` | `public_access_prevention` must be `enforced`. |
| `google_storage_bucket` | `environment` and `owner` labels must be present and nonempty. |
| `google_storage_bucket_iam_member` | The member must be known and must not be `allUsers` or `allAuthenticatedUsers`. |
| `google_storage_bucket_iam_binding` | The members must be known and must not include either public principal. |
| `google_storage_bucket_iam_policy` | The policy must be readable and must not grant either public principal. |

Google defines `allUsers` as anyone on the internet and `allAuthenticatedUsers` as users and service accounts authenticated with a Google Account. [Google Cloud IAM principal types](https://cloud.google.com/iam/docs/principals-overview)

The checker requires the bucket setting itself to be `enforced`. Google Cloud can also apply public access prevention through inherited organization policy, but this example does not resolve the effective organization, folder, or project policy. [Cloud Storage public access prevention](https://cloud.google.com/storage/docs/public-access-prevention)

## Architecture

```mermaid
flowchart LR
    HCL[Terraform configuration] --> Plan[Terraform plan file]
    Plan --> JSON[terraform show -json]
    JSON --> Checker[check_plan.py]
    Checker -->|0: pass| CI[CI check succeeds]
    Checker -->|1: policy findings| Block[CI check fails]
    Checker -->|2: invalid input| Fix[Fix command or plan JSON]
    CI -. separate review and approval .-> Apply[Possible apply step]
```

The dashed apply path is a deployment boundary, not an action performed by this repository. The current GitHub Actions workflow tests the checker against local fixtures; it does not create or apply cloud infrastructure.

## Decision flow

1. Load the plan and require a `resource_changes` list.
2. Skip data resources and resources whose only action is deletion.
3. Read the planned `after` values for supported resource types.
4. Add a finding for each missing, unsafe, or uncheckable value.
5. Return all findings to the command-line entry point.

Unknown values fail closed because the checker cannot prove that they satisfy the policy. Delete-only resources are skipped because they will not remain after the plan is applied.

## Result codes

| Exit code | Meaning |
| ---: | --- |
| `0` | No checked policy violations were found. |
| `1` | One or more policy violations were found. |
| `2` | The command or input plan was invalid. |

## Verification

The passing fixture demonstrates an enforced bucket with both labels and no public IAM principal. The failing fixture contains three findings: public access prevention is not enforced, the `owner` label is missing, and an IAM member is `allUsers`.

```bash
python check_plan.py examples/pass-plan.json
python check_plan.py examples/fail-plan.json
python -m unittest discover -s tests -v
```

The tests cover the sample plans, delete-only changes, unknown values, IAM bindings and policies, and malformed plan input. GitHub Actions runs these offline checks.

## Limits and safety

- The policy set is intentionally narrow; it is not a complete GCP security audit.
- It checks explicit bucket settings and selected bucket IAM resource types. It does not evaluate inherited organization policy, ACLs, or every way data could be exposed.
- Production deployments may need exceptions for buckets intentionally serving public content.
- Terraform plan files and JSON output can contain sensitive values. Keep generated files local and out of version control.
- Review the resulting plan separately; this checker does not approve or apply infrastructure.
