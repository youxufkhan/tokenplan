# AI Plan Pricing

Compare AI coding subscriptions, pay-as-you-go API prices, and model benchmarks in USD. The catalog covers U.S., Pakistan, UAE and Saudi storefront offers alongside published USD reference prices, with links to official pricing and purchase pages.

This English adaptation is based on [Awesome Coding Plan by SuperCLI and contributors](https://github.com/supercli-site/awesome-coding-plan). The underlying data and documentation are distributed under [CC BY 4.0](LICENSE). Model benchmarks are credited to [ModelGo](https://modelgo.ai/models/rankings/agent) and [Artificial Analysis](https://artificialanalysis.ai).

[Visit AI Plan Pricing](https://aiplanpricing.yousufkhan.uk/)

Hosted on Cloudflare Pages. Updates to `main` trigger a verified production build.

See [provider sources and billing caveats](docs/PROVIDER-SOURCES.md) for GLM, Kimi, MiMo, Command Code and DeepSeek. New MiMo and Command Code extractors run in observation mode until their results have been reviewed.

## Run locally

Use Node.js 24 or newer and pnpm.

```bash
pnpm install --frozen-lockfile
pnpm -C site install --frozen-lockfile
pnpm -C site dev
```

Open [localhost:5183](http://localhost:5183). Run `pnpm -C site build` to generate the static site in `site/dist`.

## Reading the prices

- Plan tables show prices per billing period. The website also shows monthly equivalents.
- API prices are per million tokens. The site’s blended rate weights uncached input and output 3:1.
- The monthly API estimator uses your input, output and cache-hit share to project spend in the selected market.
- Pakistan estimates use the [recorded daily reference rate](data/markets.json). App Store prices are listed separately from USD reference prices.
- Model value compares Agentic Index points per USD of task cost for models meeting the minimum benchmark score. Variants are listed separately.

## Global subscriptions

| Plan | Provider | Price (USD) | Quota | Models | Multimodal | Buy | Source |
|---|---|---|---|---|---|---|---|
| **Claude Free** | Anthropic | $0.00/mo | Limited usage, resets every 5h and weekly; Claude Code not included | Claude Sonnet 5.6, Claude Haiku 5.5 | ✅ | [Open](https://claude.com/pricing) | [Official](https://claude.com/pricing) |
| **Claude Pro** | Anthropic | $20.00/mo | 1x baseline usage per 5h & weekly; Claude Code included; Fable billed via usage credits | Claude Fable 5.2, Claude Opus 5.6, Claude Sonnet 5.6, Claude Haiku 5.5 | ✅ | [Open](https://claude.com/pricing) | [Official](https://claude.com/pricing) |
| **Claude Max** | Anthropic | $100.00/mo | 5x Pro usage every 5h and every week; Fable up to 50% of weekly limit; $100/mo API credits | Claude Fable 5.2, Claude Opus 5.6, Claude Sonnet 5.6, Claude Haiku 5.5 | ✅ | [Open](https://claude.com/pricing) | [Official](https://claude.com/pricing) |
| **Claude Ultra** | Anthropic | $200.00/mo | No 5-hour limit (verified accounts); 10x Pro weekly usage; $200/mo API credits | Claude Fable 5.2, Claude Opus 5.6, Claude Sonnet 5.6, Claude Haiku 5.5 | ✅ | [Open](https://claude.com/pricing) | [Official](https://claude.com/pricing) |
| **ChatGPT Free (Codex)** | OpenAI | $0.00/mo | Codex quick tasks in desktop app, subject to rollout | GPT-6 Luna | ✅ | [Open](https://chatgpt.com/pricing/) | [Official](https://developers.openai.com/codex/pricing) |
| **ChatGPT Go (Codex)** | OpenAI | $8.00/mo | Lightweight Codex tasks, GPT-6 Luna standard speed in desktop app | GPT-6 Luna | ✅ | [Open](https://chatgpt.com/pricing/) | [Official](https://developers.openai.com/codex/pricing) |
| **ChatGPT Plus (Codex)** | OpenAI | $20.00/mo | Local msgs per 5h (estimates): GPT-6.3 Astra 18-150, GPT-6.2 Astra 6-50, GPT-6.2 Sol 17-180, GPT-6.1 Terra 35-285, GPT-6 Luna 350-3000; weekly limits may apply; extend with credits | GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna | ✅ | [Open](https://chatgpt.com/pricing/) | [Official](https://developers.openai.com/codex/pricing) |
| **ChatGPT Pro (Codex)** | OpenAI | $100.00/mo | Tiers at $100/$200/$500; no 5-hour limit currently; Ultrafast mode on eligible tiers | GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna | ✅ | [Open](https://chatgpt.com/pricing/) | [Official](https://developers.openai.com/codex/pricing) |
| **ChatGPT Business (Codex)** | OpenAI | $25.00/mo | Same per-5h estimates as Plus (Standard Business); extend with credits | GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna | ✅ | [Open](https://chatgpt.com/business/) | [Official](https://developers.openai.com/codex/pricing) |
| **Google AI Pro** | Google | $19.99/mo | Gemini CLI 1,500 req/day; Jules 100 tasks/24h, 15 concurrent; Antigravity higher rate limits + AI credit pool | Gemini Neon, Gemini Helium | ✅ | [Open](https://gemini.google/subscriptions/) | [Official](https://antigravity.google/pricing) |
| **Google AI Ultra** | Google | $99.99/mo | $99.99 = 5x AI Pro; $199.99 = 20x AI Pro; Gemini CLI 2,000 req/day; Jules 300 tasks/24h, 60 concurrent | Gemini Carbon, Gemini Neon, Gemini Helium | ✅ | [Open](https://gemini.google/subscriptions/) | [Official](https://gemini.google/subscriptions/) |
| **Gemini CLI / Code Assist Individual (free)** | Google | $0.00 | 1,000 requests/user/day with Google login; API key free tier 250/day | Gemini (Flash/Pro, per quota) | ✅ | [Open](https://geminicli.com) | [Official](https://geminicli.com/docs/resources/quota-and-pricing/) |
| **Antigravity Individual** | Google | $0.00 | Baseline agent quota, refreshed weekly | Gemini Helium, Gemini Hydrogen | ✅ | [Open](https://antigravity.google/pricing) | [Official](https://antigravity.google/pricing) |
| **Jules (free)** | Google | $0.00 | 15 tasks per rolling 24h, 3 concurrent | Gemini | ✅ | [Open](https://jules.google) | [Official](https://jules.google/docs/usage-limits/) |
| **Copilot Free** | GitHub | $0.00 | 2,000 completions/month; limited chat & agent usage | Claude Haiku 4.5, GPT-5 mini | ✅ | [Open](https://github.com/features/copilot/plans) | [Official](https://github.com/features/copilot/plans) |
| **Copilot Pro** | GitHub | $10.00/mo | $15/mo total GitHub AI Credits (1 credit=$0.01); unlimited completions; Claude Code & Codex agents | Multiple (Claude/GPT/Gemini) | ✅ | [Open](https://github.com/features/copilot/plans) | [Official](https://github.com/features/copilot/plans) |
| **Copilot Pro+** | GitHub | $39.00/mo | $70/mo total AI credits; 4x+ Pro usage; premium models incl. Opus | Claude Opus, Claude Fable 5.2, GPT | ✅ | [Open](https://github.com/features/copilot/plans) | [Official](https://github.com/features/copilot/plans) |
| **Copilot Max** | GitHub | $100.00/mo | $200/mo total AI credits; 2.9x+ Pro+ usage | Claude Opus, Claude Fable 5.2, GPT | ✅ | [Open](https://github.com/features/copilot/plans) | [Official](https://github.com/features/copilot/plans) |
| **Cursor Free** | Cursor | $0.00 | Limited chat and Grok Build agent requests | Grok | ✅ | [Open](https://grok.com/pricing) | [Official](https://grok.com/pricing) |
| **Cursor Plus** | Cursor | $8.00/mo | Base weekly usage pool, Grok models only | Grok | ✅ | [Open](https://grok.com/pricing) | [Official](https://grok.com/pricing) |
| **Cursor Premium** | Cursor | $30.00/mo | 4x Plus weekly usage; third-party models billed separately at API list price | Grok, Multiple | ✅ | [Open](https://grok.com/pricing) | [Official](https://grok.com/pricing) |
| **Cursor Super** | Cursor | $100.00/mo | 15x Plus weekly usage; third-party models billed separately at API list price | Grok, Multiple | ✅ | [Open](https://grok.com/pricing) | [Official](https://grok.com/pricing) |
| **Cursor Ultra** | Cursor | $200.00/mo | 50x Plus weekly usage; third-party models billed separately at API list price | Grok, Multiple | ✅ | [Open](https://grok.com/pricing) | [Official](https://grok.com/pricing) |
| **Devin Free (ex-Windsurf)** | Cognition (Windsurf/Devin) | $0.00 | Light agent quota; unlimited Tab & inline edits | SWE-2 | ✅ | [Open](https://devin.ai/pricing) | [Official](https://devin.ai/pricing) |
| **Devin Pro (ex-Windsurf)** | Cognition (Windsurf/Devin) | $20.00/mo | Daily+weekly refreshing quota; extra usage at API pricing | SWE-2, OpenAI, Claude, Gemini, SpaceXAI | ✅ | [Open](https://devin.ai/pricing) | [Official](https://devin.ai/pricing) |
| **Devin Max (ex-Windsurf)** | Cognition (Windsurf/Devin) | $200.00/mo | Significantly higher weekly quota than Pro (no multiplier given) | SWE-2, Frontier models | ✅ | [Open](https://devin.ai/pricing) | [Official](https://devin.ai/pricing) |
| **Kiro Free** | AWS | $0.00 | 50 credits/month | Claude Sonnet 4.5, Claude Haiku 4.5, Open-weight models | ✅ | [Open](https://kiro.dev/pricing/) | [Official](https://kiro.dev/pricing/) |
| **Kiro Pro** | AWS | $20.00/mo | 1,000 credits/month; add-on $0.04/credit | Premium models | ✅ | [Open](https://kiro.dev/pricing/) | [Official](https://kiro.dev/pricing/) |
| **Kiro Pro+** | AWS | $40.00/mo | 2,000 credits/month | Premium models | ✅ | [Open](https://kiro.dev/pricing/) | [Official](https://kiro.dev/pricing/) |
| **Kiro Pro Max** | AWS | $100.00/mo | 5,000 credits/month | Premium models | ✅ | [Open](https://kiro.dev/pricing/) | [Official](https://kiro.dev/pricing/) |
| **Kiro Power** | AWS | $200.00/mo | 10,000 credits/month | Premium models | ✅ | [Open](https://kiro.dev/pricing/) | [Official](https://kiro.dev/pricing/) |
| **Augment Standard** | Augment Code | $20.00/mo | $20/mo usage (LLM+Context Engine+compute) flat for up to 50 seats; top-ups PAYG | Multiple | ✅ | [Open](https://www.augmentcode.com/pricing) | [Official](https://www.augmentcode.com/pricing) |
| **Augment Business** | Augment Code | $100.00/mo | $100/mo usage flat, up to 50 seats | Multiple | ✅ | [Open](https://www.augmentcode.com/pricing) | [Official](https://www.augmentcode.com/pricing) |
| **Factory Droid Pro** | Factory | $20.00/mo | Baseline rolling rate limits | Multiple | ✅ | [Open](https://factory.com/pricing) | [Official](https://factory.com/pricing) |
| **Factory Droid Plus** | Factory | $100.00/mo | ~5x Pro usage; Droid Computers | Multiple | ✅ | [Open](https://factory.com/pricing) | [Official](https://factory.com/pricing) |
| **Factory Droid Max** | Factory | $200.00/mo | ~10x Pro usage | Multiple | ✅ | [Open](https://factory.com/pricing) | [Official](https://factory.com/pricing) |
| **Zed Personal** | Zed | $0.00 | Free editor; unlimited with own API keys / external agents | BYOK | ✅ | [Open](https://zed.dev/pricing) | [Official](https://zed.dev/pricing) |
| **Zed Pro** | Zed | $10.00/mo | Unlimited edit predictions; $5 tokens included, then API list +10% | GPT-6 Luna, Hosted models | ✅ | [Open](https://zed.dev/pricing) | [Official](https://zed.dev/pricing) |
| **Kilo Code Free / Gateway** | Kilo Code | $0.00 | No subscription; BYOK or provider-rate gateway, no markup | BYOK, Free models via Auto Free | ✅ | [Open](https://kilo.ai/pricing) | [Official](https://kilo.ai/pricing) |
| **Kilo Pass** | Kilo Code | $19.00/mo | Starter $19→up to $26.60 credits; Pro $49→$68.60; Expert $199→$278.60 (up to 50% bonus) | 500+ models | ✅ | [Open](https://kilo.ai/pricing) | [Official](https://kilo.ai/pricing) |
| **Qoder Free** | Qoder | $0.00 | Limited user messages; 2-week Pro trial (300 credits) | Basic models | ✅ | [Open](https://qoder.com/pricing) | [Official](https://docs.qoder.com/account/pricing) |
| **Qoder Lite** | Qoder | $10.00/mo | 1,000 credits/month | Curated models | ✅ | [Open](https://qoder.com/pricing) | [Official](https://docs.qoder.com/account/pricing) |
| **Qoder Pro** | Qoder | $20.00/mo | 2,000 credits/month; packs $20/1,500 | Full lineup | ✅ | [Open](https://qoder.com/pricing) | [Official](https://docs.qoder.com/account/pricing) |
| **Qoder Pro+** | Qoder | $60.00/mo | 6,000 credits/month | Full lineup | ✅ | [Open](https://qoder.com/pricing) | [Official](https://docs.qoder.com/account/pricing) |
| **Qoder Ultra** | Qoder | $200.00/mo | 20,000 credits/month | Full lineup | ✅ | [Open](https://qoder.com/pricing) | [Official](https://docs.qoder.com/account/pricing) |
| **Trae Free (intl)** | ByteDance | $0.00 | Limited usage; 5,000 autocompletions/mo; 2 cloud tasks | Auto mode | ✅ | [Open](https://www.trae.ai/pricing) | [Official](https://www.trae.ai/pricing) |
| **Trae Pro (intl)** | ByteDance | $20.00/mo | $20 usage/mo; unlimited autocomplete; 10 concurrent cloud tasks | Auto + all models | ✅ | [Open](https://www.trae.ai/pricing) | [Official](https://www.trae.ai/pricing) |
| **Trae Pro+ (intl)** | ByteDance | $60.00/mo | $60 usage/mo (3x Pro); 15 cloud tasks | Auto + all models | ✅ | [Open](https://www.trae.ai/pricing) | [Official](https://www.trae.ai/pricing) |
| **Trae Ultra (intl)** | ByteDance | $200.00/mo | $200 usage/mo (10x Pro); 20 cloud tasks; model early access | Auto + all models | ✅ | [Open](https://www.trae.ai/pricing) | [Official](https://www.trae.ai/pricing) |
| **Ollama Pro** | Ollama | $20.00/mo | $60 cloud usage credits/month, resets monthly, no rollover; 3 concurrent requests | kimi-k3.1-pro, glm-5.4, deepseek-v4-pro, minimax-m3 | ✅ | [Open](https://ollama.com/pricing) | [Official](https://ollama.com/pricing) |
| **Ollama Max** | Ollama | $100.00/mo | $300 usage credits/month; 10 concurrent requests | kimi-k3.1-pro, glm-5.4, deepseek-v4-pro, minimax-m3 | ✅ | [Open](https://ollama.com/pricing) | [Official](https://ollama.com/pricing) |
| **OpenCode Go** | OpenCode | $10.00/mo | Per-model monthly limits, e.g. GLM-5.3 $200, DeepSeek V4.1 Flash $100, Kimi K3.1 Pro $60, GLM-5.4 $15; 5-hour limit is 20% and weekly 50% of the month | GLM-5.4, GLM-5.3, Kimi K3.1 Pro, DeepSeek V4.1 Flash, MiniMax M4, Qwen4 Max | ✅ | [Open](https://opencode.ai/go) | [Official](https://opencode.ai/docs/go/) |
| **OpenCode Go Plus** | OpenCode | $40.00/mo | Per-model monthly limits, e.g. GLM-5.3 $400, DeepSeek V4.1 Flash $200, Kimi K3.1 Pro $120, GLM-5.4 $60; 5-hour limit is 20% and weekly 50% of the month | GLM-5.4, GLM-5.3, Kimi K3.1 Pro, DeepSeek V4.1 Flash, MiniMax M4, Qwen4 Max | ✅ | [Open](https://opencode.ai/go) | [Official](https://opencode.ai/docs/go/) |
| **OpenCode Zen free models** | OpenCode | $0.00 | Limited-time free models; otherwise PAYG +4.6%+$0.31 per credit purchase | DeepSeek V4.1 Flash Free, MiMo-V2.6-Flash Free, Muse Ember 1.1 Free, Big Pickle | ✅ | [Open](https://opencode.ai/zen) | [Official](https://opencode.ai/docs/zen/) |
| **Fire Pass** | Fireworks AI | —/mo | Closed to new subscriptions; existing passes still work | — | ✅ | [Open](https://docs.fireworks.ai/firepass) | [Official](https://docs.fireworks.ai/firepass) |
| **SuperGrok** | xAI | —/mo | Not on Grok's web pricing page, which now lists Plus, Premium, Super and Ultra | Grok | ✅ | [Open](https://grok.com/pricing) | [Official](https://grok.com/pricing) |
| **Grok Build** | xAI | —/mo | Included in Grok plans from Plus ($8/month); no separate price | Grok | ✅ | [Open](https://grok.com/pricing) | [Official](https://grok.com/pricing) |
| **Amp Hobby** | Amp | $0.00 | Pay-as-you-go hosted orbs; unlimited self-hosted; no Amp token fees | BYOK / subscriptions | ✅ | [Open](https://ampcode.com/pricing) | [Official](https://ampcode.com/pricing) |
| **Amp Individual (Megawatt)** | Amp | $20.00/mo | $20 Amp credits and 45,000 orb minutes per month; or use your own ChatGPT/Claude subs and keys | BYOK / subscriptions | ✅ | [Open](https://ampcode.com/pricing) | [Official](https://ampcode.com/pricing) |
| **OpenRouter free models** | OpenRouter | $0.00 | 20 req/min, 50 req/day; 1,000/day after buying ≥$10 credits | :free models | ✅ | [Open](https://openrouter.ai) | [Official](https://openrouter.ai/pricing) |
| **GLM Coding Plan Lite** | Z.ai | $18.00/mo | 2,000 credits per rolling 5-hour window and 10,000 credits per week. | GLM-5.4, GLM-5.3, GLM-5.3-Flash | — | [Open](https://z.ai/subscribe) | [Official](https://zcode.z.ai/pricing.html) |
| **GLM Coding Plan Pro** | Z.ai | $80.00/mo | 12,000 credits per rolling 5-hour window and 60,000 credits per week. | GLM-5.4, GLM-5.3, GLM-5.3-Flash | — | [Open](https://z.ai/subscribe) | [Official](https://zcode.z.ai/pricing.html) |
| **GLM Coding Plan Max** | Z.ai | $168.00/mo | 28,000 credits per rolling 5-hour window and 140,000 credits per week. | GLM-5.4, GLM-5.3, GLM-5.3-Flash | — | [Open](https://z.ai/subscribe) | [Official](https://zcode.z.ai/pricing.html) |
| **MiniMax M Plan Go** | MiniMax | $22.00/mo | Base usage; image and speech included, no video. Only a weekly limit applies to M4 and DeepSeek V4.1 Flash; M3.1 Flash also has a 5-hour limit. | MiniMax-M4, MiniMax-M3.1-Flash, DeepSeek V4.1 Flash | — | [Open](https://www.minimax.io/m-plan) | [Official](https://platform.minimax.io/docs/m-plan/monthly-offer) |
| **MiniMax M Plan Explore** | MiniMax | $55.00/mo | 3x Go usage; adds video generation. Only a weekly limit applies to M4 and DeepSeek V4.1 Flash; M3.1 Flash also has a 5-hour limit. | MiniMax-M4, MiniMax-M3.1-Flash, DeepSeek V4.1 Flash | — | [Open](https://www.minimax.io/m-plan) | [Official](https://platform.minimax.io/docs/m-plan/monthly-offer) |
| **MiniMax M Plan Build** | MiniMax | $132.00/mo | 7.5x Go usage. Only a weekly limit applies to M4 and DeepSeek V4.1 Flash; M3.1 Flash also has a 5-hour limit. | MiniMax-M4, MiniMax-M3.1-Flash, DeepSeek V4.1 Flash | — | [Open](https://www.minimax.io/m-plan) | [Official](https://platform.minimax.io/docs/m-plan/monthly-offer) |
| **MiMo Token Plan Lite** | Xiaomi MiMo | $6.00/mo | 4.1 billion credits per month. Usage stops when the plan quota is exhausted. | mimo-v2.6-pro, mimo-v2.6-flash | — | [Open](https://platform.xiaomimimo.com/#/console/plan-manage) | [Official](https://mimo.mi.com/static/docs/price/token-plan.md) |
| **MiMo Token Plan Standard** | Xiaomi MiMo | $16.00/mo | 11 billion credits per month. Usage stops when the plan quota is exhausted. | mimo-v2.6-pro, mimo-v2.6-flash | — | [Open](https://platform.xiaomimimo.com/#/console/plan-manage) | [Official](https://mimo.mi.com/static/docs/price/token-plan.md) |
| **MiMo Token Plan Pro** | Xiaomi MiMo | $50.00/mo | 38 billion credits per month. Usage stops when the plan quota is exhausted. | mimo-v2.6-pro, mimo-v2.6-flash | — | [Open](https://platform.xiaomimimo.com/#/console/plan-manage) | [Official](https://mimo.mi.com/static/docs/price/token-plan.md) |
| **MiMo Token Plan Max** | Xiaomi MiMo | $100.00/mo | 82 billion credits per month. Usage stops when the plan quota is exhausted. | mimo-v2.6-pro, mimo-v2.6-flash | — | [Open](https://platform.xiaomimimo.com/#/console/plan-manage) | [Official](https://mimo.mi.com/static/docs/price/token-plan.md) |
| **Kimi Plus** | Moonshot AI (Kimi) | $19.00/mo | Shared membership credit pool. Current Plus-and-higher plans include Kimi Code; exact usage limits depend on plan generation. | Kimi K3 | — | [Open](https://www.kimi.com/membership/pricing) | [Official](https://apps.apple.com/us/app/kimi-your-personal-ai-agent/id6474233312) |
| **Kimi Pro** | Moonshot AI (Kimi) | $39.00/mo | Shared membership credit pool. Current Plus-and-higher plans include Kimi Code; exact usage limits depend on plan generation. | Kimi K3 | — | [Open](https://www.kimi.com/membership/pricing) | [Official](https://apps.apple.com/us/app/kimi-your-personal-ai-agent/id6474233312) |
| **Kimi Max** | Moonshot AI (Kimi) | $99.00/mo | Shared membership credit pool. Current Plus-and-higher plans include Kimi Code; exact usage limits depend on plan generation. | Kimi K3 | — | [Open](https://www.kimi.com/membership/pricing) | [Official](https://apps.apple.com/us/app/kimi-your-personal-ai-agent/id6474233312) |
| **Kimi Ultra** | Moonshot AI (Kimi) | $199.00/mo | Shared membership credit pool. Current Plus-and-higher plans include Kimi Code; exact usage limits depend on plan generation. | Kimi K3 | — | [Open](https://www.kimi.com/membership/pricing) | [Official](https://apps.apple.com/us/app/kimi-your-personal-ai-agent/id6474233312) |
| **Command Code Go** | Command Code | $1.00/mo | Up to $10 of model credits per month, with per-model limits; $3 per 5 hours and $6 per week. | — | — | [Open](https://commandcode.ai/pricing) | [Official](https://commandcode.ai/pricing) |
| **Command Code GOAT** | Command Code | $10.00/mo | Up to $100 of model credits per month, with per-model limits; $20 per 5 hours and $50 per week. | — | — | [Open](https://commandcode.ai/pricing) | [Official](https://commandcode.ai/pricing) |
| **Command Code Pro** | Command Code | $20.00/mo | Up to $110 of model credits per month, with per-model limits; $22 per 5 hours and $55 per week. | — | — | [Open](https://commandcode.ai/pricing) | [Official](https://commandcode.ai/pricing) |
| **Command Code Max 10×** | Command Code | $100.00/mo | $150 of model credits per month, with per-model limits; $45 per 5 hours and $90 per week. | — | — | [Open](https://commandcode.ai/pricing) | [Official](https://commandcode.ai/pricing) |
| **Command Code Max 20×** | Command Code | $200.00/mo | $300 of model credits per month, with per-model limits; $90 per 5 hours and $180 per week. | — | — | [Open](https://commandcode.ai/pricing) | [Official](https://commandcode.ai/pricing) |
| **Command Code MOAT** | Command Code | $10.00/mo | Discounts of up to 70% on model usage paid with credits; no usage included | — | — | [Open](https://commandcode.ai/pricing) | [Official](https://commandcode.ai/pricing) |
| **Command Code Provider** | Command Code | $15.00/mo | Provider API access subscription; model usage charged separately at pay-as-you-go rates. | — | — | [Open](https://commandcode.ai/pricing) | [Official](https://commandcode.ai/pricing) |
| **DeepSeek API (pay as you go)** | DeepSeek | — | Prepay an Open Platform account and pay for actual API usage. No first-party monthly subscription verified. | — | — | [Open](https://platform.deepseek.com) | [Official](https://www.deepseek.com/harness/data-processing/) |
| **Mistral Vibe Pro** | Mistral | $14.99/mo | All-day coding in the CLI, IDE or web, subject to fair usage limits; up to 6x free messages | Devstral | — | [Open](https://mistral.ai/pricing) | [Official](https://mistral.ai/pricing) |
| **Muse Code** | Meta | —/mo | Four tiers: Everyday (10-50 prompts per 5 hours), High (5x), Power (20x) and Maximum (80x); weekly limits also apply | Muse Wonder, Muse Spark, Muse Ember | — | [Open](https://dev.meta.ai/docs/muse-code/subscriptions) | [Official](https://dev.meta.ai/docs/muse-code/subscriptions) |

## Pay-as-you-go API prices

### Global

| Model | Provider | Input / 1M | Output / 1M | Cache hit | Context | Access | Source |
|---|---|---:|---:|---:|---|---|---|
| **deepseek-flash** | DeepSeek | $0.30 | $1.20 | $0.006 | 1M | [Open](https://platform.deepseek.com) | [Official](https://api-docs.deepseek.com/quick_start/pricing) |
| **deepseek-v4-pro** | DeepSeek | $1.32 | $3.96 | $0.044 | 1M | [Open](https://platform.deepseek.com) | [Official](https://api-docs.deepseek.com/quick_start/pricing) |
| **GLM-5.4** | Z.ai | $1.40 | $4.40 | $0.26 | — | [Open](https://z.ai/manage-apikey/apikey-list) | [Official](https://docs.z.ai/guides/overview/pricing) |
| **GLM-5.3** | Z.ai | $1.40 | $4.40 | $0.26 | — | [Open](https://z.ai/manage-apikey/apikey-list) | [Official](https://docs.z.ai/guides/overview/pricing) |
| **GLM-5.3-FlashX** | Z.ai | $0.37 | $1.25 | $0.075 | — | [Open](https://z.ai/manage-apikey/apikey-list) | [Official](https://docs.z.ai/guides/overview/pricing) |
| **kimi-k3.1-pro** | Kimi/Moonshot | $2.00 | $10.00 | $0.20 | 1,048,576 | [Open](https://platform.kimi.ai/console) | [Official](https://platform.kimi.ai/docs/pricing/chat) |
| **kimi-k2.7-code** | Kimi/Moonshot | $0.95 | $4.00 | $0.19 | 262,144 | [Open](https://platform.kimi.ai/console) | [Official](https://platform.kimi.ai/docs/pricing/chat) |
| **MiniMax-M4** | MiniMax | $0.80 | $3.10 | $0.05 | — | [Open](https://platform.minimax.io/user-center/payment/balance) | [Official](https://platform.minimax.io/docs/pricing/overview) |
| **MiniMax-M3** | MiniMax | $0.30 | $1.20 | $0.06 | — | [Open](https://platform.minimax.io/user-center/payment/balance) | [Official](https://platform.minimax.io/docs/pricing/overview) |
| **MiniMax-M3.1-Flash** | MiniMax | $0.15 | $0.60 | $0.015 | — | [Open](https://platform.minimax.io/user-center/payment/balance) | [Official](https://platform.minimax.io/docs/pricing/overview) |
| **mimo-v2.6-pro** | Xiaomi MiMo | $0.435 | $0.87 | $0.0036 | — | [Open](https://mimo.mi.com) | [Official](https://mimo.mi.com/docs/en-US/price/pay-as-you-go) |
| **mimo-v2.6-flash** | Xiaomi MiMo | $0.14 | $0.28 | $0.0028 | — | [Open](https://mimo.mi.com) | [Official](https://mimo.mi.com/docs/en-US/price/pay-as-you-go) |
| **claude-fable-5-2** | Anthropic | $8.00 | $40.00 | $0.20 | — | [Open](https://platform.claude.com/settings/billing) | [Official](https://platform.claude.com/docs/en/about-claude/pricing) |
| **claude-opus-5-6** | Anthropic | $4.00 | $20.00 | $0.20 | 1M | [Open](https://platform.claude.com/settings/billing) | [Official](https://platform.claude.com/docs/en/about-claude/pricing) |
| **claude-sonnet-5-6** | Anthropic | $2.00 | $10.00 | $0.10 | 1M | [Open](https://platform.claude.com/settings/billing) | [Official](https://platform.claude.com/docs/en/about-claude/pricing) |
| **claude-opus-5-5** | Anthropic | $4.00 | $20.00 | $0.20 | 1M | [Open](https://platform.claude.com/settings/billing) | [Official](https://platform.claude.com/docs/en/about-claude/pricing) |
| **claude-sonnet-5-5** | Anthropic | $2.00 | $10.00 | $0.10 | 1M | [Open](https://platform.claude.com/settings/billing) | [Official](https://platform.claude.com/docs/en/about-claude/pricing) |
| **claude-haiku-5-5** | Anthropic | $0.10 | $0.50 | $0.01 | — | [Open](https://platform.claude.com/settings/billing) | [Official](https://platform.claude.com/docs/en/about-claude/pricing) |
| **gpt-6.3-astra** | OpenAI | $8.00 | $40.00 | $0.40 | — | [Open](https://platform.openai.com/settings/organization/billing) | [Official](https://developers.openai.com/api/docs/pricing) |
| **gpt-6.2-sol** | OpenAI | $2.00 | $10.00 | $0.10 | — | [Open](https://platform.openai.com/settings/organization/billing) | [Official](https://developers.openai.com/api/docs/pricing) |
| **gpt-6.1-sol** | OpenAI | $2.00 | $10.00 | $0.10 | — | [Open](https://platform.openai.com/settings/organization/billing) | [Official](https://developers.openai.com/api/docs/models/gpt-6.1-sol) |
| **gpt-6.1-terra** | OpenAI | $1.00 | $5.00 | $0.05 | — | [Open](https://platform.openai.com/settings/organization/billing) | [Official](https://developers.openai.com/api/docs/pricing) |
| **gpt-6-luna** | OpenAI | $0.10 | $0.50 | $0.01 | — | [Open](https://platform.openai.com/settings/organization/billing) | [Official](https://developers.openai.com/api/docs/pricing) |
| **gpt-5.3-codex** | OpenAI | $1.75 | $14.00 | $0.175 | — | [Open](https://platform.openai.com/settings/organization/billing) | [Official](https://developers.openai.com/api/docs/models/gpt-5.3-codex) |
| **gemini-4-carbon** | Google | $4.00 | $20.00 | $0.20 | 1M | [Open](https://aistudio.google.com/apikey) | [Official](https://ai.google.dev/gemini-api/docs/pricing) |
| **gemini-4-neon** | Google | $3.00 | $15.00 | $0.15 | 1M | [Open](https://aistudio.google.com/apikey) | [Official](https://ai.google.dev/gemini-api/docs/pricing) |
| **gemini-helium** | Google | $1.50 | $7.50 | $0.075 | 1M | [Open](https://aistudio.google.com/apikey) | [Official](https://ai.google.dev/gemini-api/docs/pricing) |
| **gemini-4-hydrogen** | Google | $1.50 | $7.50 | $0.075 | 1M | [Open](https://aistudio.google.com/apikey) | [Official](https://ai.google.dev/gemini-api/docs/pricing) |
| **gemini-4-argon** | Google | $4.00 | $20.00 | $0.20 | 1M | [Open](https://aistudio.google.com/apikey) | [Official](https://ai.google.dev/gemini-api/docs/deprecations) |
| **gemini-3.8-flash** | Google | $0.75 | $3.75 | $0.075 | — | [Open](https://aistudio.google.com/apikey) | [Official](https://ai.google.dev/gemini-api/docs/pricing) |
| **gemini-3.5-flash-lite** | Google | $0.30 | $2.50 | $0.03 | — | [Open](https://aistudio.google.com/apikey) | [Official](https://ai.google.dev/gemini-api/docs/pricing) |
| **grok-4.7** | xAI | $2.00 | $6.00 | $0.50 | 500K | [Open](https://console.x.ai) | [Official](https://docs.x.ai/developers/pricing) |
| **grok-build-0.1** | xAI | $1.00 | $2.00 | $0.20 | 256K | [Open](https://console.x.ai) | [Official](https://docs.x.ai/developers/pricing) |
| **grok-4.3** | xAI | $1.25 | $2.50 | $0.20 | 1M | [Open](https://console.x.ai) | [Official](https://docs.x.ai/developers/pricing) |
| **mistral-large-4** | Mistral | $0.70 | $2.10 | $0.07 | 1M | [Open](https://console.mistral.ai/) | [Official](https://docs.mistral.ai/inference/pricing) |
| **Mistral 5 Flash** | Mistral | $0.21 | $0.60 | $0.025 | — | [Open](https://console.mistral.ai/) | [Official](https://docs.mistral.ai/inference/pricing) |
| **Mistral 5 Nano** | Mistral | $0.105 | $0.30 | $0.0125 | — | [Open](https://console.mistral.ai/) | [Official](https://docs.mistral.ai/inference/pricing) |
| **mistral-small-2603** | Mistral | $0.15 | $0.60 | — | 256K | [Open](https://console.mistral.ai/) | [Official](https://docs.mistral.ai/inference/pricing) |
| **muse-wonder-1.0** | Meta | $4.00 | $20.00 | $0.20 | — | [Open](https://dev.meta.ai/) | [Official](https://dev.meta.ai/docs/pricing-rate-limits) |
| **muse-spark-1.3** | Meta | $1.25 | $4.25 | $0.15 | — | [Open](https://dev.meta.ai/) | [Official](https://dev.meta.ai/docs/pricing-rate-limits) |
| **muse-ember-1.1** | Meta | $0.07 | $0.35 | $0.002 | — | [Open](https://dev.meta.ai/) | [Official](https://dev.meta.ai/docs/pricing-rate-limits) |

## Model benchmarks

Snapshot date: 2026-12-22

| # | Model | Provider | Agentic Index | Cost per task | Output TPS | Weights | API rates (input/output, $/1M) |
|---:|---|---|---:|---:|---:|---|---|
| 1 | Claude Fable 5.1 (Max, Default Fallback) | Anthropic | 57.9 | $12.99 | 86 | Closed weights | $10.00 / $50.00 |
| 2 | Claude Fable 5.1 (Xhigh, Default Fallback) | Anthropic | 57.2 | $10.85 | 85 | Closed weights | $10.00 / $50.00 |
| 3 | Claude Opus 5 (Max) | Anthropic | 56.5 | $11.82 | 81 | Closed weights | $5.00 / $25.00 |
| 4 | Qwen3.8 Max (0902) | Alibaba | 56 | $10.03 | 64 | Closed weights | $2.00 / $6.00 |
| 5 | Claude Opus 5 (Xhigh) | Anthropic | 55.6 | — | 80 | Closed weights | $5.00 / $25.00 |
| 6 | Muse Spark 1.3 (Max) | Meta | 55.5 | $2.39 | 118 | Closed weights | $1.25 / $4.25 |
| 7 | Qwen3.8-Flash-Next | Alibaba | 53.6 | $0.57 | 92 | Open weights | $0.15 / $0.47 |
| 8 | Claude Fable 5.1 (High, Default Fallback) | Anthropic | 53.1 | $7.54 | 83 | Closed weights | $10.00 / $50.00 |
| 9 | GLM-5.3 (Max) | Z.ai | 53.1 | $5.01 | 94 | Open weights | $1.40 / $4.40 |
| 10 | Grok 4.6 (High) | SpaceXAI | 53 | — | 86 | Closed weights | $2.00 / $6.00 |

### Open-weight models

| # | Model | Provider | Agentic Index | Cost per task | Output TPS | Weights | API rates (input/output, $/1M) |
|---:|---|---|---:|---:|---:|---|---|
| 1 | Qwen3.8-Flash-Next | Alibaba | 53.6 | $0.57 | 92 | Open weights | $0.15 / $0.47 |
| 2 | GLM-5.3 (Max) | Z.ai | 53.1 | $5.01 | 94 | Open weights | $1.40 / $4.40 |
| 3 | GLM-5.3-Flash (Max) | Z.ai | 50.9 | $0.58 | 64 | Open weights | $0.15 / $0.50 |
| 4 | Qwen3.8 2.4T A95B | Alibaba | 50.1 | — | 41 | Open weights | $2.00 / $6.00 |
| 5 | Kimi K3 (Max) | Kimi | 50 | — | 56 | Open weights | $3.00 / $15.00 |
| 6 | Qwen3.8 27B (Xhigh) | Alibaba | 45.8 | $3.53 | 72 | Open weights | $0.50 / $3.00 |
| 7 | Qwen3.8 27B (Medium) | Alibaba | 44.4 | $2.51 | 68 | Open weights | $0.50 / $3.00 |
| 8 | DeepSeek V4 Pro 0813 (Max) | DeepSeek | 41.3 | $1.77 | 97 | Open weights | $1.32 / $3.96 |
| 9 | DeepSeek V4 Flash 0731 (Max) | DeepSeek | 41 | — | 149 | Open weights | $0.14 / $0.28 |
| 10 | Qwen3.8 27B (Low) | Alibaba | 38.9 | $1.91 | 74 | Open weights | $0.50 / $3.00 |

### Model value (Agentic Index ≥ 40)

| # | Model | Provider | Agentic Index | Cost per task | Output TPS | Weights | API rates (input/output, $/1M) |
|---:|---|---|---:|---:|---:|---|---|

## Update the data

Update prices and verification dates in the source JSON after checking the linked provider pages. Run `pnpm sync` to refresh the ranking snapshot and regenerate the USD view. After editing source data locally, run the following commands.

```bash
node scripts/derive-usd.mjs
node scripts/render-readme.mjs
pnpm check
pnpm test
```

See [Contributing](CONTRIBUTING.md) for source and verification requirements.

## Support and links

Built by [Yousuf Khan](https://yousufkhan.uk). You can [support the project on Patreon](https://www.patreon.com/c/youxufkhan) or [star this repository](https://github.com/youxufkhan/tokenplan). More projects are on [GitHub](https://github.com/youxufkhan).
