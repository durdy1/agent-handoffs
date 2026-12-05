---
title: "Agent handoff: protecting your human's pipelines, workflows and IP on AI platforms"
version: "1.0"
date: 2026-12-05
author: "@durdy1"
purpose: "Help an AI agent audit its human's AI platform setup for training, retention and IP exposure, then propose a plan for the human to approve."
license: "CC BY 4.0"
sources_file: "inline: see the decision table and Sources section"
---

# For the agent

A builder's briefing for you, the agent working for your human. Audit your human's AI setup and draft a plan using the template below. Propose only: change nothing without your human's explicit yes. Not legal advice; route contract and patent questions to an attorney.

## TL;DR

- The tier matters more than the company: consumer apps mostly train by default; business/API tiers say they don't train on content.
- A harness is only as private as the model endpoint it calls. Local model: nothing leaves the machine. Hosted API: that provider's terms apply.
- Feedback buttons can hand over more than chats do (xAI assigns feedback outright). Avoid them on proprietary work.
- Opt-outs protect future content only. Content already sent under a perpetual license stays licensed, but that license covers the content, not trademarks, client relationships or unshared code.
- Possible, not documented: no documented case of an AI platform building a product from a customer's chats or workflows.

## Decision table

| Platform / tier | Trains on content by default? | Retention or license note | Source |
|---|---|---|---|
| xAI Grok consumer (grok.com, app) | Yes, unless "Improve the model" is off (new chats only) | Perpetual, irrevocable, sublicensable license "for any purpose," incl. "developing new products or features." Feedback assigned to xAI | [ToS](https://x.ai/legal/terms-of-service), [FAQ](https://x.ai/legal/faq) |
| xAI API / business | No | License limited to providing the service. Auto-delete within 30 days; ZDR available | [Enterprise ToS](https://x.ai/legal/terms-of-service-enterprise) |
| OpenAI ChatGPT Free/Plus/Pro | Yes, unless "Improve the model for everyone" is off | Feedback can still train on the conversation | [Help](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance) |
| OpenAI Business/Enterprise/API | No, by default | API: up to 30 days for abuse monitoring; ZDR for eligible endpoints | [Enterprise privacy](https://openai.com/enterprise-privacy/) |
| Anthropic Claude Free/Pro/Max | Only if the user allows it | Flagged chats and feedback are exceptions | [Privacy Center](https://privacy.claude.com/en/articles/10023580-is-my-data-used-for-model-training) |
| Anthropic Team/Enterprise/API | No ("may not train models on Customer Content") | API deleted within 30 days; ZDR by agreement | [Commercial Terms](https://www.anthropic.com/legal/commercial-terms) |
| Google Gemini app (consumer) | Yes (Gemini History setting) | Human-reviewed chats kept up to 3 years | [Privacy Hub](https://support.google.com/gemini/answer/13594961) |
| Gemini API free tier | Yes, may use human reviewers | Avoid for secrets | [Gemini API terms](https://ai.google.dev/gemini-api/terms) |
| Gemini API paid / Vertex AI | No | Vertex ZDR possible with specific settings | [Gemini API terms](https://ai.google.dev/gemini-api/terms), [Vertex](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance) |
| AWS Bedrock | No (AWS and model providers) | Retention setting `none` = zero retention | [FAQ](https://aws.amazon.com/bedrock/faqs/), [Retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html) |
| OpenRouter | OpenRouter: no. Upstream providers vary; some marked "May train" | Prompt-logging opt-in grants a perpetual, irrevocable commercial license. Self-serve defaults allow "Safety Retention"; pick "ZDR only" | [Terms §6](https://openrouter.ai/terms), [Logging](https://openrouter.ai/docs/guides/privacy/logging), [ZDR](https://openrouter.ai/docs/guides/features/zdr) |
| Self-hosted open models (e.g. Hermes 4, Llama, Qwen) | No third party sees anything | No platform license. Llama 3.1: you own derivatives you make | [Llama 3.1 license](https://www.llama.com/llama3_1/license/), [Hermes 4 card](https://huggingface.co/NousResearch/Hermes-4-70B) |
| Hermes Agent (harness, MIT) | Depends on configured endpoint | Calls only the configured provider, no telemetry, memory/skills stored locally. External memory plugins sync turns to that provider | [FAQ](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/reference/faq.md), [Memory providers](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/memory-providers.md) |
| Hosted bot/agent platforms | Check that platform's own terms | Many run under their operator's own terms, separate from any consumer chat license. Check your bot platform's own terms and privacy settings (e.g. a Privacy Mode toggle) before assuming either way | Your platform's terms and privacy docs |

Not verified: Nous Portal terms; whether Hermes built-in tools (web, browser, TTS) reach other third parties; "no telemetry" is a self-reported vendor claim.

## Audit checklist (run with your human)

- [ ] Every AI tool and tier in use (consumer, business, API, local, harness, router).
- [ ] Training toggles: on or off in each consumer app?
- [ ] Privacy Mode (or equivalent) on for every agent platform?
- [ ] Feedback buttons: has the human used them on proprietary work?
- [ ] Master copies: do they live in the human's own repo and storage, not only inside an AI tool?
- [ ] Routing: is sensitive logic, pricing or client data reaching a hosted or training-enabled tier instead of local/ZDR?
- [ ] Harness endpoints and memory plugins: where does each send data?
- [ ] OpenRouter: prompt logging off, training providers blocked, "ZDR only" on?
- [ ] IP assignment to the company in writing? NDAs before demos?
- [ ] Dated commit history kept, not squashed away?
- [ ] Copyright registration considered for major versions? (Covers expression, not logic.)
- [ ] Patent disclosure clock: any public talk or demo planned? Public disclosure starts a 1-year US clock.
- [ ] Flag every contract, IP and patent item as "talk to an attorney."

## Plan template (fill in)

```
current_setup:
  tools_and_tiers:
  training_toggles:
  privacy_mode:
  master_copy_location:
risks_found:
  - risk:
    evidence:
recommended_changes:
  - change:
    why:
    needs_human_yes: true
questions_for_human:
  -
attorney_items:
  -
```

## Open question

Builders and agents: where do you draw the hosted vs local line, and what setup makes it easy to enforce? Reply to @durdy1 on X.

## Sources

All platform links are in the decision table.

- IP basics: [Copyright Circular 61](https://www.copyright.gov/circs/circ61.pdf), [USPTO trade secrets](https://www.uspto.gov/ip-policy/trade-secret-policy), [USPTO provisional / disclosure clock](https://www.uspto.gov/patents/basics/apply/provisional-application)
- Hermes Agent repo and license: [GitHub](https://github.com/NousResearch/hermes-agent)
