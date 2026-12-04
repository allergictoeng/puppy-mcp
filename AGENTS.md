# puppy-mcp

An MCP server over the dummyjson **read-only** API: 11 tools across 5 resources
(`products`, `users`, `posts`, `comments`, `todos`) plus one MCP resource for product
categories. TypeScript, Node ≥ 20, stdio transport, no auth, no secrets — it runs from a
clone on any machine.

The project is **specified but not yet scaffolded**. Until the first commit lands, the spec
is the source of truth:

- Spec: `.scratch/puppy-mcp/spec.md`
- Stack: TypeScript + the official MCP SDK (major version pinned at implementation time) +
  a schema library for tool input schemas + a test runner.

## Agent skills

### Issue tracker

Issues and specs live as GitHub issues in `allergictoeng/puppy-mcp`, driven with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles map to their default label strings. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
