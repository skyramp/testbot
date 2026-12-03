# Skyramp Testbot

> Automated test generation and maintenance for your APIs and UIs using Skyramp's AI-powered Testbot

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Skyramp%20Testbot-blue?logo=github)](https://github.com/marketplace/actions/skyramp-testbot)
[![License](https://img.shields.io/badge/License-Proprietary-blue.svg)](LICENSE.md)

## Features

- 🔍 **Smart Change Detection** - Analyzes the PR diff to identify impacted and missing tests
- ✨ **Multi-type Test Generation** - Creates API tests (integration, contract) plus browser **E2E and UI** tests for new behavior
- 🎭 **Browser Recording** - Your UI tests are grounded in real DOM elements and recorded browser interactions — logging in first with credentials you provide when the app requires auth — and execution videos are linked in the report
- 🔁 **Before/After Maintenance** - Runs impacted tests before and after updating them so you can see exactly what the change fixed
- ✅ **Automated Test Execution** - Runs generated and maintained tests and validates results
- 🌿 **Clean Testbot PR Delivery** - By default opens a separate PR with the test changes into your feature branch, keeping the feature PR clean (or commits directly onto the feature branch)
- 🔗 **Multi-repo Aware** - Analyzes related repositories as shared context and can deliver tests to a separate test repo
- 💬 **Rich PR Reports** - Posts a detailed, collapsible summary as a PR comment with timing breakdowns
- 🔒 **Author Allowlisting** - Restrict which PR authors Testbot acts on
- 🤖 **Bring Your Own LLM Key** - Runs on Claude Code with your own Anthropic API key

## Quick Start

The fastest way to get started is with the **Skyramp Testbot Installer** — a guided wizard that installs the GitHub App, configures secrets, and opens a ready-to-merge setup PR in your repository.

> ⚠️ **Permissions required:** Installing the GitHub App on an organization requires org-owner (or an admin with app-install) permissions, and configuring secrets and opening the setup PR requires admin/write access to the target repository. If you don't have these, ask an org/repo admin to run the installer, or set up the workflow manually via the [Usage Examples](#usage-examples) instead.

1. Go to [testbot.skyramp.dev](https://testbot.skyramp.dev) and sign in with GitHub.
2. Install the Skyramp Testbot GitHub App on your organization or personal account.
3. Select a repository, configure your Skyramp license and AI agent key, and review the generated workflow.
4. Click **Deploy** — the installer creates a PR with the workflow file and configures your secrets automatically.
5. Merge the PR, and Testbot will run on every pull request.

The installer detects your stack, writes the workflow file, and configures your `SKYRAMP_LICENSE` and agent API key secrets for you — no need to hand-write any YAML. To wire up the workflow yourself instead, see the [Usage Examples](#usage-examples) below.

Once the setup PR is merged, Testbot runs automatically on each subsequent pull request: it analyzes the diff, generates new tests and updates impacted ones, and — in the default `separate-branch` mode — opens a **separate test PR** targeting that feature branch with the changes (rather than committing onto the PR directly). See [`generatedTestsMode`](#test-generation--delivery) to change this behavior.

## How It Works

1. **Change Detection** - Generates a git diff between the base branch and the current PR (correlating related repos when `relatedRepoPaths` is set)
2. **License Setup** - Configures the Skyramp license from secrets
3. **Environment Setup** - Installs Node.js, the Skyramp MCP server, and the selected AI agent CLI
4. **MCP Configuration** - Configures the Skyramp MCP server for agent access
5. **Service Startup** - Starts your services using the configured command and runs the ready check
6. **AI Analysis** - The agent analyzes changes and identifies test impacts and gaps
7. **Test Generation & Maintenance** - Generates new API and UI/E2E tests and updates impacted tests (running them before and after)
8. **Test Execution** - Runs tests and validates results
9. **Report Generation** - Builds a detailed summary with metrics, timing, and any recorded UI videos
10. **PR Comment** - Posts the summary to the PR (if enabled)
11. **Delivery** - Opens a Testbot PR with the test changes (default) or commits directly to the feature branch

### Staged pipeline (experimental)

Setting `pipeline: staged` swaps the single-agent flow for a staged pipeline that runs in two steps: preflight → plan → write, or (no running app needed) the unit path — write with no app, then native-run and finalize; every run ends in report → deliver. Plan, write and finalize each run in their own Claude Code session whose output is checked by deterministic exit gates; a failed gate is fed back for one repair. Preflight, native-run, report and deliver are deterministic and run no session. Plan reads the change, splits its requirements into testable clauses, decides by Validation Triage what evidence each clause still needs, writes the test plan, and — only when triage needs the running app — brings the app up from the repo's recorded recipe and leaves it running for write. When existing CI results or unit-level evidence are enough, no app is started. The write step writes backend and UI tests straight into the repo, runs them, sorts each failure (a test that follows its expected outcome and fails is a defect to report, never a test to bend), fixes only test bugs, and makes the change set commit-ready. The unit path obtains evidence natively: write, with no app, writes new tests in the repository's own framework (pytest, Jest or Vitest), placement and process-local mocks; native-run runs exactly the selected existing and new tests — never the whole suite — in the environment the repository's own tooling makes (uv, poetry, pipenv or its virtualenv; its lockfile's Node manager), recording what the framework reports for each; finalize lints the new unit tests in place. native-run also re-runs, after write, the tests write added or updated that stay in one process (unit, jsdom, in-process API tests), so their results are the framework's, not the session's; a run in which it selected tests and ran none is reported as such (a `neutral` check with the reasons), never as passed. The unit path runs beside write, or alone when nothing needs the running app. Plan and write checkpoint their result to a file as they work, so a session that times out still hands on what it finished. The report stage runs whenever the run itself was not stopped from outside: it is assembled deterministically from the other stages' output and the prose the write step already wrote about the change (the check run is `neutral`, not `success`, when the run budget ran out or the report is partial). Deliver opens or updates a Testbot PR from a `skyramp-testbot/<dev-branch>-tests` branch; the classic flow uses `skyramp-testbot/pr-<n>`, so a repo that switches pipelines gets a second tests PR until the old one is closed. On the unit path the new unit tests land in the same tests PR, including a generated test that fails because the code disagrees with the requirement it asserts (its result says so). A run that writes no new test opens no PR.

Same outputs, PR comment and check run. The `target*` lifecycle inputs are not used (the app is brought up from the repo's own `.skyramp/` recipe), and `generatedTestsMode: same-branch` is not supported — nothing is committed and a warning is logged. Differences to know about:

- The test runtime (pytest, the Skyramp SDK, Playwright browsers) is installed from the repo's own CI workflow so the write step can run the tests it places.
- `testbotTimeout` is a whole-run budget. Shortly before it (a grace window of 10 percent, between 1 and 3 minutes, is reserved for the report) in-flight sessions are killed and the report still runs.
- The app the plan step brought up is torn down at the end of the run using the recorded teardown.
- `trustedChecks` names the CI checks and commit statuses triage may count as existing evidence (`*` globs; `name=kind`, e.g. `typecheck=static_analysis`). A result counts only when it is trusted, produced for the commit under test, finished and successful; a stale or untrusted one never does. Empty (the default) trusts none. The report's `validation` block records triage's rationale, the evidence it accepted and every gap it could not close.
- `authTokenCommand` and `uiCredentials` work as in the classic flow: the token (as `SKYRAMP_TEST_TOKEN`) and credentials (as `SKYRAMP_UI_CREDENTIALS`) reach the stages that write and run tests, masked in the log. Literal test env is read from the repo's own CI workflow; the `sessionEnv` input (one `KEY=VALUE` per line) supplies the values CI takes from secrets.
- The run uploads a `skyramp-staged-run-<job>-<attempt>` artifact with every stage's JSON output, per-attempt session logs, and a per-stage time / cost / token table (also printed to the job summary).
- Runs locally too: `cd packages/core && npm run build:staged && node dist/staged.js --repo <checkout> --base-branch origin/main`.
- Testbot V3: when the Skyramp app dispatches the workflow, pass its `skyramp_run_id` input as `skyrampRunId`, and grant `id-token: write`. Testbot then checks out the sources the app froze, with GitHub credentials the app scopes to them and renews, and reports the result to the app. Every credential reference the Target requires must be set in the Testbot step's `env`. The run's budget comes from the policy's timeout, not `testbotTimeout`. `skyrampAppOrigin` names a non-production app. A workflow that decides not to run Testbot for a run, such as for a draft pull request, sets `skipReason` alongside `skyrampRunId`. The engine reports the reason on one line, shortened to 200 characters, and bypasses the handshake and test pipeline. The run gets a neutral check. A skip without a run ID fails the step.

An intentional `skipReason` is supported only on GitHub Actions. Its neutral check satisfies a GitHub required status check even though the run provides no validation evidence. An organization should authorize the workflow's skip decisions accordingly: a label or text controlled by the pull request author can otherwise bypass validation. Azure DevOps workflows cannot report an intentional skip through this input.

### Workflow-provided application provenance

A customer workflow can build and start an application before Testbot. Setup can record the job checkout as that component's revision source only after establishing that the running component was built from that checkout. The engine snapshots the Git checkout at the root of `GITHUB_WORKSPACE` before its stages run and supplies `SKYRAMP_JOB_CHECKOUT_SHA` to the stored revision script only when the run's frozen configuration marks the Test Environment as workflow-provided. Older captures omit the flag and receive no checkout SHA. When that value is unset or empty, the script must omit that component's JSON key, or report it as `null`, and keep reporting other components; it must not emit an empty commit or fail the whole script. If the component was built from a checkout in a subdirectory, use its own version or deployment metadata.

This proves which commit the job checked out, not that the running application was built from it on every later run. The saved setup is not bound to the workflow's content or `job_workflow_sha`. If checkout, build or startup steps change—for example to run a prebuilt image or persistent service—run setup again and use the application's own version or deployment metadata when appropriate. A setup's earlier conclusion is not proof that the new workflow still builds the application from its checkout.

The revision script starts in a separate working directory and does not inherit `GITHUB_WORKSPACE`. Hiding that variable minimizes inherited context; it is not itself a filesystem access-control guarantee. Filesystem and process isolation depend on the engine's configured isolation boundary.

## Prerequisites

Before using this action, ensure you have:

- [ ] Skyramp license file content stored in GitHub Secrets as `SKYRAMP_LICENSE`
- [ ] A Claude Code API key stored in GitHub Secrets as `ANTHROPIC_API_KEY`
- [ ] Docker available in your runner (for the Skyramp Executor)
- [ ] A project whose services can be started in CI (the action runs `docker compose up -d --build` by default)
- [ ] Existing Skyramp tests or a test directory structure

## Action Inputs

`action.yml` is the source of truth for inputs and defaults. The tables below summarize the most useful ones.

### Required

| Input                | Description                                                 |
| -------------------- | ----------------------------------------------------------- |
| `skyrampLicenseFile` | Skyramp license file content (store in GitHub Secrets)      |
| `anthropicApiKey` *  | Anthropic API key for Claude Code (store in GitHub Secrets) |

<sub>\* Provide exactly one agent key — **unless** you use **AWS Bedrock** (`useBedrock: true`), which needs no agent key at all (see [AWS Bedrock](#aws-bedrock)). Testbot also supports Cursor (`cursorApiKey`) and GitHub Copilot (`copilotApiKey`) as alternate agents.</sub>

### AI provider (AWS Bedrock)

| Input        | Description                                                                                                                                                                                                         | Default                             |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| `useBedrock` | Run the Claude agent through AWS Bedrock instead of the Anthropic API. No `anthropicApiKey` needed.                                                                                                                 | `false`                             |
| `awsRegion`  | AWS region for Bedrock (e.g. `us-east-1`). Sets `AWS_REGION` and selects the inference-profile geography.                                                                                                           | —                                   |
| `model`      | Model the Claude agent runs on: a tested alias (`opus` or `sonnet`) mapped to a tested inference profile, or a raw model id (e.g. `claude-sonnet-5[1m]`) passed to the agent verbatim with a warning.               | `opus` (`claude-opus-5-5[1m]`)      |
| `effort`     | Effort level the model uses: `low`, `medium`, `high`, `xhigh`, or `max`. Higher effort makes the model think more per turn, which costs more tokens and time. An unknown value falls back to `high` with a warning. | `high` (classic), `medium` (staged) |

See [AWS Bedrock](#aws-bedrock) for the full setup (OIDC, IAM permissions, example workflow).

### Target Lifecycle

| Input                                | Description                                                                                                                                                                                                                                        | Default                        |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| `targetSetupCommand`                 | Command to start services before testing. Can emit a JSON object on its last stdout line to override the base URL at runtime (e.g. `{"baseUrl": "http://remote-host:8000"}`, or `{"services": {"backend": {"baseUrl": "..."}}}` for multi-service) | `docker compose up -d --build` |
| `skipTargetSetup`                    | Skip running the service startup command                                                                                                                                                                                                           | `false`                        |
| `targetSetupRetries`                 | Retries for `targetSetupCommand` on failure (e.g. transient DockerHub 502s)                                                                                                                                                                        | `3`                            |
| `targetSetupRetryDelay`              | Delay in seconds between setup retries                                                                                                                                                                                                             | `10`                           |
| `targetReadyCheckCommand`            | Command to verify services are ready (retried until success or timeout). When empty, no extra check runs                                                                                                                                           | `''`                           |
| `targetReadyCheckTimeout`            | Max seconds to wait for the ready check to succeed                                                                                                                                                                                                 | `1800`                         |
| `targetReadyCheckInterval`           | Seconds between ready check poll attempts                                                                                                                                                                                                          | `30`                           |
| `targetReadyCheckDiagnosticsCommand` | Command to collect diagnostics on ready-check timeout                                                                                                                                                                                              | Docker container status/logs   |
| `targetTeardownCommand`              | Command to tear down services (runs in the post step, guaranteed even on failure/cancellation)                                                                                                                                                     | `''`                           |
| `skipTargetTeardown`                 | Skip running the service teardown command                                                                                                                                                                                                          | `false`                        |

### Authentication & Access

| Input              | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Default |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| `authTokenCommand` | Shell command to generate an auth token. Runs after services start; stdout is captured and set as `SKYRAMP_TEST_TOKEN` for test execution                                                                                                                                                                                                                                                                                                                                                                                                   | `''`    |
| `uiCredentials`    | Browser login credentials for apps that require auth before UI test recording. Format: `key=value` pairs `username=<val>;password=<val>` plus any extra login-form fields (e.g. `;tenantId=<val>`); a JSON object per line when a value contains `=` or `;`; legacy `username:password` still accepted. One credential per line for multiple users (each line also exported keyed as `SKYRAMP_UI_USERNAME_<KEY>`/`SKYRAMP_UI_PASSWORD_<KEY>` — see [Multiple credentials](#multiple-credentials-per-role-testing)). Store in GitHub Secrets | `''`    |
| `allowedAuthors`   | Newline-separated GitHub usernames whose PRs Testbot will act on. Empty allows all authors                                                                                                                                                                                                                                                                                                                                                                                                                                                  | `''`    |

### Test Generation & Delivery

| Input                | Description                                                                                                                                                                       | Default                                         |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `maxRecommendations` | Total number of test recommendations to produce (generated + additional)                                                                                                          | `20`                                            |
| `maxGenerate`        | Number of tests to generate and execute this run; the rest are listed as additional recommendations                                                                               | `3`                                             |
| `generatedTestsMode` | Where test changes are delivered: `separate-branch` (default) opens a Testbot PR into the feature branch to keep it clean; `same-branch` commits directly onto the feature branch | `separate-branch`                               |
| `testRepoPath`       | Cross-repo delivery: local path to a separately checked-out test repository. When set, tests are committed and a Testbot PR is opened there instead of the app repo               | `''`                                            |
| `relatedRepoPaths`   | Multi-repo analysis: newline-separated paths to related repos (checked out as sibling dirs) analyzed read-only as shared context. Max 5                                           | `''`                                            |
| `autoCommit`         | Automatically commit/deliver test changes                                                                                                                                         | `true`                                          |
| `commitMessage`      | Commit message for test changes                                                                                                                                                   | `Skyramp Testbot: test maintenance suggestions` |

### Skyramp & MCP Versions

| Input                    | Description                                                                                 | Default      |
| ------------------------ | ------------------------------------------------------------------------------------------- | ------------ |
| `engineVersion`          | Testbot engine version: an exact version, a semver range, or an npm dist-tag such as `next` | npm `latest` |
| `skyrampMcpVersion`      | Skyramp MCP package version                                                                 | `latest`     |

### Behavior, Retries & Reporting

| Input                   | Description                                                                                                                                                                                                                       | Default               |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| `githubToken`           | Token for PR comments and API access. Use a GitHub App token or PAT if you want Testbot PR CI to auto-run                                                                                                                         | `${{ github.token }}` |
| `githubAppId`           | GitHub App ID for minting fresh installation tokens mid-run. App tokens expire after 1 hour, so set this (with `githubAppPrivateKey`) if runs can exceed that — otherwise the final git push fails with `could not read Username` | —                     |
| `githubAppPrivateKey`   | Private key (PEM) of the App named by `githubAppId` (store in GitHub Secrets)                                                                                                                                                     | —                     |
| `workingDirectory`      | Working directory for the action                                                                                                                                                                                                  | `.`                   |
| `postPrComment`         | Post the summary as a PR comment                                                                                                                                                                                                  | `true`                |
| `reportCollapsed`       | Wrap report sections in collapsible `<details>` blocks                                                                                                                                                                            | `true`                |
| `testbotMaxRetries`     | Max retries for transient agent CLI errors                                                                                                                                                                                        | `3`                   |
| `testbotRetryDelay`     | Delay in seconds between agent retry attempts                                                                                                                                                                                     | `10`                  |
| `perTestMaxFixAttempts` | Per-file cap on `skyramp_execute_test` calls in the final phase: the first run plus the fix-and-rerun iterations spent on a fixable failure (SKYR-4460). Whole number 1-10; empty leaves the Skyramp MCP's default in force       | _(MCP default)_       |
| `testExecutionTimeout`  | Timeout (seconds) for individual MCP tool calls, e.g. test execution                                                                                                                                                              | `300`                 |
| `testbotTimeout`        | Timeout (minutes) for agent execution (safety net; does not kill the child process)                                                                                                                                               | `60`                  |
| `enableDebug`           | Enable verbose debug logging (for NDJSON-capable agents this produces the `agent-log.ndjson` that is uploaded as an artifact)                                                                                                     | `true`                |

## Outputs

| Output                                                                                                                                                    | Description                                                                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `test_summary`                                                                                                                                            | Full summary of test maintenance actions                                                                     |
| `tests_modified`                                                                                                                                          | Number of tests modified                                                                                     |
| `tests_created`                                                                                                                                           | Number of tests created                                                                                      |
| `tests_executed`                                                                                                                                          | Number of tests executed                                                                                     |
| `skipped_self_trigger`                                                                                                                                    | Whether execution was skipped due to detecting its own commit                                                |
| `commit_sha`                                                                                                                                              | SHA of the commit made by Testbot (empty if no commit)                                                       |
| `testbot_pr_url`                                                                                                                                          | URL of the Testbot PR. Also set on a no-change run when an earlier Testbot PR is still open; empty otherwise |
| `testbot_pr_number`                                                                                                                                       | Number of the Testbot PR. Set, or empty, under the same conditions as `testbot_pr_url`                       |
| `duration_setup` / `duration_analyzing` / `duration_generating` / `duration_executing` / `duration_maintaining` / `duration_reporting` / `duration_total` | Per-phase and total durations in seconds                                                                     |

> **Breaking change.** `testbot_pr_url` and `testbot_pr_number` were named
> `side_pr_url` and `side_pr_number` in earlier releases. A workflow still
> reading the old names gets an empty string rather than an error, so update
> any `steps.<id>.outputs.side_pr_*` references when upgrading.

## Usage Examples

### Basic Usage

Testbot runs on Claude Code:

```yaml
- uses: skyramp/testbot@v3
  with:
    skyrampLicenseFile: ${{ secrets.SKYRAMP_LICENSE }}
    anthropicApiKey: ${{ secrets.ANTHROPIC_API_KEY }}
```

<details>
<summary>Using a different agent (Cursor or GitHub Copilot)</summary>

Testbot also supports Cursor and GitHub Copilot. Provide **exactly one** agent key — Testbot auto-detects which agent to use from the key present. Replace the `anthropicApiKey` line in the example above with one of:

- **Cursor:** `cursorApiKey: ${{ secrets.CURSOR_API_KEY }}`
- **GitHub Copilot:** `copilotApiKey: ${{ secrets.COPILOT_PAT }}` (a GitHub PAT with "Copilot Requests" permission)

</details>

### AWS Bedrock

Run the Claude agent against **Anthropic models on AWS Bedrock** — inference stays inside your AWS account, with no Anthropic API key. Authentication uses GitHub OIDC (no long-lived secrets): add an [`aws-actions/configure-aws-credentials`](https://github.com/aws-actions/configure-aws-credentials) step before Testbot, then set `useBedrock: true`.

```yaml
permissions:
  id-token: write # required for OIDC
  contents: write
  pull-requests: write
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: ${{ vars.SKYRAMP_TESTBOT_AWS_ROLE_ARN }} # not a secret
      aws-region: us-east-1
  - uses: skyramp/testbot@v3
    with:
      useBedrock: true
      awsRegion: us-east-1
      model: opus # opus (default) | sonnet
      skyrampLicenseFile: ${{ secrets.SKYRAMP_LICENSE }}
      # no anthropicApiKey
```

**AWS setup (one-time, by an AWS admin):**

1. Register GitHub as an OIDC identity provider (`token.actions.githubusercontent.com`) in IAM.
2. Create an IAM role with a trust policy scoped to your repo (e.g. `repo:<owner>/<repo>:ref:refs/heads/*`).
3. Grant the role `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream`, `bedrock:GetInferenceProfile`, and `bedrock:ListInferenceProfiles` on the inference-profile ARNs (and the underlying foundation-model ARNs), and enable Bedrock model access in your region.

**Notes:**

- `model` aliases (`opus` | `sonnet`) map to a tested cross-region inference profile, prefixing the geography from `awsRegion` (`us-east-1` → `us.`, `eu-central-1` → `eu.`, `ap-…` → `apac.`). A raw model id is passed through verbatim, so on Bedrock it must already be a resolvable inference-profile id (e.g. `us.anthropic.claude-opus-5-5[1m]`).
- If the 1M-context beta isn't available in your region (a `Unexpected anthropic-beta header` error), set `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` via `env:` on the job.
- Static AWS access keys also work — set them in the `configure-aws-credentials` step (or as job `env:`); Testbot reads whatever the AWS SDK credential chain resolves.

### Custom Service Startup Command

```yaml
- uses: skyramp/testbot@v3
  with:
    skyrampLicenseFile: ${{ secrets.SKYRAMP_LICENSE }}
    anthropicApiKey: ${{ secrets.ANTHROPIC_API_KEY }}
    targetSetupCommand: "npm run start:services"
```

### API Token Authentication

If your API under test requires authentication, there are two ways to provide a token for test execution.

#### Static Token

If your token is fixed (e.g. a test API key), set `SKYRAMP_TEST_TOKEN` as a workflow environment variable:

```yaml
env:
  SKYRAMP_TEST_TOKEN: ${{ secrets.SKYRAMP_TEST_TOKEN }}

jobs:
  test-maintenance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: skyramp/testbot@v3
        with:
          skyrampLicenseFile: ${{ secrets.SKYRAMP_LICENSE }}
          anthropicApiKey: ${{ secrets.ANTHROPIC_API_KEY }}
```

#### Dynamic Token

If your token must be generated at runtime (e.g. by calling a login endpoint or running a CLI), use the `authTokenCommand` input. The command runs after services start, and its stdout is captured as the token:

```yaml
- uses: skyramp/testbot@v3
  with:
    skyrampLicenseFile: ${{ secrets.SKYRAMP_LICENSE }}
    anthropicApiKey: ${{ secrets.ANTHROPIC_API_KEY }}
    authTokenCommand: "curl -s https://my-api.com/auth/token"
```

The token is automatically registered as a secret so it is masked in the workflow logs. If the command fails, the action stops before running any tests.

### UI / E2E Tests Behind a Login

For apps that require authentication before recording browser flows, pass credentials via `uiCredentials` (store as a secret). Testbot logs in once before recording UI/E2E tests. Declare **every** field the login form needs as a `key=value` pair — not just username/password. If the form has extra fields (a tenant ID, company code, domain, …), add them as additional pairs; a login field with no matching pair is reported as a missing credential instead of being submitted empty.

```yaml
- uses: skyramp/testbot@v3
  with:
    skyrampLicenseFile: ${{ secrets.SKYRAMP_LICENSE }}
    anthropicApiKey: ${{ secrets.ANTHROPIC_API_KEY }}
    # "username=user@example.com;password=secret" — add every login-form
    # field the app needs, e.g. "tenantId=1;username=...;password=..."
    uiCredentials: ${{ secrets.TESTBOT_UI_CREDENTIALS }}
```

#### Multiple credentials (per-role testing)

Provide one credential per line to let Testbot pick per test case — an app with
role-based authorization typically needs an admin flow and a restricted-user
flow tested with different accounts. Label each line with `role=<name>` so the
agent can select by role:

```
role=admin;username=admin@example.com;password=<secret>
role=readonly;username=viewer@example.com;password=<secret>
```

Each line is also exported to the environment as
`SKYRAMP_UI_USERNAME_<KEY>` / `SKYRAMP_UI_PASSWORD_<KEY>`, where `KEY` is the
line's `role` — uppercased, with any other characters becoming `_` (e.g.
`role=read only` → `READ_ONLY`) — or, when it has no role, its 1-based
position among the non-empty lines (blank lines don't count). When two lines
would get the same `KEY` (duplicate roles), the later line's position is
appended (`QA`, `QA_2`), again if that name is also taken by another role —
so prefer distinct roles, which keep the variable names predictable. A generated test reads the variable of the credential it was recorded
with — e.g. `process.env.SKYRAMP_UI_PASSWORD_READONLY` — and its guard names
that variable when unset, so re-running the test in your own CI only requires
binding that variable to the matching secret. The first line is additionally
exported unkeyed (`SKYRAMP_UI_USERNAME` / `SKYRAMP_UI_PASSWORD`), and a
single-credential input behaves exactly as before.

### Without Auto-commit (Manual Review)

```yaml
- uses: skyramp/testbot@v3
  with:
    skyrampLicenseFile: ${{ secrets.SKYRAMP_LICENSE }}
    anthropicApiKey: ${{ secrets.ANTHROPIC_API_KEY }}
    autoCommit: false
```

### Commit Directly to the Feature Branch

By default Testbot opens a Testbot PR with the test changes into your feature branch. To commit the changes directly onto the feature branch instead:

```yaml
- uses: skyramp/testbot@v3
  with:
    skyrampLicenseFile: ${{ secrets.SKYRAMP_LICENSE }}
    anthropicApiKey: ${{ secrets.ANTHROPIC_API_KEY }}
    generatedTestsMode: same-branch
```

### Custom Test Directory Location

Testbot puts new tests where the repository keeps its own: its test layout and the directories its CI runs. To put a type of test somewhere else, set a test convention for that repository on the Target's Setup page. `.skyramp/workspace.yml` is no longer read (SKYR-5829).

### Multi-repo Analysis

When a change spans repositories (e.g. a frontend and a backend), check out the related repos as sibling directories and pass their paths so Testbot correlates cross-repo changes before generating tests:

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
- uses: actions/checkout@v4
  with:
    repository: my-org/backend
    path: backend
- uses: skyramp/testbot@v3
  with:
    skyrampLicenseFile: ${{ secrets.SKYRAMP_LICENSE }}
    anthropicApiKey: ${{ secrets.ANTHROPIC_API_KEY }}
    relatedRepoPaths: backend
```

### Using Outputs

```yaml
- uses: skyramp/testbot@v3
  id: skyramp
  with:
    skyrampLicenseFile: ${{ secrets.SKYRAMP_LICENSE }}
    anthropicApiKey: ${{ secrets.ANTHROPIC_API_KEY }}

- name: Check Results
  run: |
    echo "Tests Modified: ${{ steps.skyramp.outputs.tests_modified }}"
    echo "Tests Created: ${{ steps.skyramp.outputs.tests_created }}"
    echo "Tests Executed: ${{ steps.skyramp.outputs.tests_executed }}"
    echo "Testbot PR: ${{ steps.skyramp.outputs.testbot_pr_url }}"
```

## Troubleshooting

### Common Issues

**CLI installation fails**

- Check runner network connectivity
- Verify the installation endpoint is accessible
- Try enabling debug mode: `enableDebug: true`
- For Copilot: Ensure npm is working correctly

**License validation errors**

- Ensure license content is properly stored in GitHub Secrets
- Check that license file is not expired
- Verify secret name matches input parameter

**Service startup issues**

- Verify docker-compose.yml exists in repository
- Check that Docker is available in runner
- Use `skipTargetSetup: true` if services not needed
- Customize with `targetSetupCommand` for different startup methods

**Agent timeout or failures**

- **Claude Code**: Check that `ANTHROPIC_API_KEY` is valid and has quota remaining
- **Cursor**: Check API key is valid and has quota remaining
- **Copilot**: Verify Copilot subscription is active and token is valid
- Review the agent logs — the `skyramp-agent-logs` NDJSON artifact is uploaded automatically whenever the agent produces one (Cursor and Claude Code; enable `enableDebug` for fuller output)
- Enable debug mode for more detailed output

## Security Best Practices

1. **Never commit secrets** - Always use GitHub Secrets for sensitive values
2. **Limit permissions** - Only grant necessary permissions in workflow
3. **Pin versions** - The action downloads the Testbot engine from npm on each run (`latest` by default). To freeze what runs, pin the action to an exact release tag and set `engineVersion` to an exact engine version
4. **Review test changes** - Rely on the default Testbot PR delivery (or disable auto-commit) for sensitive repositories
5. **Audit logs** - Enable debug mode periodically to review action behavior

## Support

- **Website**: [skyramp.dev](https://skyramp.dev)

## License

© Skyramp Inc. All rights reserved. Use is subject to the [Skyramp Terms of Service](https://docs.skyramp.dev/terms-of-service). See [LICENSE.md](LICENSE.md).

---

Made with ⚡ by [Skyramp](https://skyramp.dev)
