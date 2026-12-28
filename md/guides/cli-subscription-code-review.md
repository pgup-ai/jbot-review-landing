# Automated PR review with a CLI subscription you already pay for

Updated December 27, 2026 · applies to pgup-ai/jbot-review-action v0

**Yes — the coding-agent seat you already pay for can review your pull requests.** If you subscribe to **Codex (ChatGPT Plus/Pro), Cursor, Devin, Kilo, Command Code, Grok Build, or Qoder**, J-Bot Review — an open-source (MIT) GitHub Action — runs that CLI inside your own GitHub Actions and posts checked review comments on the changed lines of your PRs. One workflow file, one repo secret, **$0 added** by J-Bot. Existing Cline subscriptions and credits work until January 15, 2027.

## The base workflow (one file)

Commit this as `.github/workflows/jbot-review.yml`. The `model` line and one secret change per CLI. The table below lists them.

`.github/workflows/jbot-review.yml`

```yaml
name: J-Bot Code Review
on:
  pull_request: { types: [opened, reopened, ready_for_review, synchronize] }

concurrency:
  group: jbot-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read
  pull-requests: write
  issues: write        # PR reactions use the issues API
  checks: read

jobs:
  review:
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }
      - uses: pgup-ai/jbot-review-action@v0
        with:
          model: codex/default                         # ← pick yours from the table
          codex-auth: ${{ secrets.CODEX_AUTH_JSON }}  # ← and its matching secret
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Per-CLI setup: model, secret, and where the credential comes from

Each subscription maps to a `model` value plus one action input, fed from a repository secret (_Settings → Secrets and variables → Actions_). Use the credential from the same account or local CLI setup you already use.

| CLI seat | model: | Action input | Credential source |
| --- | --- | --- | --- |
| [Codex (ChatGPT Plus/Pro)](https://www.pgupai.com/guides/codex-code-review-github-actions) | `codex/default` | `codex-auth` | contents of `~/.codex/auth.json` after `codex login` |
| [Cursor](https://www.pgupai.com/guides/cursor-code-review-github-actions) | `cursor/default` | `cursor-api-key` | personal API key from the [API Keys](https://grok.com/dashboard/api-keys) page |
| [Cline — subscription](https://www.pgupai.com/guides/cline-code-review-github-actions) (ends January 15, 2027) | `cline-pass/default` | `cline-auth` | contents of `~/.cline/data/settings/providers.json` after `cline auth` |
| [Cline — credits](https://www.pgupai.com/guides/cline-code-review-github-actions) (end January 15, 2027) | `cline/default` | `cline-auth` | same file as above |
| [Devin](https://www.pgupai.com/guides/devin-code-review-github-actions) | `devin/default` | `devin-windsurf-api-key` | `windsurf_api_key` value from `~/.local/share/devin/credentials.toml` after `devin auth login` |
| [Command Code](https://www.pgupai.com/guides/command-code-review-github-actions) | `commandcode/default` | `commandcode-access-key` | `apiKey` value (`user_…`) from `~/.commandcode/auth.json` |
| [Kilo](https://www.pgupai.com/guides/kilo-code-review-github-actions) | `kilo/kilo-auto/free` | `kilo-auth` | contents of `~/.local/share/kilo/auth.json` after `kilo auth login` |
| [Grok Build](https://www.pgupai.com/guides/grok-code-review-github-actions) | `grok/default` | `grok-auth` | contents of `~/.grok/auth.json` after `grok login --device-auth` (or `xai-api-key` as fallback) |
| Qoder | `qoder/auto` | `qoder-token` | Personal Access Token from Qoder Integrations |

### Notes that save you a debugging session

- **Trusted PRs only.** Codex, Cursor, and Kilo run in their own read-only or plan modes, but they inherit the job's environment, including the GitHub token and provider keys. Cline approves every tool, including shell and writes. Use these four only on pull requests from people you trust.
- **Codex:** the secret is the whole `auth.json` file content, not a key inside it. Full setup: [Codex code review in GitHub Actions](https://www.pgupai.com/guides/codex-code-review-github-actions).
- **Cursor** is now part of Grok Build. J-Bot runs its older `cursor-agent` CLI in plan mode, and the key needs the permission to sign in to the CLI and SDK.
- **Cline** has [closed new account sign-ups](https://docs.cline.bot/joining-replit). Existing subscriptions and credits work until January 15, 2027.
- **Devin** and **Command Code** want a key _value_ copied out of the credential file — `windsurf_api_key` and `apiKey` (`user_…`) respectively — not the whole file, unlike Codex, Kilo, and Grok Build.
- **Kilo** can review on its free gateway model for $0. Upstream providers may log those prompts, so don't use it on sensitive code.
- **Grok Build** prefers account auth: the `xai-api-key` fallback is used only when `grok-auth` is absent, so an expired login fails loudly instead of silently billing your API key. `grok/…` models are separate from `xai/…` models, which call the xAI API directly.
- **Qoder** uses a Personal Access Token from Qoder Integrations. Set `model: qoder/auto` and pass the token through `qoder-token`.
- These are credentials on _your_ account: store them as repo **secrets** (never variables), and check your plan's terms for CI/automation use.
- On `pull_request` events GitHub strips secrets from fork PRs, so outside contributors can't exfiltrate your seat.

> **What about Claude?**
>
> Claude models are fully supported — through your own **Anthropic API key** (`model: anthropic/…`) or an OpenCode gateway. A Claude Pro/Max _subscription seat_ is not a supported CI credential today. Setup: [Claude code review in GitHub Actions →](https://www.pgupai.com/guides/claude-code-review-github-actions)

## What you get on your PRs

- **Comments on the changed lines,** posted as a normal review with a verdict.
- **Checked before posting:** a separate session tries to confirm or refute each finding. Refuted findings are dropped, and unconfirmed ones are listed apart in the review summary.
- **Your house rules:** it discovers `AGENTS.md`, `REVIEW.md`, `.coderabbit.yaml`, `greptile.json`, and Cursor rules, and reviews against them.
- **No pushes:** the workflow gives J-Bot `contents: read`, so its token cannot push to your repository.

## Cost & privacy

- **$0 added by J-Bot** — MIT-licensed action, no reviewer SaaS account, no per-seat bill. You pay normal CI minutes.
- **No new data recipient by default:** the diff and any code the CLI reads go to its own backend under your account — the same vendor your editor already sends code to. Kilo's gateway also passes them to the model's provider.
- **Tunable spend:** defaults are one review pass with verification on; raise `review-passes` for recall or set `min-severity` to trim output.

## FAQ

### Which CLI subscriptions can review my pull requests?

Codex (a ChatGPT Plus or Pro seat, via `codex login`), Cursor, Devin, Kilo, Command Code, Grok Build (`grok login` account auth, with an xAI API key as fallback), and Qoder (Personal Access Token). Existing Cline subscriptions and credits work until January 15, 2027. Each maps to a `model` value and one repo secret in the J-Bot Review action. Claude is supported through your own Anthropic API key or an OpenCode gateway instead — a Claude Pro/Max seat is not a supported CI credential today.

### Does J-Bot Review add any cost on top of my subscription?

No. The action is MIT-licensed open source and adds no per-seat or per-review charge. Reviews run on your own GitHub Actions runner against the seat you already pay for, so the only added cost is normal CI minutes.

### Is my code sent anywhere new?

Not by default. The CLI runs on your runner, and the diff and any code the CLI reads go to its own backend under your account — the same vendor your editor already sends code to. Kilo's gateway also passes them to the model's provider. There is no third-party reviewer service in the loop. The opt-in `jev` preset also sends diffs and code excerpts to TypeSafe for ranking.

### Can J-Bot use more than one backend on a pull request?

Yes. List several models in `model`, separated by commas, such as `codex/default,opencode/deepseek-v4.1-flash`, and pass the credential for each provider. J-Bot draws the model for each session from that list, so you cannot reserve one model for checking findings.

## Related

- **Guide** — [Codex code review in GitHub Actions](https://www.pgupai.com/guides/codex-code-review-github-actions): Your ChatGPT Plus/Pro seat, step by step.
- **Guide** — [Claude code review in GitHub Actions](https://www.pgupai.com/guides/claude-code-review-github-actions): Your Anthropic key, your runner — setup in three steps.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Every input, provider id, and tuning knob.

---

_Markdown representation of [https://www.pgupai.com/guides/cli-subscription-code-review](https://www.pgupai.com/guides/cli-subscription-code-review). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
