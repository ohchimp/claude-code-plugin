---
name: cost-context
description: Ask OhChimp for the bill, usage history, owner and past decisions before editing infrastructure files (Terraform .tf/.tfvars, Helm charts and values, Kubernetes manifests, Kustomize), and record the change you decided to make. Use when about to change an instance or database size, replica count, CPU or memory requests and limits, storage, node pools, autoscaling, retention, or to add or remove a billed resource.
---

# OhChimp cost context

OhChimp holds what is not in the repository: what the resource costs on the
bill, how much it actually uses, who owns it and what was decided about it
before. This skill gets those facts. **You write the change. OhChimp only
supplies facts.** Do not ask OhChimp to write, review or approve code.

## When

Before you edit an infrastructure file to change the size, count, storage,
retention or existence of something that is billed. Skip it for edits that
cannot move cost (comments, labels, renames, formatting).

## How

Identify the target from the file you are about to change, then call, in this order:

1. `get_decision_history`: was this already applied, dismissed or exempted, and why?
   If it was dismissed, say so and the reason before proposing it again.
2. `get_right_size`: what does observed usage support? Use it before raising or
   lowering CPU, memory, replicas or an instance size.
3. `get_cost_context`: what does it cost today, and which way is it trending?
4. `get_ownership_context`: which team owns it? Name them in your summary to the user.

Pass identities exactly as the provider names them:

- AWS and other cloud resources: the provider id or ARN (`i-0abc...`, `arn:aws:rds:...`), not
  the Terraform resource name. Add `region` when the id is not unique.
- Kubernetes workloads: `resource` is the workload name and `namespace` is its namespace.
- `repository` is `owner/name` (read it from `git remote get-url origin`).
- `service` is a service OhChimp knows, or a billed AWS service or vendor product name.

Pass only identifiers. Never send file contents, secrets or code.

## Reading the answers

- Every answer has a data window (`window`, `days_with_data`, `first_day`, `last_day`).
  Say the window when you quote a number.
- Every dollar figure has a basis: `billed`, `observed`, `plan_estimate` or
  `caller_estimate`. Repeat the basis when you quote it. Never describe an estimate
  as measured or billed.
- `has_data: false` means OhChimp has nothing stored for that target. Say so. Do not
  fill the gap with your own estimate and do not present a guess as OhChimp's answer.
  `ambiguous: true` means several resources matched: ask the user which one.
- A short window (`caveat`, or `days_with_data` well below `days_asked`) is provisional.
  Say so, and prefer the larger of the recommendation and the current setting.
- A `trend` compares whole weeks and leaves out the unfinished last day and single
  charges. Quote its `standout_days` (day and amount) beside the direction. When
  `available` is false, give no direction.
- `recommended_request` is observed p95 plus headroom, in the unit shown. It is a
  starting point for you and the user to judge, not a requirement. Only Kubernetes workloads
  get one. AWS servers and databases return CPU percent figures and no recommended size.
- Costs cover AWS, Datadog, Snowflake, Anthropic and OpenAI bills only, and the 30-day trend
  is AWS only. For any other provider the answer is `has_data: false`.
- Budget: OhChimp stores no team budgets yet. If `budget.has_data` is false, do not
  describe a budget position.

## Recording the change

Once you and the user have settled on the change, and before or as you make it, call
`record_intended_change` with a one-sentence `summary`, the `resource_keys` (every id
or name it goes by), `repository`, `path`, `change_kind`, and, if you can state it,
`expected_monthly_delta_usd` (negative saves). That figure is stored as your estimate.
Pass `external_ref` (branch or pull request) and a stable `client_ref` so a retry does
not record twice. OhChimp links it to the open plan for that resource and, later, to
the bill change it is credited with.

If the tool returns `subscription_required`, the organization has no subscription:
tell the user, and carry on. Recording is optional; the reads stay available.
If a tool is unreachable, say so and continue without it. Never block the user's edit on OhChimp.
