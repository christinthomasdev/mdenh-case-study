---
type: adr
status: accepted
date: 2026-06-10
amends: []
related:
  - docs/decisions/0023-first-party-ml-compute-modal.md (Modal ML platform this extends)
  - docs/decisions/0012-semantic-relatedness.md (embeddings + semantic retrieval foundation)
  - docs/decisions/0017-context-api-mcp.md (MCP surface the retrieval pipeline feeds)
  - docs/decisions/0009-privacy-encryption.md (first-party-only posture; no new sub-processor)
  - docs/engineering/retrieval-eval.md (eval harness + measured results)
  - docs/engineering/token-savings-benchmark.md (prior benchmark this extends with quality metrics)
---

> _Curated excerpt from the private mdenh repo, published for the [case study](../README.md). Cross-links to `docs/...` reference the private repo and will not resolve here._

# ADR-0026 — Tier-1 retrieval architecture (hybrid + compression + reranker)

**Status: Accepted** (as built; PRs #28–#31, merged 2026-06-10)

## Context

The MCP token-savings wedge (established in [ADR-0017](0017-context-api-mcp.md)
and measured in [token-savings-benchmark.md](../engineering/token-savings-benchmark.md))
rests on a claim: MCP retrieval returns fewer tokens than pasting the whole
library. That claim is only defensible if the retrieved passages preserve answer
quality — relevance is a precondition, not an afterthought.

The baseline retrieval stack (ADR-0014, vector-only pgvector cosine NN) returns
top-k chunks with no compression and no reranking. Three gaps drove this ADR:

1. Pure-vector retrieval drops exact-token / rare-identifier queries where lexical
   matching wins.
2. Retrieved chunks are returned in full even when only a sentence window is
   relevant to the query — inflating tokens unnecessarily.
3. Candidate ranking has no cross-encoder reranking step, leaving precision
   headroom on the table.

The goal: return the **fewest tokens that preserve answer quality**, matching
Supermemory-class retrieval with **first-party, self-hostable** components — no
content sent to third-party rerankers (ADR-0009 + ADR-0023 posture).

## Decisions

### C1 — Hybrid search via Reciprocal Rank Fusion (shipped PR #28)

`retrieveChunks` now fuses two retrieval arms:

- **Vector arm**: pgvector cosine similarity on `document_chunks.embedding`
  (all-MiniLM-L6-v2 via Modal embed-service, ADR-0023).
- **Lexical arm**: chunk-level full-text search on a new `tsvector` column with a
  GIN index (`migration 0009`; GENERATED column, `to_tsvector('english', content)`).
- **Fusion**: Reciprocal Rank Fusion with K=60. Combined score =
  `1/(K + rank_vector) + 1/(K + rank_lexical)`.

**Graceful degradation:**
- If embeddings are disabled (no `MODAL_EMBED_URL`): lexical-only path.
- If migration 0009 has not been applied (no GIN index): vector-only path.
  Production falls back gracefully; no crash, no scope leak.

Multi-tenant owner-scoping from ADR-0014 is unchanged: all retrieval is gated on
`ownerId` + `projectId`.

**Founder op to activate:** apply `migration 0009` to Neon to enable the lexical
arm. Until then, the system runs vector-only (the pre-ADR-0026 behavior).

### C2 — Extractive context compression (shipped PR #29)

`compressPassage(chunk, query)` in `src/lib/compress.ts` trims each returned
passage to the query-relevant contiguous sentence window:

1. Split chunk text into sentences.
2. Score each sentence by token overlap with the query (extractive, no LLM).
3. Return the contiguous window of `windowSize` sentences (default 3) containing
   the highest-scored sentence.
4. Preserve citation provenance (document title, chunk ID, char offsets) in full —
   only the displayed text is compressed.

Gated by `MCP_COMPRESS_CONTEXT` env var (default ON). Measured compression per
passage: ~60–73%. Applied in `contextForQuery` for both the MCP `search` tool and
the REST `/v1/search` endpoint.

This is a **first-party, extractive** operation. No LLM call, no sub-processor.

### C3 — Cross-encoder reranker on Modal (shipped PR #30, DORMANT until configured)

`rerank-service/` is a first-party Modal service (CPU) running
`BAAI/bge-reranker-base`. It is wired into `retrieveChunks` but **dormant until
activated**:

- `retrieveChunks` over-fetches `RERANK_POOL` candidates (default 30) from the
  hybrid step.
- If `RERANK_SERVICE_URL` + `RERANK_SERVICE_SECRET` are set, it calls the
  rerank-service with the query + full chunk texts, re-orders the pool, and returns
  the top-k.
- If not configured, the hybrid RRF order is used directly (no code path change,
  no error).

The reranker operates on **full chunk text**, before C2 display-compression, so
reranking sees uncompressed content. It never widens the multi-tenant scope.

**Founder op to activate:** deploy `rerank-service/` to Modal and set
`RERANK_SERVICE_URL` + `RERANK_SERVICE_SECRET` in Vercel. The hybrid +
compression pipeline (C1 + C2) is already active once migration 0009 lands.

### C4 — Measurement (shipped PR #31)

Offline eval harness at `scripts/retrieval-eval/`, runnable as
`npm run eval:retrieval`. No DB, no Modal, no network required. Reuses the
token-bench corpus and tokenizer.

**Headline result** (2026-06-10 run, synthetic corpus):

> +hybrid holds Recall@5 at **0.987** (vs baseline 0.987); with compression the
> median tokens returned drop **69%** vs the vector-only baseline — **~3.2x less
> returned context per query** (1772 → 548 median tokens).

This is the honest, defensible form of the token-savings claim: *fewer tokens at
the same recall*, not just fewer tokens. See
[retrieval-eval.md](../engineering/retrieval-eval.md) for full methodology,
results table, and honesty caveats.

**Honesty caveats (load-bearing):**
- Synthetic corpus of 8 fabricated docs (~13.6k tokens total). Not user data.
- TF-IDF cosine is a proxy for the production MiniLM semantic ranker.
- Reranker (C3) modeled as an oracle upper bound only — the Modal service cannot
  run offline.
- The corpus is small and lexically clean enough that the TF-IDF baseline is
  already near ceiling; the eval does **not** demonstrate a hybrid recall lift.
  See retrieval-eval.md §Honest findings.

## Founder ops checklist

1. **Apply migration 0009** to Neon (adds `tsvector` chunk column + GIN index).
   Until applied, retrieval runs vector-only (pre-ADR-0026 behavior, no degradation).
2. **Deploy `rerank-service/`** to Modal and set `RERANK_SERVICE_URL` +
   `RERANK_SERVICE_SECRET` in Vercel to activate the cross-encoder reranker (C3).
   The pipeline is fully functional without it.

## Deferred (Tier 2/3 — not built)

The following were considered and explicitly deferred:

- **Better embeddings**: migrate from all-MiniLM-L6-v2 (384-d) to bge-large or
  nomic-embed-text (768-d). Requires a schema migration + re-embed of all chunks.
  Deferred until the synthetic eval ceiling is broken with real user data.
- **Structure-aware chunking**: heading-aware boundaries, table preservation.
  Deferred; current ~180-word chunker is sufficient for the beta corpus sizes.
- **Query rewriting / HyDE** (Hypothetical Document Embeddings): generate a
  hypothetical answer to improve the query embedding. Deferred; adds latency and
  an LLM call.
- **Chat-fact distillation**: import chat history (#33) and extract atomic facts
  (~15 tokens each) as editable notes (#34). The curation differentiator vs
  Supermemory's invisible auto-extraction. A timestamped fact store captures ~80%
  of the benefit more cheaply than a full entity/temporal graph. Deferred to
  Tier-2/3 after beta.
- **Entity/temporal graph**: full knowledge-graph layer over extracted facts.
  Deferred; see chat-fact distillation above.

## Consequences

- **Token savings claim is now defensible**: 69% fewer tokens at Recall@5 = 0.987,
  measured with a deterministic offline harness that tracks production
  `rrf.ts`/`compress.ts` via a drift-guard test.
- **Retrieval is now gated on quality**: `npm run eval:retrieval` gives a
  Recall@k/MRR/nDCG baseline; ranking changes can be evaluated before merge.
- **Reranker headroom is sized**: the oracle upper bound (Recall@5 1.000, MRR 1.000)
  shows what a perfect reranker over the hybrid pool would recover — one missed
  paraphrase doc and ordering perfection.
- **Compression is extractive and first-party**: no new LLM calls, no new
  sub-processor, no ADR-0009 change required.
- **Two founder ops gated**: the full pipeline needs migration 0009 (lexical arm)
  and Modal rerank-service deployment (C3) before claiming the full benefit in
  production.

## Alternatives considered

**Third-party reranker API (Cohere, Jina)**: rejected. ADR-0009 + ADR-0023
posture requires content to stay first-party. A hosted reranker API would send
chunk text to a third-party sub-processor.

**LLM-based compression (summarization)**: rejected for C2. Adds latency, cost,
and an LLM sub-processor dependency. Extractive sentence-window compression
achieves ~60–73% reduction with zero LLM calls.

**Single-arm retrieval (vector only or lexical only)**: rejected. Hybrid RRF is
the established approach for recovering from the failure modes of each arm alone.
The eval shows no lift on this synthetic corpus, but that is a corpus ceiling
artifact, not evidence against hybrid (see retrieval-eval.md §Honest findings).
