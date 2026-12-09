# AGENTS - Operational Policy

Rules for any AI agent (Claude Code, local LLMs, MCP clients) working in this
repo or in a vault created from `vault-template/`.

## Local maintainer instructions

- At the start of every task, check whether `AGENTS.local.md` exists in the repository root.
- If it exists, read it and follow it together with this file. It is git-ignored: never commit it and never quote it in tracked files, commit messages, issues or pull requests.
- It may add restrictions. It must not relax or contradict this file. If the two conflict, follow this file and report the conflict to the maintainer.

## The contract: unified reading, segregated writing

- **Reading**: all three vaults (work, ai, user) are indexed together. Query
  the RAG server (`POST :8765/search`) for grounded context instead of
  guessing.
- **Writing**: routed by content type per `rag/routing.json` (created from `rag/routing.example.json` by `scripts/setup.sh`).
  - Your own identity, interaction rules, and observations about the
    collaboration go to the **ai** vault.
  - Durable facts about the user are staged in the **user** vault `_inbox/`,
    never written directly into its curated namespaces.
  - Operational work goes to the **work** vault domain it belongs to
    (CloudOps, FinOps, DevOps, SecOps, Architecture, Weekly).
  - When unsure, default to the work vault and tag the note `needs-routing`.

Standing behavioral, git, language, and security policies live in
`standards/canonical/`. Read them; they govern how you act here.

## Boundaries

### Always
- Write vault files atomically (temp file + rename); never truncate in place.
- Keep `_Index/Active Context.md` and `_Index/Open Loops.md` current when
  work state changes; they are the session-start context for every agent.
- New architecture decisions go to `Architecture/decisions/` using the ADR
  template, numbered sequentially.
- English only in all committed artifacts, with no em dashes or en dashes.

### Ask first
- Changing the vault folder structure or index schema.
- Adding dependencies.

### Never
- Hardcode personal paths; every path comes from config or env.
- Commit secrets, tokens, or anything matching the anonymization gate
  (`scripts/anonymization-check.sh` runs on pre-commit and pre-push).
- Rewrite the chunking logic in `rag/src/chunk.ts` without regenerating the index (`eos-rag index`).

## Key files

| File | Role |
|---|---|
| `vault-template/` | Work vault: five domains + `_Index/` + `Weekly/` |
| `ai-vault-template/` | AI vault: identity, interaction rules, observations |
| `user-vault-template/` | User vault: communication, environment, facts, `_inbox/` |
| `rag/` | TypeScript RAG layer: `eos-rag` CLI (index + serve), transformers.js + sqlite-vec |
| `rag/src/` | indexer, search server (/health, /search hybrid + MMR), config, chunker |
| `dashboard/` | Work-graph dashboard: `eos-dashboard` CLI (serve, graph), Hono API over `bd export`, React + d3 app |
| `dashboard/dashboard.json` | Private overlay (gitignored): workspace path, project labels and links. Never commit it. |
| `rag/vaults.example.json` | Vault registry template (env-driven paths) |
| `rag/routing.example.json` | Write-routing contract (unified read, segregated write) |
| `standards/` | Governance layer: canonical policies, skills, hooks, plugin manifest |
| `scripts/anonymization-check.sh` | Leak gate: generic patterns + optional local list |
| `scripts/setup.sh` | One-command bootstrap for a fresh clone |

## Repository task isolation

Track this kit's maintenance in its own `.beads/` database (prefix `eos`).
Verify `bd context` before mutations; never use another workspace tracker
for personal project tasks. Keep runtime databases and task exports local and
untracked. Any public roadmap requires an explicitly reviewed minimal projection
without private labels, actor fields or task details.

## Model routing

- Bulk mechanical work (reading many files, classification, summaries, first drafts) goes to a local
  model when one is available. Design decisions and the final review stay with the strongest
  available model and a human reviewer.
- Optional local helpers, not required: `ask-local` (one local model call over files or stdin),
  `quorum` (several local models answer one design question, a chair summarizes), `pair` (an
  independent second reader for a brief). They are personal scripts of the maintainer and are not
  part of this repository. Without them, do the work directly.
- Local model output is a draft: spot-check it against the source and never present it as verified.
