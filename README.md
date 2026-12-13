# adr-spec-project2: Storefront (example)

Example **code repo** in a multi-repo ADR + OpenSpec Store setup. It plays the
*Storefront*: it **consumes** the Orders API v2 provided by
[adr-spec-project1](https://github.com/dusto/adr-spec-project1). There is no real code;
the point is where each kind of document lives.

- **OpenSpec Store & architecture repo:** [adr-spec-architecture](https://github.com/dusto/adr-spec-architecture)
- **ADR prefix `B`:** [`adr/project2/`](https://github.com/dusto/adr-spec-architecture/tree/main/adr/project2)
- **Living specs:** [`openspec/specs/project2/`](https://github.com/dusto/adr-spec-architecture/tree/main/openspec/specs/project2)
- **In-flight change example:** [`openspec/changes/offline-draft-orders/`](https://github.com/dusto/adr-spec-architecture/tree/main/openspec/changes/offline-draft-orders)
- **Consumed contract:** [`openspec/specs/contracts/orders-api/spec.md`](https://github.com/dusto/adr-spec-architecture/blob/main/openspec/specs/contracts/orders-api/spec.md)

```
AGENTS.md                                  pointer to shared rules + local facts
.architecture-version                      optional pinned tag for cross-repo contracts
openspec/config.yaml                       config-only OpenSpec Store pointer (`store: adr-spec-architecture`)
examples/work-item-offline-draft-orders.md illustration of a 1:1 issue-tracker work item
```

What this repo shows, end to end:
1. **Pure code repo (G-0006 R1):** no ADRs and no local `openspec/specs/` or
   `openspec/changes/` live here—only `openspec/config.yaml` pointing to the central
   OpenSpec Store.
2. **Decide first:** in `adr-spec-architecture`, `offline-draft-orders` produced two ADR
   PRs: B-0002 (browser-only drafts) merged as **accepted**, and the server-side
   alternative merged as **rejected**, kept with its reasoning.
3. **Draft & implement:** `openspec/changes/offline-draft-orders/` lives in the central
   store while code commits/PRs merge here. Once all code lands, a single store PR runs
   `openspec archive offline-draft-orders` to fold deltas into
   `openspec/specs/project2/checkout/spec.md`.
4. **Work tracking:** `examples/work-item-offline-draft-orders.md` shows a lean,
   tool-agnostic work item linking 1:1 to the store change (without mirroring `tasks.md`
   into sub-tasks).
