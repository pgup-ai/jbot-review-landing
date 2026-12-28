# Cursor code review in GitHub Actions

Updated December 27, 2026 · applies to pgup-ai/jbot-review-action v0

**Your Cursor subscription can double as a PR reviewer.** J-Bot Review is an MIT-licensed GitHub Action that runs the Cursor CLI inside your own CI. Setup is one personal API key and one workflow file; after that, every non-draft pull request gets checked findings on the changed lines. J-Bot adds **nothing to the bill**.

> **Cursor is now Grok Build**
>
> Existing Cursor plans keep working. This setup uses the older `cursor-agent` CLI, which signs in with a personal API key. If you use the newer `grok` CLI, follow the [Grok Build guide](https://www.pgupai.com/guides/grok-code-review-github-actions). For other seats, see the [CLI subscription guide](https://www.pgupai.com/guides/cli-subscription-code-review).

## Setup in three steps

1. **Add the secret.** Create a personal key on the [API Keys](https://grok.com/dashboard/api-keys) page, with permission to sign in to the CLI and SDK, and save it as the repository secret `CURSOR_API_KEY` (_Settings → Secrets and variables → Actions_).
2. **Commit the workflow.** Add the file below as `.github/workflows/jbot-review.yml`.
3. **Open a pull request.** The Cursor CLI reviews the pull request on your runner and posts review comments with a verdict.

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
          model: cursor/default
          cursor-api-key: ${{ secrets.CURSOR_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## What the review covers

- **Your Cursor rules come along.** The reviewer picks up the same rules files your editor already uses, plus `AGENTS.md`, `REVIEW.md`, `.coderabbit.yaml`, and `greptile.json`.
- **The changes in the PR,** with access to your checkout for context. After a later push, J-Bot may review only the affected files.
- A separate session tries to confirm or refute each finding. Refuted findings are dropped, and unconfirmed ones are listed apart in the review summary.

## Cost & privacy

- Reviews bill to the Cursor plan you already have. J-Bot charges nothing; CI minutes are the only extra.
- By default, the diff and any code the CLI reads go only to Cursor's backend, the vendor your editor already uses. There's no reviewer service in the middle. The opt-in `jev` preset also sends diffs and code excerpts to TypeSafe for ranking.
- `CURSOR_API_KEY` belongs in Actions secrets, not variables. GitHub strips secrets from fork PRs, so outside contributors can't spend your seat. Worth a skim of your plan's terms on CI use, too.
- **Trusted PRs only.** The Cursor CLI runs in its own plan mode, but it inherits the job's environment, including the GitHub token and provider keys. Don't use it on pull requests from people you don't trust.

## FAQ

### Can I use my Cursor subscription for automated code review?

Yes. J-Bot Review drives the Cursor CLI (`cursor-agent`) inside your own GitHub Actions, authenticated with your personal API key — so the seat you already pay for reviews your pull requests. `cursor/default` uses your account's default model, or name one as `cursor/<model>`. J-Bot itself adds no charge. Check that your plan's terms allow CI use.

### Where does the CURSOR_API_KEY secret come from?

Create a personal API key at [grok.com/dashboard/api-keys](https://grok.com/dashboard/api-keys) and give it permission to sign in to the CLI and SDK. Save it as a repository secret named `CURSOR_API_KEY` (_Settings → Secrets and variables → Actions_), never as a variable. New keys expire within a year.

### Can Cursor modify my code from CI?

No. J-Bot runs the Cursor CLI in plan mode, and the workflow grants write access only to pull requests and issues, for comments and reactions; `contents` stays read-only. The CLI still inherits the job's environment, including its tokens, so use it only on pull requests from people you trust. On `pull_request` events GitHub strips secrets from fork PRs.

## Related

- **Guide** — [Review PRs with a CLI subscription](https://www.pgupai.com/guides/cli-subscription-code-review): Codex, Devin, Kilo, Command Code, Grok Build, Qoder — the full per-CLI setup table.
- **Guide** — [Codex code review in GitHub Actions](https://www.pgupai.com/guides/codex-code-review-github-actions): Your ChatGPT Plus/Pro seat, step by step.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Every input, provider id, and tuning knob.

---

_Markdown representation of [https://www.pgupai.com/guides/cursor-code-review-github-actions](https://www.pgupai.com/guides/cursor-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
