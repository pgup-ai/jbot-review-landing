# Grok Build code review in GitHub Actions

Updated December 27, 2026 · applies to pgup-ai/jbot-review-action v0

**The Grok account you already sign into can review your pull requests.** J-Bot Review — an open-source (MIT) GitHub Action — drives Grok Build headlessly inside your own CI: `grok login --device-auth` once, one `GROK_AUTH_JSON` secret, one workflow file. Account auth is the preferred credential, an xAI API key the explicit fallback, and J-Bot adds **$0** on top.

> **Expect to renew the login**
>
> Grok refreshes its login tokens, and J-Bot doesn't save the new ones back to your secret. On GitHub-hosted runners the saved login may stop working, and you'll need to run `grok login` and update the secret. An xAI API key avoids this. For other seats, see the [CLI subscription guide](https://www.pgupai.com/guides/cli-subscription-code-review).

## Setup in three steps

1. **Copy the credential.** Run `grok login --device-auth` locally, then save the whole contents of `~/.grok/auth.json` as the repository secret `GROK_AUTH_JSON` (_Settings → Secrets and variables → Actions_). The secret is the entire file — the same whole-file pattern as Codex and Kilo.
2. **Commit the workflow.** Add the file below as `.github/workflows/jbot-review.yml`.
3. **Open a pull request.** Grok Build reads the diff and posts review comments on the changed lines, with a verdict. A separate session tries to confirm or refute each finding first.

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
          model: grok/default          # account auth; xai-api-key is the fallback
          grok-auth: ${{ secrets.GROK_AUTH_JSON }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Account auth first, API key second

- `grok/…` models are separate from `xai/…` models, which call the xAI API directly with `XAI_API_KEY`.
- The `xai-api-key` input is used only when `grok-auth` is _absent_. An expired login therefore fails loudly; it cannot silently switch the run onto per-token API billing.
- One credential is enough. If you set both, account auth wins.

## Cost, privacy & what the session can't do

- **$0 added by J-Bot** — MIT-licensed action, no reviewer SaaS, no per-seat bill. Reviews run against your Grok account (or your xAI key), plus normal CI minutes.
- **No new data recipient by default:** the diff goes to xAI under your own account — the same vendor your Grok chats already reach. No reviewer service sits in between. The opt-in `jev` preset also sends diffs and code excerpts to TypeSafe for ranking.
- **Headless, with no tools:** edits, shell, MCP, web access, memory, and subagents are all disabled for the review session.
- **Hermetic workspace:** Grok Build receives the review prompt in an empty temporary directory, so repository Grok config, plugins, and hooks never run.
- **No checkout access:** the diff is embedded in the prompt, so Grok Build can't open other files in your repo. J-Bot splits a large diff into pages.
- GitHub strips secrets from fork PRs on `pull_request` events, so outside contributors can't exfiltrate your login.

## FAQ

### Can J-Bot Review use my Grok subscription to review pull requests?

Yes — through Grok Build account auth. Run `grok login --device-auth` locally and save the whole contents of `~/.grok/auth.json` as the repository secret `GROK_AUTH_JSON`; reviews then run on your Grok account. If you'd rather pay per token, an xAI API key (`xai-api-key`) works as the fallback credential.

### What is the difference between grok and xai models?

`grok/…` models drive the Grok Build CLI on your account auth. `xai/…` models call the xAI API directly with `XAI_API_KEY`. With `grok/…` models the API key is used only when account auth is absent — so an expired login fails loudly instead of silently switching the run to per-token API billing.

### How locked down is the Grok Build review session?

It runs headless with edits, shell, MCP, web access, memory, and subagents disabled, in an empty temporary directory. It has no access to your checkout, so repository Grok config, plugins, and hooks never run. The diff is embedded in the review prompt, and J-Bot splits a large diff into pages.

## Related

- **Guide** — [Review PRs with a CLI subscription](https://www.pgupai.com/guides/cli-subscription-code-review): Models, secrets, and credential sources for each seat, side by side.
- **Guide** — [Codex code review in GitHub Actions](https://www.pgupai.com/guides/codex-code-review-github-actions): Your ChatGPT Plus/Pro seat, step by step.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Every input, provider id, and tuning knob.

---

_Markdown representation of [https://www.pgupai.com/guides/grok-code-review-github-actions](https://www.pgupai.com/guides/grok-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
