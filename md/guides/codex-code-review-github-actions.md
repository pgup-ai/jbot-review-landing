# Codex code review in GitHub Actions

Updated December 27, 2026 · applies to pgup-ai/jbot-review-action v0

**The ChatGPT Plus or Pro seat you already pay for can review your pull requests.** J-Bot Review — an open-source (MIT) GitHub Action — drives the Codex CLI inside your own GitHub Actions: run `codex login` once locally, save the credential as one repo secret, commit one workflow file. Every non-draft PR gets checked findings on the changed lines, with **no API key, no per-token bill, and $0 added** by J-Bot.

> **This is the seat-reuse path**
>
> This setup reuses your ChatGPT subscription. The same idea works for **Cursor, Devin, Kilo, Command Code, Grok Build, and Qoder** seats: [CLI subscription code review →](https://www.pgupai.com/guides/cli-subscription-code-review)

## Setup in three steps

1. **Copy the credential.** Run `codex login` locally (it signs into your ChatGPT Plus/Pro account), then save the contents of `~/.codex/auth.json` as the repository secret `CODEX_AUTH_JSON` (_Settings → Secrets and variables → Actions_). The secret is the whole file, not a key inside it.
2. **Commit the workflow.** Add the file below as `.github/workflows/jbot-review.yml`.
3. **Open a pull request.** Codex reviews the pull request on your runner and posts review comments with a verdict.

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
          model: codex/default
          codex-auth: ${{ secrets.CODEX_AUTH_JSON }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## What Codex reviews, exactly

- **The changes in the PR,** with access to your checkout for context. After a later push, J-Bot may review only the affected files.
- **Your house rules:** the reviewer discovers `AGENTS.md`, `REVIEW.md`, `.coderabbit.yaml`, `greptile.json`, and Cursor rules, and reviews against them.
- **Checked findings:** a separate session tries to confirm or refute each finding. Refuted findings are dropped, and unconfirmed ones are listed apart in the review summary.

## Cost & privacy

- **$0 beyond the seat.** Reviews consume your ChatGPT plan's Codex usage allowance — the same budget as your local Codex sessions — plus normal CI minutes. J-Bot adds no charge.
- **No new data recipient by default:** the diff and any code Codex reads go to OpenAI under your own account — the vendor your editor sessions already talk to. There is no third-party reviewer service in between. The opt-in `jev` preset also sends diffs and code excerpts to TypeSafe for ranking.
- **Credential hygiene:** `auth.json` is a password-equivalent. Keep it in GitHub Actions **secrets** (never variables), and check your plan's terms for CI/automation use. On `pull_request` events GitHub strips secrets from fork PRs.
- **Trusted PRs only.** Codex runs in its own read-only mode, but it inherits the job's environment, including the GitHub token and provider keys. Don't use it on pull requests from people you don't trust.

## FAQ

### Can I use my ChatGPT Plus or Pro subscription for automated code review?

Yes. Codex authenticates with the credential your local `codex login` creates from a ChatGPT Plus/Pro account, and J-Bot Review drives that CLI inside your own GitHub Actions — so the seat you already pay for reviews your pull requests. No API key and no per-token bill; J-Bot itself adds no charge. Check that your plan's terms allow CI use.

### Where does the CODEX_AUTH_JSON secret come from?

Run `codex login` on your machine, then copy the entire contents of `~/.codex/auth.json` into a repository secret named `CODEX_AUTH_JSON`. The secret is the whole file, not a key inside it. Treat it like a password: store it only as a GitHub Actions secret, never as a variable.

### Can Codex modify my code from CI?

No. J-Bot runs Codex in its read-only mode, and the workflow grants write access only to pull requests and issues, for comments and reactions; `contents` stays read-only. Codex still inherits the job's environment, including its tokens, so use it only on pull requests from people you trust. On `pull_request` events GitHub strips secrets from fork PRs.

### What does Codex code review cost per PR?

Nothing beyond the ChatGPT Plus/Pro subscription you already pay for, plus normal CI minutes. J-Bot Review is MIT-licensed and adds no per-seat or per-review charge. Reviews consume your plan's Codex usage allowance, so heavy PR volume shares the same budget as your local Codex sessions.

## Related

- **Guide** — [Review PRs with a CLI subscription](https://www.pgupai.com/guides/cli-subscription-code-review): Cursor, Devin, Kilo, Command Code, Grok Build, Qoder — the full per-CLI setup table.
- **Guide** — [Claude code review in GitHub Actions](https://www.pgupai.com/guides/claude-code-review-github-actions): Your Anthropic key, your runner — setup in three steps.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Every input, provider id, and tuning knob.

---

_Markdown representation of [https://www.pgupai.com/guides/codex-code-review-github-actions](https://www.pgupai.com/guides/codex-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
