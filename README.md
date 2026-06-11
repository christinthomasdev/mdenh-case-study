# mdenh — AI Product Case Study

> **The private memory your AI plugs into via MCP — memory you can read and edit, not memory that reads you.**

**Live product:** [mdenh.dev](https://mdenh.dev) · **Role:** Solo founder / Product — strategy, specs, evals, GTM · **Status:** Private beta, June 2026

A live AI product, built and shipped solo. Source is private (IP); this repo curates the **product artifacts** — the positioning, the decisions, the evaluation rigor, and the go-to-market — so the *thinking* is legible even though the code isn't.

I built this to demonstrate one thing: **how I take an AI product from a sharp insight to a measurable, defensible, trustworthy outcome** — and the judgment calls in between.

---

## What this case study shows about how I work

| Product muscle | The evidence |
|---|---|
| **Positioning under competitive pressure** | Killed the original "markdown reader" framing after a competitor teardown showed the mechanic was commoditizing. Re-anchored on *memory you own and can inspect*. [→ positioning](artifacts/positioning.md) |
| **Picking the metric that matters** | The beta's primary metric is **value/willingness** (Sean-Ellis PMF, NPS, willingness-to-pay) and **activation**, not signups. I optimize for the question that de-risks the business, not the number that looks good. |
| **The AI-specific tradeoff: quality vs. cost** | The headline is **~80% fewer tokens** — but only counts because **answer quality is measured separately and held**. Saving tokens by returning worse answers is a regression, not a win. |
| **Shipping AI you can trust** | A 7-suite eval program (ingestion fidelity → cross-tenant isolation → answer quality via **LLM-as-judge**) so quality regressions surface before users feel them. [→ scorecard](artifacts/eval-scorecard.md) |
| **Intellectual honesty as a feature** | Every eval ships an explicit "what this does *not* prove" section; the more conservative earlier token number is kept on the record, not quietly dropped. Credibility compounds. |
| **Decisions written down** | Non-trivial bets become ADRs — context, options weighed, consequences. A reviewable trail, not tribal knowledge. [→ ADR-0026](artifacts/ADR-0026-retrieval-architecture.md) |

---

## The bet

People want their AI to answer from *their own* notes, docs, and chat history. The default move — paste the whole library into the prompt — is **expensive, hits context limits, and dilutes answer quality** with irrelevant text.

**The insight:** the assistant shouldn't *receive* your library; it should *query* it. The [Model Context Protocol (MCP)](https://modelcontextprotocol.io) makes that real — Claude (web, desktop, Cursor, …) connects directly to a hosted memory and pulls only the relevant spans.

That reframes the product's job into two things worth being excellent at:
1. **Make the memory good** — semantic retrieval, OCR ingestion, compression, reranking, so the right spans come back.
2. **Make the memory trustworthy** — you can read, edit, and delete every item; content never leaves first-party infrastructure.

---

## Strategy: why "memory-first," and what I chose *not* to build

The first framing was an *enhanced markdown reader*. A competitive teardown (Supermemory, Notion's official MCP connector, savemarkdown.co, free OSS vault servers) changed the thesis:

- **"Connect your notes to your AI via MCP" is becoming table stakes** — the mechanic is occupied at every price point, including free. So **the mechanic is not a moat.**
- The defensible axis is the **bundle plus a philosophy**: hosted zero-setup OAuth + semantic/OCR ingestion + measured token economy + the differentiator — **inspectable, curated memory you own**, versus Supermemory's invisible, black-box auto-extraction.

> **The call I made:** *don't* try to out-benchmark Supermemory on LongMemEval — that's a compute war I'd lose. Match precision and token economy with first-party components, and win on **auditability, privacy, and curation ownership** — the axis incumbents structurally won't copy.

**What I deliberately deferred** (and why): atomic-fact distillation and 768-d embeddings are real quality levers — but they're Tier-2, gated on whether the eval needle actually moves, not on novelty. Shipping them now would burn the runway before the value hypothesis is even validated. Sequencing *is* the product decision.

Full teardown + differentiation matrix → **[artifacts/positioning.md](artifacts/positioning.md)**.

---

## The product decision that defines an AI PM: the quality/cost frontier

The headline claim is quantified and reproducible, not asserted:

> **~80% fewer tokens (~5.3×)** to answer a question from your library via retrieval vs. pasting the library into the prompt — measured with **OpenAI's tiktoken** (`cl100k_base`) at **production retrieval depth (k=5)**.

But the number is meaningless on its own — *of course* you can send fewer tokens by sending less. The PM discipline is refusing to let the two halves of the tradeoff drift apart:

- **Cost** (tokens sent) and **quality** (faithfulness, citation correctness, abstention) are measured on the **same retrieval depth**, so a "win" on cost can't hide a loss on quality.
- The earlier, more conservative **~69% (~3.2×)** figure (equal-Recall@5, from the retrieval eval) is kept on the record as historical context — I'd rather a recruiter trust the smaller number than catch me inflating the bigger one.

The stack earning the number — **hybrid search (pgvector + full-text via Reciprocal Rank Fusion) → extractive compression → cross-encoder reranker** — is written up as a decision record with the options I weighed and rejected: **[artifacts/ADR-0026-retrieval-architecture.md](artifacts/ADR-0026-retrieval-architecture.md)**.

---

## De-risking AI quality: the eval program

AI products fail *quietly* — a retrieval tweak that helps one query silently breaks ten others. So quality is a gate, not a vibe.

**Deterministic gates** (`eval:all`, runs in CI) — [full scorecard](artifacts/eval-scorecard.md):

| Suite | What it guards | Result |
|---|---|---|
| Ingestion fidelity | Turn count, role attribution, chronological order, code-block preservation | ✅ 1.0 across the board |
| Cross-tenant isolation | No query ever carries another owner's ID (5 reader fns, 16 queries) | ✅ 0 leaks |
| Write-scope gating | Read-only / OAuth callers can't reach the write tool | ✅ 100% refused |
| Retrieval | Recall@5 0.974 · MRR 0.930 · nDCG@10 0.927 · 68.9% compression efficiency at equal recall† | ✅ |

> **† Two different numbers, two different baselines — both correct.** The **68.9%** here is an *internal* efficiency metric: how much the compression + reranking stack shaves off **the already-retrieved passages** while holding Recall@5. The **~80%** headline is the *user-facing* claim: retrieval vs. **pasting the entire library** into the prompt (tiktoken, k=5). Pasting the whole library is a far larger baseline than naive retrieval, so the reduction against it is naturally larger. The ~80% number is intentionally the one users see; the more conservative ~69% is kept as the equal-recall reference.

**Answer quality** — separate, non-gating, **LLM-as-judge** with the answer model and judge model deliberately **distinct** (no self-grading), over a 17-item QA set including 4 planted "not in corpus" probes to test that the assistant **abstains instead of hallucinating** — [full report](artifacts/answer-quality-report.md):

| Metric | Score | Why it's the right metric |
|---|---|---|
| Faithfulness | 0.965 | Does the answer stay grounded in retrieved text? |
| Citation correctness | 0.988 | Can the user verify every claim? |
| Abstention accuracy | 0.941 | Does it say "I don't know" instead of inventing? |
| Completeness | 0.838 | Did it use everything relevant? (lowest — and tracked as the open weakness) |

The full taxonomy — **promise → metric → bar → gate** — is in **[artifacts/eval-taxonomy.md](artifacts/eval-taxonomy.md)**. Note the lowest score (completeness) is surfaced, not buried: knowing your weakest dimension *is* the deliverable.

---

## Go-to-market: a beta instrumented to answer one question

Not "ship it and watch signups." The beta is designed to answer **"is this valuable enough that people would pay?"** *before* spending a dollar on growth.

- **Primary metric — value, not volume:** Sean-Ellis PMF (target ≥40% "very disappointed" without it), NPS (≥+30), and explicit **willingness-to-pay**. Signups are a vanity number; these tell me whether there's a business.
- **Activation funnel — find the leak before scaling:** signup → first MCP search (≥45%), connect → search (≥60%). The "aha" is *the assistant answering from your library*; if users don't reach it, nothing downstream matters, so this is where I'd spend the next sprint.
- **First-run engineered for the aha:** a `/welcome` flow, an activation checklist, **one-click OAuth** to Claude (zero config files, zero tokens to copy), and D1/D7 lifecycle nudges — every step pruned to shorten time-to-value.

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

## What I'd do next (in priority order, with the reasoning)

1. **Close the activation leak first.** Instrument connect → first-search in the live cohort, find the single biggest drop-off step, and remove it — *before* any growth spend. Acquisition into a leaky funnel is wasted money.
2. **Validate the flywheel.** Chat-history import + a `save_to_library` write tool (shipped) should make the library self-populate as users work. Next is *measuring* whether it actually drives retention, not assuming it does.
3. **Earn Tier-2, don't assume it.** 768-d embeddings and atomic-fact distillation only ship if the eval needle moves on real cohort queries — quality investment gated on measured lift, not on roadmap inertia.

---

## Artifact index

| Artifact | What it is |
|---|---|
| [positioning.md](artifacts/positioning.md) | Memory-first positioning, competitive teardown, differentiation matrix |
| [ADR-0026-retrieval-architecture.md](artifacts/ADR-0026-retrieval-architecture.md) | Decision record for the hybrid-retrieval + compression + reranker stack |
| [eval-scorecard.md](artifacts/eval-scorecard.md) | Deterministic eval gates (ingestion, isolation, write-scope, retrieval) |
| [answer-quality-report.md](artifacts/answer-quality-report.md) | LLM-as-judge answer-quality report (faithfulness, citation, abstention) |
| [eval-taxonomy.md](artifacts/eval-taxonomy.md) | The full eval taxonomy: promise → metric → bar → gate |

---

## About

Built and shipped solo — product strategy, specs, evaluation, and go-to-market. The application source is private to protect the IP; this repository is the curated product thinking behind it.

**Christin Thomas** · [chrispm.dev](https://www.chrispm.dev) · [github.com/christinthomasdev](https://github.com/christinthomasdev)

_Live at [mdenh.dev](https://mdenh.dev). The decisions, evals, and positioning excerpts here are real build artifacts, lightly curated for a public audience._
