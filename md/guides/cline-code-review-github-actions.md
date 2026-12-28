# Cline code review in GitHub Actions

Updated December 27, 2026 · applies to pgup-ai/jbot-review-action v0

J-Bot Review runs Cline in your GitHub Actions runner to review pull requests. Use a `cline-pass/…` model for a Cline subscription or a `cline/…` model for credits. Setup takes a credential file and a workflow. J-Bot is MIT-licensed and adds no fee; your Cline usage and CI minutes are billed as usual.

> **Ends January 15, 2027**
>
> [Cline is joining Replit](https://docs.cline.bot/joining-replit). New account sign-ups are closed, and ClinePass and Cline credits stop working on January 15, 2027. This setup needs one of them. To start fresh, pick another CLI from the [CLI subscription guide](https://www.pgupai.com/guides/cli-subscription-code-review).

## Setup in three steps

1. **Copy the credential.** Run `cline auth` locally, then save the entire contents of `~/.cline/data/settings/providers.json` as the repository secret `CLINE_AUTH_JSON` (_Settings → Secrets and variables → Actions_).
2. **Commit the workflow.** Add the file below as `.github/workflows/jbot-review.yml` — pick `cline-pass/default` (subscription) or `cline/default` (credits).
3. **Open a pull request.** Cline reviews the pull request on your runner. J-Bot checks the findings before posting review comments and a verdict.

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
          model: cline-pass/default     # subscription; use cline/default for credits
          cline-auth: ${{ secrets.CLINE_AUTH_JSON }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## What lands on the PR

- Comments point to the relevant changed lines. A first review covers the full diff; after a later push, J-Bot may review only the affected files.
- A separate session tries to confirm or refute each finding. Refuted findings are dropped, and unconfirmed ones are listed apart in the review summary.
- J-Bot reads review guidelines from your repo: `AGENTS.md`, `REVIEW.md`, `.coderabbit.yaml`, `greptile.json`, Cursor rules.
- **Trusted PRs only.** Cline runs in plan mode, but it approves every tool, including shell and writes. It also loads `.cline/hooks` and `.clinerules` from the checkout. Don't use it on pull requests from people you don't trust.

## Cost & privacy

- Cline charges your subscription (`cline-pass`) or credit balance (`cline`). GitHub Actions usage is billed separately.
- To choose a model, set `model` to `cline-pass/glm-5.3` or `cline/deepseek/deepseek-v4.1-flash`.
- J-Bot reads the auth token from `providers.json`. Store the file in an Actions secret. GitHub doesn't pass that secret to fork PRs in this workflow. Check your plan's terms for CI use.

## FAQ

### Can I use my Cline subscription for automated code review?

Yes, until January 15, 2027, when ClinePass and Cline credits end. New Cline account sign-ups are already closed. Set `model: cline-pass/default` to use a subscription or `model: cline/default` to use credits. Both run on your GitHub Actions runner and use the same credential file.

### Where does the CLINE_AUTH_JSON secret come from?

Run `cline auth` on your machine, then copy the entire contents of `~/.cline/data/settings/providers.json` into an Actions repository secret named `CLINE_AUTH_JSON`. Treat this file like a password.

### What is the difference between cline and cline-pass models?

`cline` uses your credits; `cline-pass` uses your subscription. Model names also differ: use `cline/<type>/<model>` (for example `cline/deepseek/deepseek-v4.1-flash`) or `cline-pass/<model>` (for example `cline-pass/glm-5.3`). `cline/default` and `cline-pass/default` use the default for each.

## Related

- **Guide** — [Review PRs with a CLI subscription](https://www.pgupai.com/guides/cli-subscription-code-review): Codex, Cursor, Devin, Kilo, Command Code, Grok Build, Qoder — the full per-CLI setup table.
- **Guide** — [Codex code review in GitHub Actions](https://www.pgupai.com/guides/codex-code-review-github-actions): Set up reviews with your ChatGPT Plus/Pro subscription.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Inputs, provider IDs, and configuration options.

---

_Markdown representation of [https://www.pgupai.com/guides/cline-code-review-github-actions](https://www.pgupai.com/guides/cline-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
