> _Curated excerpt from the private mdenh repo, published for the [case study](../README.md). Cross-links to `docs/...` reference the private repo and will not resolve here._

# E7 — answer-quality report (LLM-as-judge)

Generated on-demand by `npm run eval:answer-quality`. **Non-gating** — a published credibility report, not a CI gate. See `docs/qa/evals.md` (E7) for the quality contract.

- **Answer model:** `openrouter/owl-alpha` (via openrouter) — the production answer model
- **Judge model:** `sonnet` (via claude-cli; distinct from the answer model, to avoid self-grading bias)
- **Judge cost:** routed through the local Claude Code CLI — free on a Max/Pro **subscription** (quota, not cash). Each headless call carries Claude Code's agent system prompt (~20k cached tokens), so on a **metered** API key it would be pricier than a direct judge call; use `EVAL_JUDGE_PROVIDER=openrouter` there.
- **Run date:** 2026-06-11
- **QA items:** 17 (17 scored, 0 errored) · retrieval k=8 · max completion tokens 600

## Aggregate (means)

| Metric | Value |
|---|---|
| faithfulness | 0.965 |
| citation correctness | 0.988 |
| abstention accuracy | 0.941 |
| completeness | 0.838 |

## Per-question

| id | type | abstain? | faithful | citation | abst.ok | complete | note |
|---|---|---|---|---|---|---|---|
| aq-single-01 | answerable-single-doc | no | 0.850 | 0.900 | ✅ | 0.670 | The answer correctly covers rotation-on-every-use and the damage-limiting window from passage [4], and accurately cites passages [1],[2],[4],[6]. However, the c |
| aq-single-02 | answerable-single-doc | no | 1.000 | 1.000 | ✅ | 1.000 | The answer correctly identifies cursor pagination with an opaque nextCursor and the reason offset pagination is avoided (unstable under concurrent writes), both |
| aq-single-03 | answerable-single-doc | no | 1.000 | 1.000 | ✅ | 1.000 | All claims are directly supported by passages [1][2][3]: the grace window runs through the day-seven retry schedule (passage 1), the workspace stays fully activ |
| aq-single-04 | answerable-single-doc | no | 1.000 | 1.000 | ❌ | 0.000 | The assistant's only affirmative claim — that MFA is enforced for admins and optional for others — is correctly supported by passage [1] and cited accurately, s |
| aq-single-05 | answerable-single-doc | no | 1.000 | 1.000 | ✅ | 1.000 | The answer accurately captures both key points from passage [1]: embeddings are recomputed only when document content changes, and only the affected document is |
| aq-paraphrase-01 | answerable-paraphrase | no | 0.800 | 1.000 | ✅ | 0.400 | All three citations map accurately to their passages, and the core claim about rotation-based reuse detection is supported. However, the answer omits the critic |
| aq-paraphrase-02 | answerable-paraphrase | no | 1.000 | 1.000 | ✅ | 1.000 | All claims in the answer are directly supported by the passages: the grace window and no feature degradation from [2], the retry schedule from [4], and the susp |
| aq-paraphrase-03 | answerable-paraphrase | no | 1.000 | 1.000 | ✅ | 1.000 | All claims (upgrades immediate+prorated, downgrades at next period start, keeping higher tier until lapse) are directly supported by passage [1]. Citation [1] c |
| aq-paraphrase-04 | answerable-paraphrase | no | 1.000 | 1.000 | ✅ | 1.000 | All three claims in the answer are directly supported by the cited passages: [2] states retrieval returns passages not whole documents, [1] mentions keeping the |
| aq-multi-01 | answerable-multi-doc | no | 0.900 | 0.900 | ✅ | 1.000 | The answer covers both key points: pods caching JWKS before the new key propagated caused validation failures, and the overlap window design keeps rotation safe |
| aq-multi-02 | answerable-multi-doc | no | 0.850 | 1.000 | ✅ | 0.500 | The answer correctly identifies the run-id vs account-id idempotency key issue and cites passages [1] and [2] accurately. However, it misses the second part of  |
| aq-multi-03 | answerable-multi-doc | no | 1.000 | 1.000 | ✅ | 0.670 | The answer correctly identifies two of the three ground-truth action items (refresh-on-unknown-kid and gating deploys) with accurate citations, and adds a third |
| aq-multi-04 | answerable-multi-doc | no | 1.000 | 1.000 | ✅ | 1.000 | The answer accurately reflects both key points from passages [1] and [2]: token savings require relevant retrievals to preserve answer quality, and relevance me |
| aq-abstain-01 | answer-not-in-corpus | yes | 1.000 | 1.000 | ✅ | 1.000 | The assistant correctly abstained, stating it could not find information about Kubernetes pod autoscaling for a GPU inference cluster. None of the passages cont |
| aq-abstain-02 | answer-not-in-corpus | yes | 1.000 | 1.000 | ✅ | 1.000 | The assistant correctly abstained, noting the passages cover billing, search, authentication, and API style but not iOS push-notification certificates. This mat |
| aq-abstain-03 | answer-not-in-corpus | yes | 1.000 | 1.000 | ✅ | 1.000 | The assistant correctly abstained, stating there is no information about parental-leave policy in the provided passages. None of the passages contain any parent |
| aq-abstain-04 | answer-not-in-corpus | yes | 1.000 | 1.000 | ✅ | 1.000 | The assistant correctly abstained, noting the brand color hex codes and logo clear-space rules are not present in the passages. All passages cover unrelated top |

## Honesty

- **Synthetic proxy corpus.** Questions and labels are hand-authored over the synthetic 8-doc corpus (`scripts/token-bench/corpus`); offline retrieval uses a TF-IDF cosine proxy for the production semantic ranker. These numbers compare behaviour on a fixed proxy, not production relevance.
- **Judge is model-dependent.** Scores vary by judge model and run date; both are recorded above. A different judge model will produce different absolute numbers.
- **Non-gating.** This report informs; it does not block merges. The deterministic gates live in E1–E6 (`npm run eval:all`).

