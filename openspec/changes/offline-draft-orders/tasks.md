# Tasks: offline-draft-orders

1. [ ] Draft store: IndexedDB wrapper (`saveDraft`, `listDrafts`, `deleteDraft`), id + key minted on save
2. [ ] Submitter: replays drafts on `online` + backoff; deletes on `201`/`409`; surfaces `422`
3. [ ] Checkout: offline confirm → `saveDraft` → confirmation page with "pending submission" badge
0. [x] Decide: ADR PRs in adr-spec-architecture merged (B-0002 accepted, server-side store rejected) <!-- adr-check:ignore -->
4. [ ] Spec: archive this change into `openspec/specs/checkout` before merge
