# mdenh — AI Product Case Study

> **The private memory your AI plugs into via MCP — memory you can read and edit, not memory that reads you.**

**Live product:** [mdenh.dev](https://mdenh.dev) · **Role:** Solo founder / Product (strategy, specs, evals, GTM) · **Status:** Private beta, June 2026

This is a **portfolio case study** for an AI Product Manager audience. The product is live and source is private (IP); this repo curates the **product artifacts** — strategy, decisions, evaluation rigor, and go-to-market — that show how I take an AI product from insight to a measurable, defensible outcome.

---

## TL;DR — what this case study demonstrates

| PM competency | Evidence in this repo |
|---|---|
| **Sharp positioning under competitive pressure** | Pivoted from a commoditized "markdown reader" to **memory-first** after first-hand competitive research (Supermemory, Notion MCP, Save). [→ positioning](artifacts/positioning.md) |
| **Quantified product outcome** | **~80% fewer tokens (~5.3×)** to answer from your library vs. pasting it in — measured with OpenAI's tiktoken at production retrieval depth, reproducible. |
| **Evaluation rigor (not vibes)** | A 7-suite eval program (ingestion fidelity → cross-tenant isolation → answer quality) with **LLM-as-judge** scoring and an explicit honesty section. [→ scorecard](artifacts/eval-scorecard.md) · [→ answer quality](artifacts/answer-quality-report.md) |
| **Decisions documented as ADRs** | Architecture Decision Records turn each non-trivial bet into a reviewable artifact with context, options, and consequences. [→ ADR-0026](artifacts/ADR-0026-retrieval-architecture.md) |
| **GTM with the right metrics** | Beta program instrumented for **PMF (Sean-Ellis), NPS, willingness-to-pay**, and an **activation funnel** — not vanity metrics. |
| **Privacy as a product constraint** | Content-blind analytics, first-party-only processing, encrypted at rest — a hard invariant the whole architecture is built around. |

---

## The problem & the insight

People increasingly want their AI assistant to answer from *their own* notes, docs, and chat history. The naive way — paste the whole library into the prompt — is expensive, hits context limits, and degrades answer quality with irrelevant text.

**The insight:** the assistant shouldn't *receive your library*; it should *query it*. The [Model Context Protocol (MCP)](https://modelcontextprotocol.io) makes that possible — Claude (web, desktop) connects directly to a hosted memory and retrieves only the relevant spans. The product's job is to make that memory **good** (semantic retrieval, OCR, compression) and **trustworthy** (you can read, edit, and delete every item).

---

## Strategic pivot: from "reader" to memory-first

Early framing was an *enhanced markdown reader*. Competitive research changed the thesis:

- **"Connect your notes to your AI via MCP" is becoming table stakes**, not an empty gap — a near-identical competitor (savemarkdown.co), Supermemory on memory quality, Notion's official MCP connector, and free OSS vault servers all occupy the mechanic.
- So the mechanic is **not a moat**. The defensible axis is the **bundle + a philosophy**: hosted zero-setup OAuth, semantic + OCR ingestion, measured token economy, and — the differentiator — **inspectable, curated memory you own**, vs. Supermemory's invisible black-box auto-extraction.

> **The strategic call:** don't try to out-benchmark Supermemory on LongMemEval. Match precision and token economy with first-party components, and win on **auditability, privacy, and curation ownership.**

Full analysis, competitor teardown, and the differentiation matrix: **[artifacts/positioning.md](artifacts/positioning.md)**.

---

## The wedge: a measured token outcome

The headline product claim is quantified and reproducible, not asserted:

> **~80% fewer tokens (~5.3×)** to answer a question from your library via retrieval vs. pasting the library into the prompt — measured with **OpenAI's tiktoken** (`cl100k_base`) at the **production retrieval depth (k=5)**.

How the number is earned rather than gamed:
- Token savings only count if **answer quality holds** — measured separately (below), so we're not "saving tokens" by returning worse answers.
- An earlier, more conservative **~69% (~3.2×)** figure (equal-Recall@5 from the retrieval eval) is kept on the record as historical context rather than quietly dropped. [→ ADR-0026](artifacts/ADR-0026-retrieval-architecture.md)

The retrieval stack behind the number — **hybrid search (pgvector + full-text via Reciprocal Rank Fusion) → extractive compression → cross-encoder reranker** — is documented as a decision record: **[artifacts/ADR-0026-retrieval-architecture.md](artifacts/ADR-0026-retrieval-architecture.md)**.

---

## Evaluation rigor

AI products fail quietly. I built an eval program so regressions surface before users feel them — and so claims are defensible.

**Deterministic gates** (`eval:all`, runs in CI) — [full scorecard](artifacts/eval-scorecard.md):

| Suite | What it guards | Result |
|---|---|---|
| Ingestion fidelity | Turn count, role attribution, chronological order, code-block preservation | ✅ 1.0 across the board |
| Cross-tenant isolation | No query ever carries another owner's ID (5 reader fns, 16 queries) | ✅ 0 leaks |
| Write-scope gating | Read-only / OAuth callers can't reach the write tool | ✅ 100% refused |
| Retrieval | Recall@5 0.974 · MRR 0.930 · nDCG@10 0.927 · 68.9% token reduction | ✅ |

**Answer quality** — separate, non-gating, **LLM-as-judge** (answer model and judge model deliberately *distinct* to avoid self-grading) over a 17-item QA set including 4 deliberate "not in corpus" abstention probes — [full report](artifacts/answer-quality-report.md):

| Metric | Score |
|---|---|
| Faithfulness | 0.965 |
| Citation correctness | 0.988 |
| Abstention accuracy | 0.941 |
| Completeness | 0.838 |

Every eval ships with an **Honesty section** stating what the numbers *don't* prove (synthetic proxy corpus, judge-model dependence, non-gating). The full taxonomy — promise → metric → bar → gate — is in **[artifacts/eval-taxonomy.md](artifacts/eval-taxonomy.md)**.

---

## Go-to-market: a beta instrumented for the right questions

The beta isn't "ship it and watch signups." It's designed to answer *is this valuable and will people pay* before scaling:

- **Primary metric: value / willingness** — Sean-Ellis PMF (≥40% "very disappointed"), NPS (≥+30), and explicit **willingness-to-pay**.
- **Activation funnel** — signup → first MCP search (≥45%), and connect → search (≥60%) — because the "aha" is the assistant answering from *your* library, and activation is where it lives or dies.
- **First-run designed for the aha** — a `/welcome` flow, activation checklist, one-click Claude connection (OAuth, zero-setup), and D1/D7 lifecycle emails.

---

## Screenshots

**Landing — the memory-first pitch & the token wedge**
![mdenh landing hero — "Stop re-posting. Give your AI a memory." with the ~80% fewer tokens panel](assets/landing-hero.png)

The full landing page (positioning, the three pillars, how it works):
![mdenh full landing page](assets/landing-full.png)

**Beta access — qualifying testers by the AI they use and what they'd use memory for**
![mdenh request-beta-access page](assets/beta.png)

**Privacy, in plain language — the "what happens to your content" contract**
![mdenh privacy page](assets/privacy.png)

---

## Demo

A 2–3 minute walkthrough of the core loop: save a doc → connect Claude via OAuth → ask Claude a question → watch it retrieve from your library instead of being pasted the whole thing.

> 🎬 **Walkthrough video:** _coming soon_ — link will be added here.

<details>
<summary><strong>Demo script / storyboard</strong> (what the video covers)</summary>

1. **The problem (15s)** — "Your AI is smart but it doesn't know *your* stuff. The usual fix is pasting everything in — slow, expensive, and it hits limits."
2. **Connect (30s)** — On mdenh, click *Connect Claude* → OAuth consent → done. No config files, no tokens to copy.
3. **The library (30s)** — Show a few saved docs; open one in the reader; edit it. "This is memory you can actually read and change."
4. **The payoff (45s)** — In Claude, ask a question that needs the library. Claude calls the MCP search tool and answers with citations — retrieving only the relevant passages.
5. **The number (20s)** — "Same answer, ~80% fewer tokens than pasting the library — measured with tiktoken, not estimated."
6. **Close (15s)** — "Inspectable, curated, private memory your AI plugs into. mdenh.dev."

</details>

---

## What I'd do next

- **Close the activation gap first** — instrument the connect → first-search funnel in the beta cohort and remove whatever the biggest drop-off step is before any growth spend.
- **The flywheel** — chat-history import + a `save_to_library` write tool so the library grows as you work (shipped; measuring adoption next).
- **Tier-2 retrieval** — better embeddings (768-d) and optional atomic-fact distillation, gated on whether eval quality actually moves, not on novelty.

---

## Artifact index

| Artifact | What it is |
|---|---|
| [positioning.md](artifacts/positioning.md) | The memory-first positioning, competitive teardown, differentiation matrix |
| [ADR-0026-retrieval-architecture.md](artifacts/ADR-0026-retrieval-architecture.md) | Decision record for the hybrid-retrieval + compression + reranker stack |
| [eval-scorecard.md](artifacts/eval-scorecard.md) | Deterministic eval gates (ingestion, isolation, write-scope, retrieval) |
| [answer-quality-report.md](artifacts/answer-quality-report.md) | LLM-as-judge answer-quality report (faithfulness, citation, abstention) |
| [eval-taxonomy.md](artifacts/eval-taxonomy.md) | The full eval taxonomy: promise → metric → bar → gate |

---

## About

Built and shipped solo — product strategy, specs, evaluation, and go-to-market. The application source is private to protect the IP; this repository is a curated showcase of the product thinking behind it.

**Christin Thomas** · [chrispm.dev](https://www.chrispm.dev) · [github.com/christinthomasdev](https://github.com/christinthomasdev)

_The product is live at [mdenh.dev](https://mdenh.dev). Architecture decisions, evals, and positioning excerpts in this repo are real artifacts from the build, lightly curated for a public audience._
