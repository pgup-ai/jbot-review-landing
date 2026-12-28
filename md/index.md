Bring your own model — J-Bot adds $0 per seat

# Code review that runs inside your own CI.

An open-source agentic PR reviewer as a single GitHub Action. It runs on your runner, reviews with the model you already pay for, and posts diff-anchored findings back — no SaaS, no per-seat bill.

[Add to your repo](https://www.pgupai.com/#setup) [View source](https://github.com/pgup-ai/jbot-review)

[On GitHub Marketplace · **MIT licensed**](https://github.com/marketplace/actions/j-bot-code-review)

**$0** — per seat

**1 file** — to install

**30+** — providers & CLIs

**6,300+** — [review runs](https://www.pgupai.com/#proof)

`.github/workflows/jbot-review.yml`

```yaml
name: J-Bot Code Review
on:
  pull_request:
    types: [opened, reopened, ready_for_review, synchronize]

concurrency:
  group: jbot-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }
      - uses: pgup-ai/jbot-review-action@v0
        with:
          # Billed by OpenCode. Free for now: opencode/deepseek-v4.1-flash-free
          # Another provider also needs its own key input.
          model: ${{ vars.JBOT_REVIEW_MODEL || 'opencode/deepseek-v4.1-flash' }}
          opencode-api-key: ${{ secrets.OPENCODE_API_KEY }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Bring a model key or reuse a coding subscription

### Model APIs & gateways

OpenCode Zen (free models) · OpenCode Go · Claude · OpenAI · Gemini · DeepSeek · Z.ai · Qwen · Kimi · MiniMax · MiMo · Grok · Nvidia · OpenRouter · Poolside (direct API) · Fireworks · Mistral · [Vercel AI Gateway (Token Pass)](https://www.pgupai.com/guides/vercel-token-pass-code-review) · TokenRouter · + more

### CLI subscriptions

Codex · Cursor · Devin · Cline · Kilo · Grok Build · Command Code · Qoder · DimAgent · Mistral Vibe

### Custom endpoints

LiteLLM · vLLM · Ollama · + any OpenAI-compatible

### Or start at $0 — free models we’ve tested

Muse Ember 1.1 · DeepSeek V4.1 Flash · MiMo V2.6 Flash

**Muse Ember 1.1:** the fast option, not the most thorough. Our reviews took about 1 to 3.5 minutes. It tied DeepSeek V4.1 Flash in one test (5 of 23 known issues each) and trailed it in another (4 against 7 of 24). $0 on OpenCode (`opencode/muse-ember-1.1-free`), in some regions only. OpenCode says prompts aren’t used for training but are kept for 30 days.

**DeepSeek V4.1 Flash:** the thorough option. $0 on OpenCode (`opencode/deepseek-v4.1-flash-free`). One review on the free route took 344 seconds. OpenCode says the provider keeps no data and doesn’t train on it. [Compare routes →](https://www.pgupai.com/guides/deepseek-v4-1-flash-code-review-github-actions)

**MiMo V2.6 Flash:** $0 on OpenCode (`opencode/mimo-v2.6-flash-free`), but slow. Our reviews took 23 to 27 minutes. [Setup and timings →](https://www.pgupai.com/guides/mimo-v2-6-flash-code-review-github-actions)

Checked December 27, 2026. OpenCode offers all three for a limited time, and free routes change often. Command Code plans include some free models too. [Which free model to pick →](https://www.pgupai.com/guides/free-ai-models-code-review)

ACP gateway · private beta

### Keep provider credentials on your machine.

Route a J-Bot review through its ACP gateway to a companion running Codex, Cursor, Devin, or Kilo on a machine you control. Your GitHub workflow uses gateway routing credentials—not the agent’s provider credential.

[See how ACP gateway reviews work →](https://www.pgupai.com/guides/local-agent-code-review)

GitHub Actions connects through your gateway to your companion

See a real review

## Diff-anchored findings. Verified before they post.

A separate session tries to disprove each finding first — so what lands on your PR is signal, not a wall of nits.

jbot-review bot · reviewed 2 files · 40s ago

src/auth/session.ts

```diff
@@ -41,7 +41,9 @@ export async function createSession(
-  const token = jwt.sign(payload, SECRET)
+  const token = jwt.sign(payload, SECRET, {
+    algorithm: req.headers['x-alg'] || 'HS256'
+  })
```

● Blocking security · verified

**Attacker-controlled JWT algorithm.** The signing algorithm is read from a request header, so a caller can force `none` or swap to a key-confusion attack. Pin the algorithm server-side:

```
jwt.sign(payload, SECRET, { algorithm: 'HS256' })
```

Needs changes before approval 1 blocking · 2 nits demoted

First review reads the full diff · refuted findings dropped, unconfirmed ones listed apart

[See a real J-Bot review on a live pull request →](https://github.com/pgup-ai/jbot-review/pull/78#pullrequestreview-4619619627)

**6,300+** — review runs

**4.2M+** — diff lines reviewed

**1B+** — tokens consumed

All first-party usage · Since June 2026

How it works

## One file of setup. Zero servers to run.

A Docker container action. GitHub runs it on your runner, reviews your checkout, and posts back. The default engine, OpenCode, can run shell commands but blocks common ones that change files. Cline and Mistral Vibe approve every shell command, and several CLI backends are for [trusted pull requests only](https://github.com/pgup-ai/jbot-review/blob/main/docs/providers.md#security). By default, J-Bot sends your code only to the model you bring.

01

### Add the workflow

Commit one YAML file to .github/workflows and add an OpenCode gateway key or CLI credential as a repo secret.

secrets: OPENCODE_API_KEY

02

### It runs in your CI

On each PR, Actions starts your selected backend in the container and reviews the full diff with least-privilege permissions. After a later push, it may review only the affected files.

contents: read · pull-requests: write

03

### Verified reviews post

A separate session tries to confirm or refute each finding, then diff-anchored comments and a verdict land on the PR.

good to go from jbot-review

Features

## Enterprise-grade review. Zero lock-in.

### Your key, your runner

Bring the gateway key or CLI credential as a repo secret. By default, J-Bot sends your code only to the model you chose, on your own account.

### No added J-Bot bill

Use a provider's free model route, reuse a CLI seat, or pick a provider model on your own account. J-Bot adds no per-review bill.

### Native to GitHub CI

A standard container action in your own CI, with smaller images that start faster. No SaaS account and no third-party reviewer in the loop.

### Tune depth and cost

Start with the defaults, then adjust shards, review passes, and finding verification as your repositories grow.

### Reads your house rules

Discovers AGENTS.md, REVIEW.md, .coderabbit.yaml, greptile.json and Cursor rules, then reviews against them.

### Runs before you push

Clone the reviewer and run the same review on your local branch. It posts nothing and needs no GitHub token.

Ownership & cost

## A reviewer you own, not a service you rent.

### Hosted SaaS reviewers

rented

From $1 / review, or $40 / seat

Your code is uploaded to the reviewer’s own servers and model.

A reviewer bill that grows with your team or your pull requests.

Locked to the models the vendor chose for you.

Closed pipeline you cannot read, audit, or fork.

### J-Bot Review

owned

$0 / seat · any team size

Runs in your runner. By default, J-Bot sends your code only to the model you pick, on your own key.

Can be free with your provider’s free models, or reuse a CLI seat you already pay for.

Any provider, model, or supported CLI. Swap with one repo variable.

Open action you can pin, audit, and self-host anywhere.

Full comparisons: [CodeRabbit](https://www.pgupai.com/compare/coderabbit-alternative) · [Greptile](https://www.pgupai.com/compare/greptile-alternative) · [Qodo](https://www.pgupai.com/compare/qodo-alternative) · [Cubic](https://www.pgupai.com/compare/cubic-alternative)

GitHub App · private beta

## The same reviewer, managed for you.

The Action stays the no-server way to run J-Bot Review. The GitHub App runs the same reviewer from a dashboard instead: install it on a repo, add your own model keys — encrypted at rest, shown as last-4 only — and pull requests get reviewed with no workflow file to maintain. Reviews execute on ephemeral GitHub Actions runners.

Dashboard config: primary + verification model, a severity gate, PR triggers — or comment `@jbot review`

Per-run review history — duration, cost, tokens — with retry

Usage and quota meters per key

Schematic preview of the J-Bot Review dashboard: review configuration and review history panes

FAQ

## Questions, answered.

### Can I use my Claude, Codex, or Cursor subscription for automated code review?

Yes for Codex (a ChatGPT Plus/Pro seat), Cursor, Devin, Cline (until January 15, 2027, when ClinePass and Cline credits end), Kilo, Command Code, Grok Build, Qoder, DimAgent, and Mistral Vibe (experimental): J-Bot Review drives those coding-agent CLIs inside your own GitHub Actions, so a seat you already pay for reviews every pull request. Claude runs through your own Anthropic API key or an OpenCode gateway instead — a Claude Pro/Max seat is not a supported CI credential today. See the [CLI subscription guide](https://www.pgupai.com/guides/cli-subscription-code-review) for setup, or the [provider docs](https://github.com/pgup-ai/jbot-review/blob/main/docs/providers.md) for DimAgent and Mistral Vibe.

### Can J-Bot review a pull request without storing my agent credential in GitHub Actions?

Yes, through the optional private-beta [ACP gateway route](https://www.pgupai.com/guides/local-agent-code-review) for Codex, Cursor, Devin, and Kilo. A companion on a machine you control runs the agent and keeps its provider credential there. GitHub Actions uses gateway routing credentials instead. For private repositories, the companion also needs Git access to create a temporary clone. The gateway relays and journals review prompts and agent transcripts, so run it inside a trust boundary you control.

### My CI runner cannot reach a model provider. Can J-Bot route around that?

Sometimes. Some providers decide what a caller may reach from the IP it arrives on, and GitHub-hosted runners egress from address ranges you do not choose. The optional `opencode-proxy-url` input routes OpenCode's traffic through a proxy you control, such as a static-IP egress your platform team already runs. J-Bot verifies the proxy before trusting it, scopes it to the OpenCode process rather than exporting it globally, skips it entirely on fork-head pull requests, and falls back to the direct route if verification fails, so a broken proxy never costs you a review. Use a dedicated low-privilege credential, and check your provider's terms before using a proxy to reach a route your account is not provisioned for. Full detail in the [Muse Spark guide](https://www.pgupai.com/guides/muse-spark-code-review-github-actions#egress).

### Is J-Bot Review free?

The action itself is MIT-licensed open source and adds no per-seat or per-review charge. You pay only for the model you bring — with a provider's free model route or a CLI seat you already pay for, J-Bot adds $0 on top of your normal CI minutes.

### Is J-Bot Review production-ready? What does v0.2.0 mean?

It is ready to run on real pull requests, with one caveat: it is still a pre-1.0 project. `v0.2.0` was the first public Marketplace release, and the `@v0` tag receives ongoing v0 updates. By default J-Bot posts comment reviews and merge guidance. It approves clean pull requests only if you turn on `auto-approve`, and it never merges or replaces your branch protections. Keep human review in the loop while you tune it for your repositories.

### What does an average J-Bot Review cost?

J-Bot itself costs $0. The model cost depends on the provider, model, diff size, and review settings, so there is no honest one-number average. A run can add $0 with a provider's free model route or a supported CLI seat you already pay for; paid API routes are billed at the provider's rates. When a backend exposes usage, the Action logs its token and cost totals after the review.

### Does J-Bot Review support monorepos and very large diffs?

Yes. J-Bot reads repository-level guidance plus directory-scoped files such as `AGENTS.md` and `REVIEW.md`, so packages in a monorepo can carry their own rules. Large diffs are split into several review pages automatically, and `review-shards: 0` also scales the parallel groups with diff size, up to four. Results are merged. If the main review runs out of time, J-Bot posts what it finished, lists what it did not cover, and fails the job by default. Provider context and concurrency limits still apply.

### Does J-Bot Review support GitLab or Bitbucket?

Not today. The packaged integration is GitHub-only because it runs in GitHub Actions and posts through GitHub's pull-request review APIs. GitLab merge requests and Bitbucket pull requests are not supported yet.

### Does my code get uploaded to a third-party service?

Run as the Action, there is no J-Bot server and no hosted reviewer in the loop, and the checkout stays on your runner. What does leave is the diff and the files the reviewer reads, sent to the model provider you configure, on your own key. The opt-in `jev` preset also sends diffs and code excerpts to TypeSafe for ranking.

### Is there a hosted or GitHub App version of J-Bot Review?

Currently in private beta. The GitHub App runs the same reviewer from a dashboard instead of a workflow file: add your own model keys (encrypted at rest), configure models, a severity gate, and triggers, and see review history and per-key usage meters. Reviews execute on ephemeral GitHub Actions runners. The Action remains the no-server option and is not being replaced.

### How is J-Bot Review different from CodeRabbit or Greptile?

Hosted reviewers run your code through their own servers and charge per review or per seat. In December 2026, CodeRabbit reviews start at $1 each and Cubic starts at $40 per developer per month. J-Bot Review is an open-source GitHub Action that runs in your CI with any model you choose, at $0 per seat. It also reads existing `.coderabbit.yaml` and `greptile.json` rule files, so switching keeps your house rules. Full comparisons: [CodeRabbit](https://www.pgupai.com/compare/coderabbit-alternative) · [Greptile](https://www.pgupai.com/compare/greptile-alternative) · [Qodo](https://www.pgupai.com/compare/qodo-alternative) · [Cubic](https://www.pgupai.com/compare/cubic-alternative).

### Which models and providers does J-Bot Review support?

30+ backends. Model APIs and gateways cover OpenCode Zen and Go, Claude, OpenAI, Gemini, DeepSeek, Grok, Kimi, Z.ai, Mistral, MiMo, NVIDIA, Fireworks, [Poolside](https://www.pgupai.com/guides/poolside-code-review-github-actions), OpenRouter, [Vercel AI Gateway](https://www.pgupai.com/guides/vercel-token-pass-code-review), and TokenRouter. CLI subscriptions cover Codex, Cursor, Devin, Cline, Kilo, Command Code, Grok Build, Qoder, DimAgent, and Mistral Vibe (experimental). Set `model` to `provider/model`, such as `anthropic/claude-sonnet-4-6`, and pass that provider's key. If your provider isn't listed, use `openai-compatible/<model>` for a [LiteLLM proxy, self-hosted vLLM or Ollama server, or internal AI gateway](https://www.pgupai.com/guides/openai-compatible-code-review-github-actions), with a base URL and API key.

### Does it work with private repositories?

Yes. It is a standard container action: if your repository runs GitHub Actions, it can run J-Bot Review. Default permissions are least-privilege — `contents: read`, `pull-requests: write` — and by default J-Bot sends your code only to the model you configured.

## Put it on your next pull request.

One YAML file, one secret, and an agentic reviewer is reading every PR — on your runner, with $0 added by J-Bot.

`- uses: pgup-ai/jbot-review-action@v0`

[Read the docs on GitHub →](https://github.com/pgup-ai/jbot-review-action#readme)

---

_Markdown representation of [https://www.pgupai.com/](https://www.pgupai.com/). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
