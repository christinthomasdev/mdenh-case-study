# mdenh — one memory for every AI tool

> A private, inspectable library that Claude, ChatGPT, Cursor, and other MCP clients can search instead of asking the user to upload the same context again.

**[Try the live product](https://mdenh.dev)** · **Private beta** · **Product case study**

![mdenh landing page — Stop re-pasting. Give your AI a memory.](assets/product-hero.jpg)

## The short version

People use several AI tools, but their working context does not travel with them. Notes saved in one tool are unavailable in another, so users repeatedly paste documents, lose earlier decisions, or rely on opaque vendor memory they cannot properly inspect.

I built mdenh as a neutral memory layer. A user can import notes, files, URLs, and chat history into one readable library, then connect an AI tool through the Model Context Protocol (MCP). The AI retrieves only the passages relevant to the current question and returns them with sources.

| | |
|---|---|
| **Product** | Hosted cross-vendor memory over MCP |
| **Stage** | Live private beta, launched in June 2026 |
| **My role** | Sole human product owner: problem framing, product and system design, evaluation, testing, and release decisions |
| **Build approach** | AI-assisted implementation, directed and audited by me |
| **Current question** | Does a memory users can inspect and take across tools create enough repeat value to retain and pay? |

## The problem

AI memory is usually tied to one vendor or one conversation. That creates three practical problems:

1. **Context is fragmented.** A decision captured in Claude is not automatically available in Cursor or ChatGPT.
2. **Re-pasting is wasteful.** Sending an entire folder for every question consumes context and introduces unrelated material.
3. **Memory is hard to trust when it is invisible.** Users need to see what was saved, correct it, and delete it.

The product bet is that the library—not the assistant—should own the durable context. Assistants can change; the user's memory should remain portable.

## What the product does

The core loop is intentionally small:

1. **Build a library.** Import files, folders, URLs, or exported ChatGPT and Claude conversations. An AI client can also save a new note through a permissioned MCP tool.
2. **Keep it inspectable.** Saved material remains a document the user can read, edit, organise, and delete—not a hidden collection of extracted “facts.”
3. **Connect an AI.** Claude, ChatGPT, Cursor, VS Code, Windsurf, or another MCP client connects using OAuth or a revocable key.
4. **Retrieve with evidence.** Search combines semantic and keyword retrieval, returns a small set of relevant passages, and preserves source links.
5. **Learn from real use.** The beta tracks the path from saving context to the first successful MCP retrieval and later repeat use.

### Connect the library to an AI

The connection screen supports sign-in for compatible clients and scoped keys for other MCP clients. Keys are read-only by default; saving from an AI requires an explicit write permission.

![mdenh Connect your AI screen with OAuth and revocable-key setup](assets/product-connect.jpg)

### Ask the library directly

The product also provides a simple cited-answer surface. The copy tells users that answers can be wrong and explains when relevant passages are sent to the answer provider.

![mdenh Ask your library screen showing the cited-answer input](assets/product-ask.jpg)

## The important product decisions

### 1. Reframe the product from a reader to cross-vendor memory

The first version was an enhanced markdown reader. Competitive analysis showed that attractive rendering and a basic “connect your notes” feature were becoming commodities, including in free products.

I changed the thesis. The structural problem was not reading markdown; it was that every AI vendor builds memory inside its own boundary. mdenh would be a neutral layer shared by several tools. Token efficiency became supporting evidence, not the whole product story.

### 2. Make memory visible and user-controlled

Automatic fact extraction can feel magical, but it can also create uncertainty: What was remembered? Is it still correct? How do I remove it?

mdenh stores readable documents and keeps edit and delete controls with the user. The trade-off is less invisible automation in return for clearer ownership and auditability.

### 3. Retrieve context instead of sending the whole library

For each question, the system combines vector similarity and Postgres full-text search using Reciprocal Rank Fusion. It then compresses passages extractively, which preserves the original wording and citation path. A first-party cross-encoder reranker is implemented and configurable, but its production use is environment-gated.

This architecture was selected after comparing simpler semantic-only search, third-party reranking, and LLM-based compression. The decision and its consequences are recorded in [ADR-0026](artifacts/ADR-0026-retrieval-architecture.md).

### 4. Evaluate before scaling the beta

The beta is designed around an evidence chain:

`save or import → connect an AI → first successful retrieval → repeat use → willingness to keep or pay`

That keeps the team focused on whether the product is useful, not whether the launch produced an impressive signup count. Growth work is deliberately secondary until activation and repeat-use evidence are credible.

## What the evidence says—and does not say

The evaluation program covers ingestion, tenant isolation, permission boundaries, retrieval, and generated answers. Deterministic suites fail CI checks when they fall below their configured bars; answer quality is a separate, non-gating report.

| Evidence | Result | Honest interpretation |
|---|---:|---|
| Context-token benchmark | **81.1% median reduction; about 5.3× less context** | Reproduced over 12 questions against pasting a whole synthetic 8-document library. It measures context sent, not a production A/B or proof of equal answer quality. |
| Retrieval proxy | **Recall@5 0.974 · MRR 0.930 · nDCG@10 0.927** | A useful regression and configuration-comparison test. The corpus is synthetic, the offline semantic arm is a TF-IDF proxy, and the reranker is modelled as a favourable upper bound. |
| Answer quality | **Faithfulness 0.965 · citation correctness 0.988 · abstention accuracy 0.941 · completeness 0.838** | A 17-item synthetic QA run at retrieval depth 8, judged by a model different from the answer model. It is directional evidence, not proof of live-user quality. |
| Isolation and permission tests | **0 cross-owner leaks in the invariant guard; 3/3 unauthorised writes refused** | These exercise important boundaries, but they do not replace a production penetration test or a full live-database isolation harness. |

The most important weakness is visible in the table: completeness trails the other answer-quality measures. The system can be grounded and well-cited while still missing useful parts of an answer. That is a better next quality target than adding another headline feature.

Detailed evidence is available in the [evaluation scorecard](artifacts/eval-scorecard.md), [answer-quality report](artifacts/answer-quality-report.md), and [eval taxonomy](artifacts/eval-taxonomy.md).

## Privacy and trust boundaries

“Private” is not a claim that no service ever processes data. The actual boundary is:

- Documents are encrypted at rest and processed through the application's Vercel, Neon, and app-controlled Modal services.
- Embeddings and OCR do not use an external embedding or OCR API.
- When a user invokes **Ask**, the question and the retrieved passages are sent to OpenRouter to generate an answer. The interface states this before use.
- Resend processes sign-in and lifecycle email delivery.
- Upstash supports rate limiting; Sentry receives content-scrubbed error reports; Plausible provides cookieless traffic analytics.
- Browser analytics is consent-gated. Analytics events are designed to contain action types and counts, not document content, filenames, query text, or email addresses; session replay is disabled.
- Users can inspect, edit, and delete their stored documents. MCP write access is opt-in and revocable.

The live privacy page presents these boundaries in plain language:

![mdenh privacy page](assets/privacy.png)

## How I worked

I was the sole human product owner. I used AI coding agents extensively to implement the product, so I do not present this as hand-written engineering work.

My ownership was in the decisions that made the implementation useful and accountable:

- framing and reframing the problem;
- competitive research and positioning;
- product, interaction, data-flow, and system design;
- defining privacy and permission boundaries;
- designing evaluation contracts and failure cases;
- reviewing implementation behaviour and test evidence;
- sequencing the beta and making release calls.

Consequential choices were recorded as decision records. The private product repository contains 27 numbered ADR files; this public case study includes the retrieval ADR as a representative example. The records are contemporaneous design history, not a claim that every decision was completed before implementation began.

## Current status and limitations

mdenh is a functioning private beta, not a proven business or a production-scale knowledge system.

- The live product supports document, URL, folder, and chat-history import; cited Ask; MCP retrieval; optional save-from-chat; activity history; feedback; and lifecycle prompts.
- The public benchmark and QA results are synthetic proxies. Real cohort relevance, retention, and willingness-to-pay remain the decisive evidence.
- The optional reranker is implemented but configuration-dependent.
- The source repository is private. This repository publishes a curated set of product and evaluation artifacts; links inside those excerpts that point to the private documentation tree will not resolve here.

## Supporting artifacts

| Artifact | Why it is included |
|---|---|
| [Retrieval architecture decision](artifacts/ADR-0026-retrieval-architecture.md) | Options, trade-offs, architecture, rollout gates, and consequences |
| [Evaluation scorecard](artifacts/eval-scorecard.md) | Deterministic results for ingestion, isolation, permissions, and retrieval |
| [Answer-quality report](artifacts/answer-quality-report.md) | Non-gating LLM-as-judge results and known weaknesses |
| [Evaluation taxonomy](artifacts/eval-taxonomy.md) | How product promises map to metrics, bars, and gates |
| [Historical positioning memo](artifacts/positioning.md) | The June 10 memory-first pivot; the current product has since sharpened to cross-vendor memory |

## Technical footprint

`Next.js` · `MCP` · `PostgreSQL / Neon` · `Drizzle ORM` · `pgvector` · `Postgres full-text search` · `Reciprocal Rank Fusion` · `Modal` · `OAuth` · `OpenRouter` · `PostHog` · `Resend`

---

**Christin Thomas** · [chrispm.dev](https://www.chrispm.dev) · [GitHub](https://github.com/christinthomasdev)

_Live at [mdenh.dev](https://mdenh.dev). Product screenshots and claims were checked against the live product and private source repository on 30 July 2026._
