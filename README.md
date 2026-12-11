# adr-spec-project2: Storefront (example)

Example **code repo** in a multi-repo ADR/spec setup. It plays the *Storefront*: it
**consumes** the Orders API v2 provided by
[adr-spec-project1](https://github.com/dusto/adr-spec-project1). There is no real code;
the point is where each kind of document lives.

- ADR prefix **`B`**. Its ADRs live in the architecture repo:
  [`adr/project2/`](https://github.com/dusto/adr-spec-architecture/tree/main/adr/project2)
- Process, global rules, templates: [adr-spec-architecture](https://github.com/dusto/adr-spec-architecture)

```
AGENTS.md                                pointer to shared rules + local facts
.architecture-version                    pinned tag for design/contracts
openspec/specs/checkout/                 living spec: what checkout does now
openspec/changes/offline-draft-orders/   an IN-FLIGHT change, as it looks in its code PR
examples/                                what the Jira Story + Sub-tasks would contain
```

What this repo shows, end to end:
1. **Draft**: `openspec/changes/offline-draft-orders/` (proposal, design, tasks, spec delta).
2. **Decide first**: the design produced two ADR PRs in the architecture repo:
   B-0002 (browser-only drafts) merged as **accepted**, and the server-side
   alternative merged as **rejected**, kept with its reasoning.
3. **Implement**: this repo's code PR cites only accepted ADRs; before merge the
   change is archived into `openspec/specs/checkout`.
4. **Work**: `examples/jira-offline-draft-orders.md` (in real use, only in Jira).
