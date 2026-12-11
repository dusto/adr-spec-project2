# adr-spec-project2 — Storefront (example)

Example **project repo** in a multi-repo ADR/spec setup. It plays the *Storefront*:
it **consumes** the Orders API v2 provided by
[adr-spec-project1](https://github.com/dusto/adr-spec-project1). There is no real code;
the point is where each kind of document lives.

- ADR prefix: **`B`** (registered in the architecture repo's `REGISTRY.md`)
- Process, global rules, templates: [adr-spec-architecture](https://github.com/dusto/adr-spec-architecture)

```
AGENTS.md                                pointer to shared rules + local facts
.architecture-version                    pinned tag of the architecture repo
docs/adr/                                LOCAL ADRs (B-NNNN) + generated index
openspec/specs/checkout/                 living spec: what checkout does now
openspec/changes/offline-draft-orders/   an IN-FLIGHT change, as it looks during review
examples/                                what the Jira Story + Sub-tasks would contain
```

What this repo shows:
- **B-0001** a consumer-side local rule built on a global one (G-0002 R1).
- **B-0002** a *proposed* ADR added in the same PR as the change that needs it.
- **openspec/changes/offline-draft-orders** a full draft: proposal, design (with the
  decisions that did *not* become ADRs), tasks, and a spec delta against
  `openspec/specs/checkout`. On merge it is archived into the living spec and the
  folder disappears. The matching Jira Story/Sub-tasks are illustrated in
  `examples/jira-offline-draft-orders.md` (in real use they live only in Jira).
