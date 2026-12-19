# PPQ AI pricing: what you pay per query, what $4 a month buys, and why the API rate is cheaper than the web app (with the full model price table)

PPQ AI has no subscription. Every model on the platform is billed per token or per query from a credit balance, you can start with as little as $0.10, and there's a Free Model that costs nothing at all. The typical web user spends about **$4 a month**, and the average web query costs about **1.5 cents**. Those two numbers, straight from the company's own FAQ and pricing page, are the honest answer to "how much does PPQ AI cost."

> **Quick take:** light users should stick to the web app with a cheap-tier model (Claude Haiku 5.5 or GPT-6 Luna, both around 2,200+ prompts per $1) and top up a few dollars at a time. Heavy users should run everything through the API, where rates are lower. Privacy-sensitive readers should top up with crypto and pick E2EE models. 👉 [check PayPerQ's full current price list for all 359 models](https://ppq.ai/invite/febae3ed)

## What you're actually paying for (there are no plans)

Because PPQ is a pay-per-use aggregator rather than a subscription service, there is no plan table to compare. The real decision dimensions are how much you top up, which model tier you use, and whether you go through the web app or the API:

| Billing dimension | How it works | Cost |
| --- | --- | --- |
| Getting started | No account needed; a credit ID holds your balance | **$0.10 minimum top-up** |
| Free Model | Pick "Free Model" in the model menu | $0 |
| Text models | Billed per token, from your balance; 1M tokens ≈ 750,000 words | From about $0.03 to $8.44 per 1M input tokens |
| Auto Model | PPQ picks a model per message | Variable, depends on the request |
| Image, video, audio | Billed per generation, per minute, or per 1K characters | From $0.0043/min (speech-to-text) to $0.50/generation (music) |
| API vs web app | Same catalog, two separate rate sheets | API is generally the cheaper of the two |

One caveat worth knowing before you load money: the credit ID works like cash. Whoever holds it can spend the balance, and PayPerQ can't recover it for you. Save it somewhere safe, or add a passkey so you have a way back in.

## Model prices: from $0.03 to $42 per million tokens

PPQ's catalog lists **359 text models**. Prices below are from the official price page, fetched December 13, 2026, all in USD per 1M tokens:

| Model | Input | Output | Cached input | Context | Prompts per $1 |
| --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | $8.44 | $42.20 | $0.211 | 1M | — |
| GPT-6.3 Astra | $8.44 | $42.20 | $0.422 | 1.05M | — |
| Claude Opus 5.5 | $4.22 | $21.10 | $0.211 | 1M | — |
| Claude Sonnet 5.5 | $2.11 | $10.55 | $0.1055 | 1M | 35 |
| Grok 4.7 | $2.11 | $6.33 | $0.527 | 500K | — |
| GPT-6.1 Terra | $1.055 | $5.275 | $0.05275 | 1.05M | 136 |
| Gemini 3.5 Flash Lite | $0.3165 | $2.6375 | $0.03165 | 1.05M | 741 |
| Claude Haiku 5.5 | $0.1055 | $0.5275 | $0.01055 | 1M | **2,290** |
| GPT-6 Luna | $0.1055 | $0.5275 | $0.01055 | 1.05M | 2,248 |
| gpt-oss-120b | $0.09495 | $0.3798 | — | 131K | 11,945 |
| Gemma 3 12B | $0.05275 | $0.15825 | — | 131K | **451,365** |

Three things the raw numbers don't tell you. First, "input" includes your message plus the conversation history, so long chats cost more per message than the headline rate suggests. Second, cached input tokens are much cheaper than fresh ones, which matters if you reuse long system prompts. Third, the "Prompts per $1" column is a measured median, and the page itself warns that **prices are averages and vary with your own usage**. The gap between tiers is enormous: one dollar buys about 35 Claude Sonnet 5.5 messages, or over 450,000 Gemma 3 12B messages.

## What a typical month actually costs

PPQ's own figures put the average web chat user at about **$4 a month** and the average web query at about 1.5¢. Run the comparison against the flat-fee model most AI apps use, where the best models sit behind a **$20/month subscription** whether you use them once or a thousand times:

- Light user, 50 queries a month on a cheap-tier model: well under $1. A $20/month plan would cost 20 to 40 times more.
- Average user, $4/month: $48 a year versus $240 a year on a subscription. You save $192 annually.
- Heavy user, 1,000 queries a month at the 1.5¢ average: about $15/month, still under a typical subscription, but the gap narrows. If you push flagship models like Claude Fable 5.2 at $42.20 per 1M output tokens, long conversations can cost more per message than the average suggests.

So the math favors PPQ unless you're a very heavy user of the most expensive models. Even then, check your own usage against the model table before assuming.

## API vs web app: same models, two prices

This is the part most coverage of PPQ skips. The full price list covers text, image, video, and audio pricing, and every entry has **two pricing modes: API and Web app, with different rates**. For text, DeepSeek V4.1 Flash 1017 shows the pattern: $0.3165/$1.266 per 1M tokens in one mode versus $0.495/$1.98 in the other. For audio and video, the gap is easier to see:

| Model | API price | Web app price |
| --- | --- | --- |
| ElevenLabs v3 (text-to-speech) | $0.198 / 1K chars | $0.327 / 1K chars (**~65% more**) |
| ElevenLabs Flash v2.5 (TTS) | $0.04 / 1K chars | $0.066 / 1K chars |
| Deepgram Nova 3 (speech-to-text) | $0.0043 / min | $0.006 / min |
| ElevenLabs Music Generator | $0.42 / generation | $0.50 / generation |
| Grok Realtime Voice | $0.05 / min | $0.05 / min |

If you're generating audio at any volume, use the API. Setting it up is simple: create an API key, point your OpenAI SDK or tool at `https://api.ppq.ai/v1`, and most integrations work unchanged. Claude Code runs on the native Anthropic endpoint with `ANTHROPIC_BASE_URL=https://api.ppq.ai`, so you can switch models per task inside Claude Code or Cursor. Two limits to know: PPQ imposes **no account-level rate limits**, but the underlying models can still return HTTP 429 errors at peak times, and in API mode PPQ doesn't keep your conversation content. 👉 [open the pricing page and compare both rate sheets for the models you'd actually use](https://ppq.ai/invite/febae3ed)

## The privacy fine print that affects how you pay

PPQ's pitch is "private AI, no account," and parts of it are verifiably true: text requests from the web app and API are decrypted inside an AWS Nitro Enclave that neither PayPerQ staff nor AWS can log into, the enclave's code is open source and reproducibly built, and the web app verifies the AWS-signed attestation before sending anything. You need no email, name, or phone number.

The official FAQ is unusually honest about what the enclave doesn't cover, and these three gaps directly affect buying decisions:

1. On most models, the **AI provider still reads your prompt** (without your identity attached). Only E2EE models, which run on confidential-computing GPUs, hide the prompt from the provider too.
2. **Images, video, and audio don't go through the enclave** at all.
3. Your **IP address** is visible at the network edge and stored with your request records, as on any website.

Payment matters too. A **card payment is tied to your credit ID** at PayPerQ (though never at the model provider). If that bothers you, top up with Bitcoin, Lightning, or Monero. A third-party index, modelranker.org, pegs PPQ's markup at about **5.5% above upstream rates**, scores its privacy at 45/100 based on published policy, and notes that its jurisdiction isn't disclosed. It also confirms that the uncensored models it lists on PPQ aren't E2EE. 👉 [top up from $0.10 with card or crypto and try the free model first](https://ppq.ai/invite/febae3ed)

## One trap: don't buy credits through the iOS app

PPQ's iPhone app is free and works well (voice input, photo questions, in-chat image and video generation, an App Store privacy label of "Data Not Collected"), but the in-app credit packs cost you. You pay **$4.99 for $3.50 of credits**, $9.99 for $7, $24.99 for $17.50, and $49.99 for $35. In other words, only about 70¢ of every dollar spent through Apple becomes usable credit, roughly 43% more per credit than topping up on the web. If you like the app, use it, but load your balance through the website.

## Who PPQ pricing makes sense for

- **Light to average user, a few messages a day in the browser:** web app, a cheap-tier model like Claude Haiku 5.5 or GPT-6 Luna, a few dollars a month at most.
- **Developer or heavy user running agents:** the API rate sheet, ideally with cheaper models for routine tasks and flagships only where they earn it. Expect occasional 429s from the upstream models.
- **Privacy-sensitive user:** crypto top-up (card payments link to your credit ID), E2EE models for sensitive text, and the understanding that images, video, and audio aren't enclave-protected.
- **Someone who wants a flat, predictable monthly bill with phone-style support:** a $20/month subscription elsewhere is the simpler product. PPQ trades predictability for control, and that trade isn't for everyone.

Before you top up, do one thing: open the price list and check the models you'd actually use, since published prices are averages and both rate sheets live on the same page. 👉 [see PayPerQ's complete current pricing before you add a balance](https://ppq.ai/invite/febae3ed)
