# agent-workflow-github

A GitHub Actions workflow that runs a Claude agent against this repository on
demand. You type a prompt in the **Actions** tab, the agent edits the checkout,
and the workflow commits and pushes the result together with a Markdown report
of the run.

The repository stores **no Anthropic credential**. The runner joins your
Tailscale tailnet as an ephemeral, tagged node and reaches Claude through a
[Tailscale Aperture](https://tailscale.com/docs/aperture/what-is-aperture)
gateway. Aperture identifies the node by its tag and adds the real API key
upstream.

> **This is a proof of concept.** Anyone who can trigger the workflow can
> effectively push to the repo. Read [Security](#security) first.

## At a glance

```
Actions tab ──► runner ──(tailnet, tag:ai-workflow-machine)──► Aperture ──(API key)──► Claude
                  │
                  └─► agent edits checkout ──► workflow commits + pushes ──► agent-runs/<report>.md
```

| Path | What it is |
| --- | --- |
| `.github/workflows/agent.yml` | The `workflow_dispatch` workflow. |
| `scripts/run_agent.py` | Claude Agent SDK app: streams the agent loop, writes the report, exits non-zero unless the run succeeded. |
| `CLAUDE.md` | Project guidance the agent loads on every run. |
| `agent-runs/` | One generated report per run. Don't edit by hand. |
| `requirements.txt` | The single dependency, `claude-agent-sdk` (pinned to `>=0.2.188,<0.3`), which bundles the Claude Code binary. |

## Setup

You need a tailnet with Aperture running and admin access to its policy.

**1. Add a tag and a grant to the Tailscale policy.** Replace `ai` with your
Aperture hostname:

```json
{
  "tagOwners": {
    "tag:ai-workflow-machine": []
  },
  "grants": [
    {
      "src": ["tag:ai-workflow-machine"],
      "dst": ["ai"],
      "ip": ["tcp:80"],
      "app": {
        "tailscale.com/cap/aperture": [
          { "role": "user" },
          { "models": "anthropic/**" }
        ]
      }
    }
  ]
}
```

- Both `role` and `models` are required; without `role` Aperture returns **403**.
- `src` must name the tag exactly — globs like `tag:ai-*` don't match.
- Narrow `models` (e.g. `"anthropic/claude-haiku-4.5"`) to limit what CI can use.

**2. Create a Tailscale OAuth client** under **Settings → OAuth clients** with
the **`auth_keys`** (write) scope and the tag **`tag:ai-workflow-machine`**. The
workflow uses it to mint an ephemeral node that disappears when the job ends.

**3. Add the secrets** (and optionally variables) to the GitHub repo:

```bash
gh secret set TS_OAUTH_CLIENT_ID
gh secret set TS_OAUTH_SECRET
gh variable set APERTURE_HOST --body ai   # optional; defaults to "ai"
```

| Name | Kind | Default | Purpose |
| --- | --- | --- | --- |
| `TS_OAUTH_CLIENT_ID` | secret | required | Tailscale OAuth client ID. |
| `TS_OAUTH_SECRET` | secret | required | Tailscale OAuth client secret. |
| `APERTURE_HOST` | variable or secret | `ai` | Aperture's hostname on the tailnet. |
| `TS_HOSTNAME` | variable | `ai-workflow` | Device name of the ephemeral node. |
| `TS_TAG` | variable | `tag:ai-workflow-machine` | Node tag. Must match the policy and the OAuth client. |
| `WORKFLOW_PAT` | secret | — | Optional PAT with `workflow` scope; see [Pushing](#pushing). |

**4. Merge the workflow into the default branch.** GitHub only lists
`workflow_dispatch` workflows that exist there.

## Running it

Open **Actions → Claude Agent → Run workflow**, choose a branch, and fill in:

| Input | Default | Description |
| --- | --- | --- |
| `prompt` | required | The task. The agent plans its own steps. |
| `model` | `anthropic/claude-haiku-4.5` | Must be served by Aperture and match the grant's `models` glob. |
| `max_turns` | `25` | Cap on agent turns. |
| `commit` | `true` | Uncheck for a dry run: the agent runs, nothing is pushed. |

Example prompts: `Write a REPORT.md explaining what this repo does.` ·
`Add type hints to scripts/run_agent.py.` ·
`Append a CHANGELOG entry covering the last 10 commits.`

What happens during a run:

1. The repo is checked out with full history, so the agent can use `git log`
   and `git diff`. Only one run per branch executes at a time.
2. The runner joins the tailnet and pings Aperture; the job stops if it can't.
3. An informational step lists the models Aperture offers this node and warns
   if the requested one is missing.
4. `scripts/run_agent.py` runs with `ANTHROPIC_BASE_URL=http://<aperture-host>`.
   The agent reads, edits, and runs commands until it finishes or hits
   `max_turns`.
5. The workflow commits everything as `github-actions[bot]` and pushes to the
   branch (unless `commit` is off).

The job times out after 30 minutes. Each run also writes a short summary
(status, model, turns, cost, changed files, closing message) to the job's
summary page.

## The agent script

`scripts/run_agent.py` configures the SDK as follows:

- **Tools:** `Read`, `Write`, `Edit`, `Glob`, `Grep`, and `Bash`, auto-approved
  via permission mode `acceptEdits` since nobody is around to answer prompts.
  `git commit`, `git push`, `git reset`, `git checkout`, and `gh` are in
  `disallowed_tools`, which applies in every permission mode.
- **Settings:** `setting_sources=["project"]` loads `CLAUDE.md` and `.claude/`
  from the checkout and ignores user-level config on the runner.
- **System prompt:** Claude Code's preset, plus a note that the agent runs
  non-interactively in CI and should end with a summary of its changes.
- **Gateway mode:** when `ANTHROPIC_BASE_URL` is set, it sets
  `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` so update checks and telemetry
  don't bypass the gateway. If no credential is present it sets the placeholder
  `ANTHROPIC_API_KEY=-` (Claude Code won't start without one); Aperture supplies
  the real key.

The agent loop streams to stdout, so the Actions log reads as a transcript. The
report at `agent-runs/<timestamp>-<run id>.md` records the task, status,
model, endpoint, turns, duration, cost, token usage, the workflow run link and
triggering user, the agent's closing message, changed files, errors, and a
collapsed transcript (capped at 200 entries of 400 characters each). The script exits `1` for any result other than `success` (for
example `error_max_turns` or `error_during_execution`).

### Running locally

From a machine on the tailnet:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export ANTHROPIC_BASE_URL=http://ai
python scripts/run_agent.py --prompt "Summarize this repo in REPORT.md"
```

Without Aperture, set `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` (from
`claude setup-token`) instead. If none of the three is set, the script exits
before starting the agent. Locally the script writes a report named
`<timestamp>-local.md` but never commits.

| Flag | Default | Description |
| --- | --- | --- |
| `--prompt TEXT` | — | The task, inline. |
| `--prompt-env NAME` | `AGENT_PROMPT` | Read the task from this env var instead (CI uses this to keep the prompt off the command line). Mutually exclusive with `--prompt`. |
| `--model ID` | `$AGENT_MODEL`, else Claude Code's default | Model alias or full ID. |
| `--max-turns N` | `25` | Cap on agent turns. |
| `--max-budget-usd X` | none | Stop once the client-side cost estimate reaches `X`. Ignored with a subscription token. |
| `--permission-mode MODE` | `acceptEdits` | Claude Code permission mode: `default`, `acceptEdits`, `dontAsk`, `bypassPermissions`, or `plan`. |
| `--report-dir DIR` | `agent-runs` | Where to write the report; `""` skips it. |

## Pushing

- **Failed runs are committed too**, so the failure report reaches the repo.
  The subject is `agent: <first line of the prompt>`; the body holds the full
  prompt, the agent's status, and the run URL. Runs with no changes make no
  commit.
- **Only a moved remote is retried.** If someone else pushed meanwhile, the
  step rebases and retries up to three times. Any other rejection fails
  immediately with the original message.
- **Workflow files need a PAT.** `GITHUB_TOKEN` can never push changes under
  `.github/workflows/`. Set `WORKFLOW_PAT` to a PAT with the `workflow` scope;
  checkout stores it for every later git command. Without it, the commit step
  detects this rejection and explains it in the log.
- **`GITHUB_TOKEN` pushes don't trigger other workflows** (GitHub prevents
  recursion). Push with a PAT or GitHub App token if agent commits should
  start CI.

## Security

- **Aperture uses plain `http://` on purpose.** The tailnet already encrypts
  and authenticates the connection, and Aperture doesn't serve TLS there. Don't
  change it to `https://`.
- **Access is deny-by-default.** Grants only add access; to revoke CI's access,
  edit or remove the grant.
- **Prompts can't inject shell commands.** Every `${{ inputs.* }}` reaches
  steps through `env:`, never inside a `run:` script, so `$(...)` in a prompt
  is never executed.
- **The git block is a guardrail, not a sandbox.** Blocked commands are matched
  by prefix, and `actions/checkout` leaves the push token (including
  `WORKFLOW_PAT`, if set) in `.git/config`, where `Bash` can read it. Treat
  anyone who can trigger the workflow as able to push. For an edit-only agent,
  remove `Bash` from `DEFAULT_ALLOWED_TOOLS` in `scripts/run_agent.py`.
- **Partial edits can land on the branch.** Run against a scratch branch, or
  swap the push step for a pull-request action such as
  `peter-evans/create-pull-request`.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| **Join the tailnet** fails on `ping` | Wrong `APERTURE_HOST`, the OAuth client's tag doesn't match `TS_TAG`, or the grant lacks `tcp:80`. |
| **403** from Aperture | The grant is missing `{ "role": "user" }`. |
| **404** from Aperture | No `models` pattern matches the requested model, or no provider serves it. Check **Show what Aperture offers this node**. |
| Push rejected on a commit touching `.github/workflows/` | `GITHUB_TOKEN` can't push workflow files. Set `WORKFLOW_PAT`. |
| The agent's push didn't trigger CI | Expected with `GITHUB_TOKEN`. Use a PAT or GitHub App token. |
| `no way to reach Claude` when running locally | None of `ANTHROPIC_BASE_URL`, `ANTHROPIC_API_KEY`, or `CLAUDE_CODE_OAUTH_TOKEN` is set. |
| Run ends with `error_max_turns` | Raise `max_turns`, or split the task into smaller prompts. |

## Variations

- **Federated OIDC instead of an OAuth secret:** pass `audience:` to the
  Tailscale action instead of `oauth-secret`, and add `id-token: write` to the
  workflow's `permissions`.
- **No SDK wheel for your runner's platform:** install Claude Code natively;
  the SDK picks it up from `PATH`.

## Further reading

- **Aperture:** [What it is](https://tailscale.com/docs/aperture/what-is-aperture) · [How it works](https://tailscale.com/docs/aperture/how-aperture-works) · [Get started](https://tailscale.com/docs/aperture/get-started) · [Grants](https://tailscale.com/docs/aperture/how-grants-work)
- **Aperture with Anthropic:** [Setup](https://tailscale.com/docs/aperture/how-to/use-anthropic) · [Claude Code](https://tailscale.com/docs/aperture/how-to/use-claude-code) · [GitHub Action](https://tailscale.com/docs/aperture/how-to/use-claude-code-action)
- **Tools:** [Tailscale GitHub Action](https://tailscale.com/kb/1276/tailscale-github-action) · [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/python) · [Claude Code env vars](https://code.claude.com/docs/en/env-vars)
