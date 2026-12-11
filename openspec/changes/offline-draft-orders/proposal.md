# Proposal: Offline draft orders

- Change ID: `offline-draft-orders` · Jira: STORE-123 (example)
- Respects: G-0002 R3, G-0004 R1–R2, B-0001 R1, B-0002 R1–R2
- Decided first (architecture repo): B-0002 accepted; the server-side alternative rejected <!-- adr-check:ignore -->

## Why

Mobile users lose their checkout when connectivity drops between "confirm" and the
`POST`. They have to rebuild the cart, and some retry blindly and create duplicates.

## What changes

- Confirming checkout while offline saves a **draft** order locally.
- When connectivity returns, the draft is submitted automatically. Every attempt is
  an idempotent replay.
- The confirmation page shows a draft immediately, under its final order `id`.

## Non-goals

- Syncing drafts across devices.
- Offline browsing or cart editing (separate change).
- Any change to the Orders API contract. v2 already supports client-minted IDs and
  idempotency keys, so **no architecture PR is needed**.

## Impact

- Storefront only. Spec: `checkout` (one ADDED, one MODIFIED requirement).
- No ADRs in this PR: they were decided first in the architecture repo (G-0005 R6).
