# AGENTS.md

## Architecture & docs

This repo follows the shared rules in
`../adr-spec-architecture/agents/shared-rules.md`. Read them first; they are not
repeated here. Keep `../adr-spec-architecture` on `main` (ADRs are append-only); read
contracts at the tag in `.architecture-version`.

| What | Where |
|------|-------|
| This repo's ADRs (prefix `B`) | `../adr-spec-architecture/adr/project2/`: cite `B-NNNN Rn` |
| Global ADRs | `../adr-spec-architecture/adr/global/`: cite `G-NNNN Rn` |
| New ADRs | PR in the architecture repo, **never** in this repo |
| Living specs | `openspec/specs/` |
| In-flight changes | `openspec/changes/` |
| Contracts this repo implements | `design/contracts/orders-api.md` (**consumer**) at the pinned tag |

## Verify

```sh
make check   # placeholder: this example repo has no code
../adr-spec-architecture/scripts/check-adr-refs.sh .
```

## Repo-specific notes

- Storefront never owns order state (B-0001 R1). If you need an order field that is
  not in the contract at the pinned tag, the change starts as an architecture PR.
- Do not rely on Orders' local ADRs (`A-…`); if Storefront depends on one of its
  rules, that rule must be promoted to global (G-0005 R3).
