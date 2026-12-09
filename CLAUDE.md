@AGENTS.md

## Claude Code notes

- Commit format: `type(scope): Subject`, type one of `feat fix docs ci chore refactor test security perf`.
- Before committing, per package (`rag`, `dashboard`), as CI does:

  ```fish
  pnpm --dir rag exec biome ci .
  pnpm --dir rag run typecheck
  pnpm --dir rag test
  pnpm --dir dashboard exec biome ci .
  pnpm --dir dashboard run typecheck
  pnpm --dir dashboard test
  ```

- Biome only for lint and format; never ESLint or Prettier. Node 26, pnpm pinned via `packageManager`.
- The anonymization gate is a hard rule: if `scripts/anonymization-check.sh`
  fails, fix the content, never bypass the hook.
