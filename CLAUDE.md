# CLAUDE.md — linear-mcp

Production-grade, open-source MCP server for Linear. **Project 2 of 3.** Full architecture & rationale: `../../06-Portfolio-Build-Plan.md` (Project 2 section). Career context: `../../CLAUDE.md`.

## This is a PUBLIC artifact
It's open-sourced (MIT) and published to npm — it's the headline FDE deliverable. Hold a high quality bar: clean README, architecture diagram, one-line install, demo GIF/Loom.

## Build conventions
- **TypeScript**, MCP server on `@modelcontextprotocol/sdk`.
- **`zod`** schemas for every tool — both **input and output**.
- 6–10 tools: search / get / create / update / comment, list teams / projects.
- **Resilience is the differentiator:** OAuth/token handling, rate-limit handling, retries w/ exponential backoff, pagination, idempotency, structured recoverable errors.
- **Tool-use evals** (right tool, right args, across N scenarios) — reuse the EvalOps harness (`evalops-sdk`).
- Tests with **Vitest**; GitHub Actions CI; publish to npm + list in an MCP registry.

## Secrets
`LINEAR_API_KEY` (personal key for dev/tests), `ANTHROPIC_API_KEY` (reference agent + evals). OAuth app is a later hardening step.

## Definition of done
Public repo + npm package + registry listing, green CI, tool-use eval suite, Loom of a live multi-step task.
