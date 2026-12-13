# Example: Work item for `offline-draft-orders`

> **Illustration only.** In real use this card lives in your issue tracker, never in a
> repository.
>
> **Key rule:** Do **not** mirror `tasks.md` into sub-tasks in your issue tracker. The
> issue tracker owns planning, ownership, and status; the OpenSpec Store holds the
> normative spec (`openspec/changes/offline-draft-orders/`) and the execution checklist
> (`tasks.md`). If this card and the spec ever disagree, trust the spec.

---

## Work item `STORE-123`: Offline draft orders

### Summary
Mobile users lose checkouts when connectivity drops between confirm and submission.
Confirming offline saves a browser-local draft that submits itself automatically on
reconnect, idempotently, so it never creates a duplicate order.

### Links
- **Spec & execution checklist (authoritative):**
  `adr-spec-architecture/openspec/changes/offline-draft-orders/` (Store PR: `adr-spec-architecture#<n>`)
- **Living spec after archive:**
  `adr-spec-architecture/openspec/specs/project2/checkout/spec.md`
- **Parent RFC:** none (single-repo change; no cross-repo contract or topology change)
- **ADR PRs (decided first):** B-0002 **accepted**; B-0003 (server-side drafts) **rejected** <!-- adr-check:ignore -->
- **Code PR(s):** `adr-spec-project2#<n>`

### Acceptance criteria (stakeholder summary)
*(Detailed SHALL/MUST and WHEN/THEN scenarios live in the OpenSpec delta spec.)*

- Confirming checkout offline saves a draft locally and shows a confirmation page with a
  "pending submission" indicator and final order ID.
- Reconnecting submits the draft automatically and clears the pending indicator.
- Repeated retries or reloads never create more than one order (G-0007 R3, B-0002 R2).
- Storefront never persists unsubmitted drafts server-side (B-0001 R1, B-0002 R1).

### Done when
- All code PR(s) in `adr-spec-project2` have merged.
- `openspec archive offline-draft-orders` has merged in `adr-spec-architecture`.
