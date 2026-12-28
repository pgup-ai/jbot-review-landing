# Space Bunny code review: test results for a retired model

Published September 26, 2026 · updated December 27, 2026 after the model was retired · tests run in September 2026

**Space Bunny is gone from every gateway we checked.** On December 27, 2026 we found no Space Bunny route on OpenCode, OpenRouter, Kilo, Cline or Command Code. It was an anonymous model with a 1M-token context window, listed at $0 from 2026-09-23, and it was our free pick that month. For a free model that works today, see [which free model to use](https://www.pgupai.com/guides/free-ai-models-code-review). Our test results are below.

> **Retired · checked December 27, 2026**
>
> If your workflow still names a `space-bunny` id, change `model`. The closest swap for speed is `opencode/muse-ember-1.1-free`. OpenCode only offers it in some regions. Elsewhere, use `opencode/deepseek-v4.1-flash-free`. Both need `opencode-api-key`, so if you ran Space Bunny through another provider, replace that provider’s key input too.

## Reasoning effort was the setting that mattered

We ran Space Bunny on four pull requests from a production TypeScript monorepo, with 27 issues that developers had already accepted, two runs per setting:

- **Low:** 2.5 known issues, 68 s median review. Space Bunny reasoned for about a thousand tokens per session and posted about one finding.
- **Medium:** 3.0 known issues, 94 s.
- **High:** 6.5 known issues, 251 s.

High effort found more than twice as many issues for 3.7 times the wall time, so J-Bot made it the default for this model.

Why effort helps, and what else we tested, is in [How do you get better code reviews from free AI models?](https://www.pgupai.com/guides/free-model-code-review-quality)

## What we knew about Space Bunny

- **Context.** OpenCode listed a 1,048,576-token window with up to 524,288 output tokens. OpenRouter and Kilo listed 1,000,000.
- **Speed.** At low effort it finished our test pull requests in about 50 seconds, where MiMo V2.6 Flash’s free route took about 24 minutes.
- **Origin.** Unknown. The catalogs called it a stealth or anonymous model, and none named a lab.
- **Data.** OpenRouter said the provider kept prompts and completions but didn’t train on them. The other listings stated no policy.

## FAQ

### Is Space Bunny still available?

No. On December 27, 2026 it was no longer listed on OpenCode, OpenRouter, Kilo, Cline or Command Code, free or paid. It was $0 on several gateways when it launched in September 2026.

### Who made Space Bunny?

No catalog said. The gateways listed it as a stealth or anonymous model from 2026-09-23.

### Which reasoning effort worked best for Space Bunny?

High effort. On four test pull requests it found 6.5 of 27 known issues at high effort against 2.5 at low, with the median review rising from 68 to 251 seconds.

### What should I use instead of Space Bunny?

Muse Ember 1.1 for speed, if OpenCode offers it in your region, or DeepSeek V4.1 Flash for depth. Both are $0 on OpenCode Zen for a limited time as of December 27, 2026, and both need an OpenCode API key.

## Related

- **Guide** — [Which free model to use](https://www.pgupai.com/guides/free-ai-models-code-review): The free models that work now, with limits and data terms.
- **Engineering** — [Better reviews from free models](https://www.pgupai.com/guides/free-model-code-review-quality): Effort and a second pass moved recall. Prompts and filters didn’t.
- **Docs** — [Action reference](https://github.com/pgup-ai/jbot-review-action#readme): Every input, provider id and tuning knob.

---

_Markdown representation of [https://www.pgupai.com/guides/space-bunny-code-review-github-actions](https://www.pgupai.com/guides/space-bunny-code-review-github-actions). Site map: [https://www.pgupai.com/sitemap.xml](https://www.pgupai.com/sitemap.xml) · Fact sheet for agents: [https://www.pgupai.com/llms.txt](https://www.pgupai.com/llms.txt)._
