---
type: product
status: current
date: 2026-06-10
---

> _Curated excerpt from the private mdenh repo, published for the [case study](../README.md). Cross-links to `docs/...` reference the private repo and will not resolve here._

# Positioning — Memory-First

**Effective 2026-06-10 (founder-directed pivot).** mdenh is repositioned from
"enhanced markdown reader" to a **memory-first** product:

> *The private memory your AI plugs into via MCP — memory you can read and edit,
> not memory that reads you.*

The markdown reader becomes a supporting feature, not the hero. This serves both
the market (the reader angle is commoditized) and the founder PM-portfolio goal
(a sharp repositioning + a measurable token-savings outcome: **~80% fewer tokens
(~5.3×)** vs pasting the library — measured with OpenAI's tiktoken at the
production retrieval depth k=5, reproducible via `npm run bench:tokens`. ADR-0026's
earlier ~69%/~3.2× figure was an equal-Recall@5 retrieval-eval result and is kept
as historical context.)

See [Roadmap](roadmap.md) for current phase status. See [Beta Readiness — MCP
Wedge (June 2026)](beta-readiness-2026-06.md) for the six-step hero journey and
GTM launch sequence aligned to this positioning.

---

## Why the pivot

The "connect your notes to your AI via MCP" mechanic is **becoming table stakes**,
not an empty gap. The reader angle does not differentiate. Framing the product as
memory-first sharpens both the pitch and the roadmap: every technical investment
(semantic retrieval, compression, reranker, OCR) maps directly to "better memory
for your AI, fewer tokens burned."

---

## Competitive landscape (researched 2026-06-10)

### Direct competitors in the memory-via-MCP space

**savemarkdown.co ("Save")**
- Near-exact pitch: save markdown → vault → Claude/ChatGPT via MCP.
- Weaknesses that are our openings: web-clip-only input, local-only (no hosted
  persistence), no semantic retrieval, no OCR, no Ask surface.

**Supermemory**
- Consumer + developer memory layer; strong RAG (hybrid + rerank + temporal fact
  graph); auto-extracted (black-box) memory. The most capable direct competitor on
  memory quality.
- Their 99% LongMemEval headline is a compute-heavy agent-swarm result, not their
  production path.
- Key strategic difference: Supermemory extracts and manages memory invisibly.
  mdenh's memory is **curated and inspectable** — you wrote it, you can read it,
  you can edit it.

**Notion official MCP connector**
- Incumbent distribution. Solves the outcome for free if you already live in
  Notion.
- Threat: captures the non-opinionated user before they evaluate alternatives.

**Free OSS Obsidian/markdown-vault MCP servers**
- Commoditize the retrieval mechanic at $0 for technical users.
- Non-threat for the zero-setup, hosted-persistence, OAuth-connected use case.

---

## The moat: why the MCP mechanic is not enough

The MCP mechanic is not a moat. mdenh's defensible axis is the **bundle**:

- Hosted persistence (no local setup, no sync daemon)
- Zero-setup OAuth for Claude.ai web + Claude Desktop (ADR-0025)
- LLM-output-native rendering (the original reader quality, now supporting feature)
- Semantic retrieval + OCR ingestion (content you couldn't otherwise capture)
- Ask surface (single-shot Q&A over your library)
- Privacy-first, first-party-only processing (ADR-0009, ADR-0023)
- Measured token savings: ~80% (~5.3×) fewer tokens vs pasting the library
  (tiktoken at k=5, `npm run bench:tokens`; ADR-0026's ~69%/~3.2× equal-Recall@5
  figure kept as historical)

Plus a distinct memory **philosophy**: **inspectable, curated, markdown-native,
first-party/private** — vs Supermemory's invisible auto-extraction.

The strategy is not to out-benchmark Supermemory on LongMemEval. It is to match
precision + token economy with first-party components and win on auditability,
privacy, and curation ownership.

---

## Differentiation thesis

| Axis | mdenh | Supermemory | Save | Notion MCP | OSS vaults |
|---|---|---|---|---|---|
| Hosted, zero-setup | yes | yes | no (local) | yes (if Notion user) | no |
| OAuth for Claude.ai web | yes (ADR-0025) | yes | no | yes | no |
| Memory is inspectable/editable | yes | no (black-box) | yes | yes | yes |
| Semantic + OCR ingestion | yes | yes | no | limited | no |
| First-party only (no sub-processors) | yes (ADR-0009) | no | yes (local) | no | yes |
| Measured token savings | ~80% (~5.3×) vs pasting, tiktoken k=5 | unstated | unstated | unstated | unstated |
| Privacy-first | yes | unclear | yes (local) | no | yes |

---

## Memory philosophy

mdenh's memory is **what you put there**. You wrote the notes; you can read them
in the reader; you can edit them; your AI retrieves only the relevant spans. This
contrasts with the auto-extraction model (Supermemory, ChatGPT memory) where the
system silently constructs and manages a representation of you that you cannot
easily audit or correct.

The curation differentiator now has a concrete implementation: **chat-history import
(#33) + `save_to_library` MCP write tool (#34)** — shipped 2026-06-11 on branch
`feat/self-populating-library` (ADR-0027). Imported and AI-saved conversations are stored
as full readable markdown documents — not extracted black-box facts. The user can read,
edit, and delete every memory. This is the self-populating library: the library grows as
you work (write tool) and can be seeded from existing AI history (import).

Note: atomic-fact distillation from chat content remains on the Tier-2/3 roadmap (see
ADR-0026 §Deferred) as an optional future layer. In v1, memories are full documents by
design.

---

## Privacy positioning (2026-06-11 reframe)

**Privacy is a feature, not the headline.** The headline is *inspectable, curated, first-party
memory*. Privacy is a meaningful supporting claim — document content, query text, and titles
never leave first-party infrastructure; memory is encrypted at rest; you can read, edit, and
delete every item — but "privacy-first" as the opening line is weaker positioning than leading
with the memory value and the token savings.

What changed with the beta program (ADR-0028): PostHog (US) was added as a usage-shape
analytics sub-processor. This is disclosed in `/privacy`. The hard invariant is unchanged:
**no document content, query text, filenames, or email ever reaches PostHog or any vendor.**
Only action types, counts, booleans, and opaque owner IDs (usage shape, not usage content)
are emitted, with explicit user consent. Session replay is off. The differentiation table
entry "First-party only (no sub-processors)" should be read as "content stays first-party
and encrypted; usage-shape analytics go to PostHog with consent and disclosure."

See [ADR-0009](../decisions/0009-privacy-encryption.md) for the full privacy posture and
sub-processor list, and [ADR-0028](../decisions/0028-beta-program.md) for the analytics
layer details.

---

## Cross-links

- [ADR-0026](../decisions/0026-retrieval-architecture.md) — Tier-1 retrieval
  architecture (hybrid + compression + reranker); includes the equal-Recall@5
  token-savings measurement (~69%/~3.2×) — the headline product claim is now
  ~80%/~5.3× vs pasting the library (tiktoken at k=5, `npm run bench:tokens`).
- [ADR-0025](../decisions/0025-mcp-oauth-stytch.md) — MCP OAuth via Stytch
  (zero-setup for Claude.ai web + Claude Desktop).
- [ADR-0009](../decisions/0009-privacy-encryption.md) — Privacy, encryption, and
  data lifecycle; the first-party-only posture; sub-processor list.
- [ADR-0028](../decisions/0028-beta-program.md) — Beta program decisions; PostHog
  analytics layer; privacy reframe details.
- [Beta Program](beta-program.md) — Goals, funnel, gating, metrics/targets, rollout.
- [Beta Readiness — MCP Wedge](beta-readiness-2026-06.md) — Hero journey and GTM
  launch sequence.
- [Roadmap](roadmap.md) — Current phase and Tier-2/3 candidates.
- [Token-Savings Benchmark](../engineering/token-savings-benchmark.md) — The
  earlier benchmark; ADR-0026 and retrieval-eval.md extend it with quality metrics.
