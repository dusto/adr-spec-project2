# AGENTS.md

## Architecture & docs

This repo follows the shared rules in
`../adr-spec-architecture/agents/shared-rules.md`. Read them first; they are not
repeated here. CI checks out the architecture repo at the tag in
`.architecture-version`; locally, keep `../adr-spec-architecture` at that tag.

| What | Where |
|------|-------|
| This repo's ADR prefix | `B` |
| Global ADRs | `../adr-spec-architecture/adr/` — cite `G-NNNN Rn` |
| Local ADRs | `docs/adr/` — cite `B-NNNN Rn` |
| Living specs | `openspec/specs/` |
| In-flight changes | `openspec/changes/` |
| Contracts this repo implements | `../adr-spec-architecture/design/contracts/orders-api.md` (**consumer**) |

## Verify

```sh
make check   # placeholder: this example repo has no code
../adr-spec-architecture/scripts/gen-adr-index.sh docs/adr --check
../adr-spec-architecture/scripts/check-adr-refs.sh .
```

## Repo-specific notes

- Storefront never owns order state (B-0001 R1). If you need an order field that is
  not in the contract at the pinned tag, the change starts as an architecture PR.
- Do not cite Orders' local ADRs (`A-…`); if Storefront depends on one of its
  rules, that rule must be promoted to global (G-0001 R3).
