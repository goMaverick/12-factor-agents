# AGENTS.md

## Cursor Cloud specific instructions

This repository is primarily the **12-factor-agents** written guide (Markdown in `content/`, `workshops/`, `drafts/`). The runnable code lives under `packages/`:

- `packages/walkthroughgen` — TypeScript CLI (Jest tests) that generates walkthrough markdown/folders from a `walkthrough.yaml`. This is the main runnable/testable component and needs **no API keys**.
- `packages/create-12-factor-agent/template` — a scaffold for an example agent. It is a template (no top-level package/bin), depends on BAML + `humanlayer` and `"latest"` dependencies, and actually *running* the agent requires LLM provider credentials (e.g. OpenAI/Anthropic). Prefer typecheck/build over live runs unless secrets are provided.

### walkthroughgen (primary component)

Work from `packages/walkthroughgen`:

- Test: `npm test` (Jest via ts-jest; 20 e2e tests).
- Typecheck: `npx tsc --noEmit`.
- Run the CLI end-to-end without adding a build script: compile with `npx tsc --outDir dist`, then `node dist/src/index.js generate <walkthrough.yaml>`. Example: from `examples/typescript`, run `node ../../dist/src/index.js generate walkthrough.yaml` (writes to `build/`, which is gitignored).

Non-obvious notes:
- There is **no lint** config for `walkthroughgen` and **no `build` script** in its `package.json`; use `tsc` directly as above. `main` points to `index.js` but the entrypoint source is `src/index.ts`.
- `dist/` is **not** gitignored here (only `.tmptest*` is). Delete `dist/` after ad-hoc compiles so it isn't accidentally committed.
- `node_modules/` under `packages/walkthroughgen` is not covered by a `.gitignore`; never stage it.

### Notes on the agent template

- To typecheck the scaffold: `cd packages/create-12-factor-agent/template && npm install && npx tsc` (it has an ESLint config via devDeps and a `build`/`dev` script). Running `npm run dev` (`tsx src/index.ts`) needs LLM credentials and a `baml generate` step, so it will not run end-to-end without secrets.
