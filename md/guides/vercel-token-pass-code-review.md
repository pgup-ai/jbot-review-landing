Engineering notes · Experiment

# Vercel Token Pass for AI code review, and why we stayed on OpenCode

By [PGUP AI](https://www.pgupai.com/about) · Published December 27, 2026

J-Bot Review can now review pull requests on Vercel Token Pass, a $5-a-month plan for open-weight models on Vercel’s AI Gateway. While adding it, we tested whether to build a second review engine on Vercel’s AI SDK. We ran both engines on the same pull request and got a tie, so we kept OpenCode.

## Key results

- OpenCode finished the review in 241 seconds. The AI SDK engine took 277.
- The AI SDK was faster on raw speed, 278 tokens a second against 247. It also made more model calls and wrote more tokens, so the review took longer.
- OpenCode found 1 of 7 known issues and the AI SDK engine found 2. With one run each, that isn’t a real difference.
- Token Pass works through OpenCode’s built-in Vercel provider. It didn’t need a new engine.

**In this article**

- [What Token Pass is](https://www.pgupai.com/guides/vercel-token-pass-code-review#token-pass)
- [Set it up](https://www.pgupai.com/guides/vercel-token-pass-code-review#setup)
- [Testing the AI SDK against OpenCode](https://www.pgupai.com/guides/vercel-token-pass-code-review#test)
- [Why we stayed on OpenCode](https://www.pgupai.com/guides/vercel-token-pass-code-review#decision)
- [What we shipped](https://www.pgupai.com/guides/vercel-token-pass-code-review#shipping)
- [Limits](https://www.pgupai.com/guides/vercel-token-pass-code-review#limits)
- [FAQ](https://www.pgupai.com/guides/vercel-token-pass-code-review#faq)

## What Token Pass is

[Token Pass](https://vercel.com/docs/ai-gateway/token-pass) is a prepaid monthly allowance for a short list of open-weight models. You use it with an AI Gateway API key, so in J-Bot it sits with the gateways, not with the CLI subscriptions. These are Vercel’s terms as of December 27, 2026:

Scroll the table horizontally to see every column.

| Term | Token Pass | Token Pass Plus |
| --- | --- | --- |
| Price | $5 per team per month | $20 per team per month |
| List-price usage it covers | Up to $100, depending on the model | Up to $200, depending on the model |
| DeepSeek V4.1 Flash usage | $50 at the off-peak rate | $100 at the off-peak rate |
| 5-hour limit | 20% of the monthly allowance | None |
| Unused allowance | Doesn’t roll over | Doesn’t roll over |

The covered models are DeepSeek V4.1 Flash and its 1017 and 1214 versions, GLM 5.3, GLM 5.3 Flash, GLM 5.4, Kimi K3, Kimi K3.1 Pro and Amazon Ergo 1.0. Vercel says these requests have zero data retention and aren’t used for training. Our test below covers only DeepSeek V4.1 Flash.

## Set it up

Subscribe on Vercel, then create a key that can only use Token Pass:

`Terminal`

```
vercel ai-gateway api-keys create --name jbot-review --token-pass
```

Save the key as the repository secret `AI_GATEWAY_API_KEY`, and use this review step in your workflow:

`.github/workflows/jbot-review.yml · review step`

```yaml
- uses: pgup-ai/jbot-review-action@v0
  with:
    model: vercel/deepseek/deepseek-v4.1-flash-1214
    ai-gateway-api-key: ${{ secrets.AI_GATEWAY_API_KEY }}
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

The `--token-pass` flag matters. When the allowance runs out, a Token Pass key returns an error. A standard key keeps going on your paid AI Gateway credits, and may use another host with different data terms. The full workflow file is on the [homepage](https://www.pgupai.com/#setup).

## Testing the AI SDK against OpenCode

J-Bot runs its reviews on the [OpenCode](https://opencode.ai) server. OpenCode runs the loop that lets the model read files, search and report findings. Vercel’s [AI SDK](https://ai-sdk.dev) gives you the parts to write that loop yourself. We wrote a test engine on it to see if a direct path to the gateway would be faster or find more.

On December 27, 2026 we ran both engines at the same time on one pull request from a private codebase. Both used `deepseek/deepseek-v4.1-flash-1214` at low effort. The pull request had 7 known issues.

Scroll the table horizontally to see every column.

| Measure | OpenCode 2.3.2 | AI SDK 7.1.21 (test engine) |
| --- | --- | --- |
| Raw speed, median of 4 calls | 247 tokens/s, 0.28 s to first token | 278 tokens/s, 0.35 s to first token |
| Review time | 241 s | 277 s |
| Speed during the review | 158 tokens/s | 174 tokens/s |
| Output and reasoning tokens | 80k | 97k |
| Model calls | 34 | 43 |
| Input read from cache | 73% | 85% |
| Findings posted | 5 | 3 |
| Known issues found, of 7 | 1 | 2 |

The AI SDK engine generated tokens about 10% faster during the review. It also made 9 more model calls and wrote about 21% more tokens, so it finished 36 seconds later. It reused more cached input, and it posted fewer findings but matched one more known issue.

## Why we stayed on OpenCode

This is a tie. The same review can vary by more than these gaps from one run to the next. In our [DeepSeek Harness test](https://www.pgupai.com/guides/opencode-vs-deepseek-harness-code-review), repeat runs of one setup differed by about 30% in time and by a couple of issues.

A second engine also has a standing cost. We would have to build and maintain our own tool loop, permissions, retries and usage tracking, and test every change twice. A tie doesn’t pay for that. OpenCode already has a Vercel provider, so we could add Token Pass without a new engine.

## What we shipped

- **A `vercel` provider.** Set `model` to `vercel/<vendor>/<model>` and pass `ai-gateway-api-key`. It runs through OpenCode, and prompt caching is on.
- **Model pools that move on.** If the allowance is used up, a pool moves to an entry from another provider. If a model isn’t in the plan, the pool tries the next model. The 5-hour limit gets the normal rate-limit handling.
- **Effort set per model.** DeepSeek V4.1 Flash runs at low effort and GLM 5.3 at high, unless you change it with `model-options`.

The AI SDK engine was a test. It isn’t in J-Bot Review.

## Limits

- This is one pull request with one run per engine. It can’t show a small difference in speed or quality.
- The engines called different gateway endpoints. OpenCode used the OpenAI-compatible `/v1`, and the AI SDK used its own `/v4/ai`. Some of the speed gap may come from that.
- The test used OpenCode 2.3.2. J-Bot pinned 2.5.0 at the time, so the shipped version may behave differently.
- Known issues are problems already identified on the pull request. A real finding outside that list doesn’t count.
- We haven’t measured how many reviews a $5 allowance covers.

For how we measure review quality, see [how to evaluate AI code review](https://www.pgupai.com/guides/evaluate-ai-code-review). For other ways to run this model, see the [DeepSeek V4.1 Flash guide](https://www.pgupai.com/guides/deepseek-v4-1-flash-code-review-github-actions).

## FAQ

### Can I use Vercel Token Pass for AI code review?

Yes. Create an AI Gateway key that is limited to Token Pass, save it as the repository secret `AI_GATEWAY_API_KEY`, and set J-Bot Review’s model to `vercel/deepseek/deepseek-v4.1-flash-1214`. Vercel says Token Pass works with any agent or app connected to AI Gateway.

### How much does Vercel Token Pass cost?

Token Pass is $5 per team per month and Token Pass Plus is $20, as of December 27, 2026. Vercel says the $5 plan covers up to $100 of list-price usage depending on the model. For DeepSeek V4.1 Flash it lists $50 at the off-peak rate. J-Bot Review adds no charge of its own.

### What happens when the Token Pass allowance runs out?

A key limited to Token Pass stops working until the allowance resets. A standard AI Gateway key switches to your paid credits and can use other hosts. In a J-Bot model pool, a used-up allowance moves the review to an entry from another provider.

### Is Vercel’s AI SDK better than OpenCode for code review?

Our test doesn’t show that. On one pull request, OpenCode finished in 241 seconds and found 1 of 7 known issues. A test engine on the AI SDK took 277 seconds and found 2. One run each can’t separate them.

### Does Token Pass keep my code?

Vercel says no: Token Pass requests have zero data retention and aren’t used for training. If a standard key falls back to another host, that promise doesn’t carry over unless your team turns on zero data retention for the whole gateway.

---

_Markdown representation of [https://www.pgupai.com/guides/vercel-token-pass-code-review](https://www.pgupai.com/guides/vercel-token-pass-code-review). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
