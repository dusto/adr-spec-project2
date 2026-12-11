## What changes

<!-- One or two sentences. Link the Jira Story. -->

OpenSpec change: `openspec/changes/<id>/` (archived into `openspec/specs/` before merge)

## Checklist

- [ ] Behavior changed → spec delta included (or N/A: no behavior change)
- [ ] Rules respected are cited by ID in the proposal (`G-NNNN Rn`, this repo's prefix)
- [ ] New permanent rule? Local → `docs/adr/`; cross-repo → architecture PR (link): 
- [ ] Contradicts an accepted rule? Superseding ADR included (global → architecture PR first)
- [ ] Cross-repo contract change? Contract merged + tagged in architecture; `.architecture-version` bumped
- [ ] `gen-adr-index.sh docs/adr` re-run if ADRs changed
