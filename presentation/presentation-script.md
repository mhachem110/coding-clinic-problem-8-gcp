# Presentation Script: GCP Terraform Plan Policy Checker

- **Problem:** Coding Challenge 8
- **Target length:** 10–12 minutes, followed by trainer questions
**Deck:** `problem-8-gcp-plan-policy.pptx`

## Slide 1 — GCP Terraform Plan Policy Checker

**Time: 0:00–0:30**

> “I’m presenting my solution to Problem 8. It is a small policy checker for Terraform plans that catches selected unsafe Google Cloud Storage settings before deployment.”

## Slide 2 — The risk in a valid plan

**Time: 0:30–1:45**

> “Terraform tells us what infrastructure it plans to change. A plan can still be technically valid while proposing a bucket with public access, missing ownership labels, or a public IAM grant.
>
> This matters because those issues are easier to catch before the proposed changes are applied. Public access prevention is intended to protect Cloud Storage data from accidental exposure, and principals such as `allUsers` can represent anyone on the internet.”

Reference: [Cloud Storage public access prevention](https://cloud.google.com/storage/docs/public-access-prevention) and [Google Cloud IAM principals](https://cloud.google.com/iam/docs/principals-overview).

## Slide 3 — The proposed guardrail

**Time: 1:45–2:45**

> “The solution is a small Python checker placed after a Terraform plan is created and before an apply decision. It reads the plan’s JSON representation, checks a few explicit rules, and reports all findings together.
>
> A clean result exits with code zero. Policy violations exit with code one, so a CI job can fail. Invalid command input or plan JSON exits with code two. The example operates on local files and does not apply infrastructure.”

## Slide 4 — Architecture

**Time: 2:45–4:00**

> “This diagram shows the flow. Terraform configuration is planned into a saved plan file. `terraform show -json` turns that plan into machine-readable JSON. The checker reads its resource changes and returns a status.
>
> In a pipeline, a successful check can be one requirement before a separate review and approval step. This repository’s GitHub Actions workflow checks the fixtures and unit tests; it does not connect to a live GCP project or run an apply.”

Reference: [Terraform `terraform show` command](https://developer.hashicorp.com/terraform/cli/commands/show).

## Slide 5 — Policies enforced

**Time: 4:00–5:30**

> “There are three main policies. First, a planned Cloud Storage bucket must explicitly set public access prevention to `enforced`. Second, it needs nonempty `environment` and `owner` labels. Third, bucket IAM members, bindings, and policies must not grant access to `allUsers` or `allAuthenticatedUsers`.
>
> The labels provide basic ownership context. They are not a replacement for access controls. Unknown values fail closed because this checker cannot prove they meet the rule.
>
> The bucket check is intentionally strict: Google Cloud can inherit public access prevention from organization policy, but this example requires the bucket setting itself to be explicit and does not calculate effective policy.”

## Slide 6 — How the checker decides

**Time: 5:30–7:30**

> “The main function is `check_plan`. It first requires a `resource_changes` list. It skips data resources and resources whose only action is deletion, because those resources will not remain after the change.
>
> For the other managed resources, it reads the planned `after` values. Bucket resources are checked for public access prevention and labels. IAM member resources are checked for one member; bindings are checked for a list of members; and policies are decoded from their JSON string so their binding members can be checked.
>
> Each violation is added to a list instead of stopping at the first problem. That lets one run explain all of the issues the user needs to fix. The command-line entry point then prints the findings and returns the appropriate status code.”

## Slide 7 — Passing and failing examples

**Time: 7:30–9:30**

> “The repository includes two small synthetic plan files. The passing fixture has the required bucket setting and labels, with no public IAM principal. I’ll run it first.”

```bash
python check_plan.py examples/pass-plan.json
```

> “It prints a pass message. Now I’ll run the failing fixture.”

```bash
python check_plan.py examples/fail-plan.json
```

> “This fixture demonstrates three findings: public access prevention is missing or not enforced, the owner label is missing, and the IAM member is `allUsers`. The checker prints all three and exits with status one, which is the signal CI can use to block the job.”

## Slide 8 — Scope and takeaway

**Time: 9:30–11:00**

> “This is a focused example, not a full GCP security audit. It checks explicit bucket settings and selected bucket IAM resource types. It does not evaluate inherited organization policies, ACLs, or every possible way data could be exposed.
>
> Generated plan files can include sensitive values, so the project keeps them out of version control and does not publish the local plan. The final takeaway is that a small, explicit plan check can make a few important storage risks visible before deployment, while leaving review and approval in the deployment process.”

## Likely trainer questions

### Why inspect Terraform plan JSON instead of only scanning the HCL?

> “The plan JSON shows the values Terraform intends to use after evaluating variables and expressions. This checker focuses on those planned values.”

### What do `allUsers` and `allAuthenticatedUsers` mean?

> “`allUsers` represents anyone on the internet. `allAuthenticatedUsers` includes users and service accounts authenticated with a Google Account. The checker blocks both for the supported bucket IAM resources.”

### Why do unknown values fail closed?

> “If a required setting is unknown at plan time, the checker cannot confirm it is safe. It reports the value as uncheckable rather than assuming it will be safe.”

### Why skip a resource that is only being deleted?

> “The policy is about what remains after the plan. A resource with only a delete action will no longer exist, so its current settings do not create the planned end-state risk.”

### Does this checker create or change GCP resources?

> “No. It reads a local JSON file and prints findings. It does not call GCP or run `terraform apply`.”

### Does it account for inherited public access prevention?

> “No. It requires the bucket’s own planned setting to be `enforced` and does not resolve effective organization, folder, or project policies. That makes this example strict and easy to explain.”

### What would you add next?

> “I’d add policy rules based on the project’s needs, expand tests for additional plan shapes, and connect plan generation to the CI workflow. Any real apply step would remain behind a separate review and approval process.”
