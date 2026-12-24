# OhChimp cost context for Claude Code

Before your coding agent edits Terraform, Helm or Kubernetes manifests, it can ask
OhChimp what only OhChimp holds: the bill, the usage history, the owner and the
decisions already made. OhChimp supplies facts. Your agent writes the code.

## Install

You need an OhChimp account that belongs to an organization.

```bash
claude plugin marketplace add ohchimp/claude-code-plugin
claude plugin install ohchimp-cost-context@ohchimp
```

Restart Claude Code, type `/mcp`, choose `ohchimp` and sign in. Your browser opens and
asks you to approve the connection, so there is no key to copy. The `cost-context` skill
appears under `/skills`. If you connect more than one OhChimp server, finish one sign-in
before you start the next.

## What connecting gives your agent

The plugin's skill uses the five tools below. The connection itself exposes **all 17
OhChimp MCP tools**, listed at [ohchimp.com/docs](https://www.ohchimp.com/docs#tools).

Four of the 17 change something in OhChimp. Only owners and editors can use them:

| Tool | What it changes | Paid plan |
|------|-----------------|-----------|
| `run_analysis` | Starts an analysis, which can create plans and uses tokens from your subscription | Needed |
| `apply_plan` | Marks a plan as applied and starts the savings check if the plan expects a saving. It does not make the change | Needed |
| `dismiss_plan` | Dismisses a plan and stores the reason. Repeated dismissals can mute that kind of fix for the owning team | Not needed |
| `record_intended_change` | Records a change your agent is about to make | Needed |

No tool changes your infrastructure or opens a pull request.

## What the skill asks

| Tool | Answers | Source |
|------|---------|--------|
| `get_cost_context` | What an AWS service or resource costs, latest day and 30-day trend (whole weeks, single charges named and left out). One resource needs the detailed AWS cost report (CUR 2.0). Recent Datadog, Snowflake, Anthropic and OpenAI bills, with no trend. No other provider yet | Stored AWS line items, Cost Explorer, vendor bills |
| `get_right_size` | p50, p95 and peak, with the data window. Kubernetes workloads also get a recommended request; AWS servers and databases get CPU figures only | Stored daily usage history (basis `observed`) |
| `get_ownership_context` | The owning team, how that was decided, the team's budget position | Ownership mappings. OhChimp stores no budgets yet, and says so |
| `get_decision_history` | Plans applied or dismissed (with reason), dismissed pull request warnings, team exemptions and expiry, recorded intents and the bill changes linked to them | Plans, savings ledger, pull request warnings, signal-quality suppressions, cost changelog |
| `record_intended_change` | Records the change the agent is about to make, so the bill movement that follows can be attributed to it | Write. Paying organizations only |

Rules every answer follows:

- It comes from stored history, never a fresh scan, and states its data window.
- With no data it says so. It never returns an estimate labelled as measured.
- Every dollar figure says its basis: `billed`, `observed`, `plan_estimate` or
  `caller_estimate`.

## Recording and attribution

`record_intended_change` stores what the agent said it would change, and its own
dollar estimate (basis `caller_estimate`). It links to the one open plan for the same
resource when there is exactly one. The cost changelog reads the intent as a candidate
cause: when it attributes a bill change to the intent, that change shows up under
`bill_changes` in `get_decision_history`, with the billed amount. Nothing is credited
until the bill moves.

## If you belong to several organizations

Browser sign-in uses the organization you joined first. To use another one, keep the
plugin and add the server by hand with that organization's ID:

```bash
claude mcp add --scope user --transport http ohchimp https://api.ohchimp.com/mcp \
  --header "X-Organization-ID: your-organization-id"
```

Keep `--scope user`: without it the command covers one project, and every other project
silently uses the organization you joined first.

Claude Code connects to each address once, and a server you added by hand wins over the
one in a plugin. The skill keeps working, now with the organization you named. The ID is
in the web address of that organization's Plans page in OhChimp, between
`/organizations/` and `/plans`.

## Use an API key instead

An owner or editor creates a key on the API Keys page in OhChimp. Add the server by hand
in the same way. The key fixes the organization, and calls run with the role of the
person who created it:

```bash
claude mcp add --scope user --transport http ohchimp https://api.ohchimp.com/mcp \
  --header "X-API-Key: bb_your_api_key"
```

## If it does not connect

If Claude Code says you signed in but still lists `ohchimp` as "Needs authentication",
your account may not belong to an organization. Signing in again does not fix that. Ask
an owner to invite you, or create an organization in OhChimp. Then sign in again.

If the browser says "Browser session could not be verified", another OhChimp sign-in was
probably open at the same time. Close those pages and sign in once more.

## Disconnect

Run `claude plugin uninstall ohchimp-cost-context@ohchimp`. If you added the server by
hand, also run `claude mcp logout ohchimp` and `claude mcp remove ohchimp`. Revoke an API
key on the API Keys page in OhChimp.

## Privacy

The skill tells the agent to send identifiers only (repository name, resource ids,
namespace, a summary) and never file contents. See the
[OhChimp privacy policy](https://www.ohchimp.com/privacy).

## License

[MIT](LICENSE)
