# Retrieval evaluation

Baseline for retrieval budgets, ranking modes, and MCP integration, measured
on the shipped templates. Rerun after any change to chunking, ranking, or the
embedding model.

## Method

- Query set: `rag/eval/queries.json`, 15 English queries over the three
  template vaults. Each query names a gold note and an answer phrase the
  answering chunk must contain.
- Runner: `node rag/eval/run.mjs [queries.json]` from the repo root after
  `pnpm --dir rag run build`. It builds a throwaway index in a temp dir; the
  configured index is never touched. `EOS_EVAL_VERBOSE=1` lists misses.
- Metrics: hit@1, hit@3, MRR@8 on the gold note; "answer in top-3" checks
  that a top-3 chunk contains the answer phrase.
- Corpus: 86 chunks. Chunk length p50 179, p90 584, max 1288 characters
  (chunker cap 1500). Measured 2026-12-18.
- Model: `intfloat/multilingual-e5-small`, run locally.

## Ranking

| Mode | hit@1 | hit@3 | MRR@8 | answer in top-3 | p50 ms |
|---|---|---|---|---|---|
| vector | 13/15 | 15/15 | 0.92 | 15/15 | 2 |
| hybrid | 13/15 | 15/15 | 0.92 | 15/15 | 4 |
| vector + MMR | 13/15 | 15/15 | 0.92 | 15/15 | 4 |
| hybrid + MMR | 13/15 | 15/15 | 0.92 | 15/15 | 4 |

- All four modes score the same on this set. It is too small to separate them.
- MMR relies on the normalized relevance scores already in `main`. Before that
  fix it dropped gold notes on an earlier version of this corpus.
- The two hit@1 misses are the same in every mode: `vault-map` ranks second,
  behind `SecOps/README.md`, and `inbox-staging` ranks third, behind a related
  note in the AI vault.

## Budgets

Mean response size per query, hybrid mode. Tokens estimated as characters / 4.

| top | full chunks, chars | ~tokens | 200-char snippets, chars | answer kept | 400-char snippets, chars | answer kept |
|---|---|---|---|---|---|---|
| 3 | 702 | 175 | 495 | 13/15 | 631 | 14/15 |
| 5 | 1650 | 413 | 828 | 13/15 | 1176 | 14/15 |
| 8 | 3003 | 751 | 1320 | 13/15 | 1962 | 14/15 |

- Full chunks at the default `top` 8 cost about 750 tokens. That is small
  next to an agent context window, so budget pressure does not justify
  snippets on a template-sized corpus.
- Prefix snippets lose the answer in 2 of 15 queries at 200 characters and in
  1 of 15 at 400. They cut the response by a third to a half at `top` 8.
- Full chunks already hold one heading section each, so "full chunk
  retrieval" and the current response are the same thing.

## MCP integration

There is no MCP server today; agents call `POST /search` over HTTP.

| Option | Pros | Cons |
|---|---|---|
| Keep HTTP only | No new dependency; works with any client that can run curl | Agents need a shell tool and a documented request shape |
| Thin MCP wrapper over `/search` (stdio) | Native tool call in MCP clients; typed schema; no shell needed | New dependency (MCP SDK) needs approval; one more process to run |
| MCP wrapper with `search` (snippets) + `get_chunk` (full) | Lowest token cost on large corpora | Two round trips; snippets lose some answers, per the budget table |

## Recommendations

Opinion, based on the numbers above:

- Default agent calls to `top` 5: hit@3 is 15/15 and the response is about 410
  tokens. This set gives no reason to prefer one ranking mode.
- Return full chunks, not snippets, until a real vault shows p90 chunk size
  or response size as a problem. Re-measure on the live vault once it is
  configured.
- If MCP is added, use the thin single-tool wrapper over `/search` with the
  same defaults. Adding the MCP SDK is a new dependency and needs owner
  approval per `AGENTS.md`.
