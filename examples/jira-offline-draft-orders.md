# Example: Jira Story + Sub-tasks for `offline-draft-orders`

> **Illustration only.** In real use this content exists only in Jira, never in a
> repo. Work items are ephemeral; the code repo keeps the spec, the architecture repo
> keeps the ADRs.
>
> Note the ordering: the ADR decisions were merged in the architecture repo **before**
> this Story's code work started, so there is no "accept the ADR" sub-task.

---

## Story STORE-123: Offline draft orders

*Summary*
Mobile users lose checkouts when connectivity drops. Confirming offline will save a
local draft that submits itself on reconnect, idempotently, so it never creates a
duplicate order.

*Links*
- PR: `adr-spec-project2#<n>` (contains `openspec/changes/offline-draft-orders/`)
- Living spec after merge: `openspec/specs/checkout/spec.md`
- Contract (unchanged): `adr-spec-architecture/design/contracts/orders-api.md@v0.1.0`
- ADR PRs, decided first: B-0002 **accepted**; server-side store **rejected** (kept in `adr/project2/`) <!-- adr-check:ignore -->

*Constraints*
- G-0002 R3: no automatic retry of a non-idempotent call without an `Idempotency-Key`
- G-0004 R1: IDs are UUIDv7 strings
- B-0001 R1: Storefront stores no order state server-side
- B-0002 R1/R2: drafts are browser-only; id + key are fixed at draft creation

*Acceptance:* the spec delta's scenarios: Confirm while offline · Reconnect · Many
attempts, one order · Safe retry (modified)

---

## Sub-task STORE-124: Draft store

*Goal:* Persist draft orders in the browser.

*Files:* `src/drafts/store.ts` (new), `src/drafts/store.test.ts` (new)

*Contract:*
```ts
saveDraft(cart: Cart): Promise<Draft>   // mints id = uuidv7(), key = uuidv7()
listDrafts(): Promise<Draft[]>
deleteDraft(id: string): Promise<void>
type Draft = { id: string; idempotencyKey: string; cart: Cart; createdAt: string }
```
`id` and `idempotencyKey` are never modified after `saveDraft`.

*Rules (snapshot; source of truth is the ADR):*
- B-0002 R1: A draft exists only in browser storage until submitted; servers never persist drafts.
- B-0002 R2: A draft's id and key are minted at creation and never change.
- G-0004 R1: IDs are UUIDv7, lowercase hyphenated strings.

*Verify:* `npm test -- src/drafts/store.test.ts`

*Depends on:* none

---

## Sub-task STORE-125: Draft submitter

*Goal:* Submit stored drafts when online, idempotently.

*Files:* `src/drafts/submitter.ts` (new) + test

*Contract:* on `online` and with backoff 1s→60s: `POST /v2/orders` with the draft's
`id` in the body and its key as `Idempotency-Key`. `201` or `409` → `deleteDraft`.
`422` → keep the draft and mark it `invalid`.

*Rules (snapshot):*
- G-0002 R3: Never retry a non-idempotent call without an `Idempotency-Key`; replays return the original response.
- B-0002 R2: Use the draft's original id + key on every attempt.

*Verify:* `npm test -- src/drafts/submitter.test.ts`

*Depends on:* STORE-124

---

## Sub-task STORE-126: Offline checkout path

*Goal:* Confirming offline saves a draft and shows the pending confirmation page.

*Files:* `src/checkout/confirm.ts`, `src/checkout/ConfirmationPage.tsx`

*Contract:* if `!navigator.onLine` or the submit fails with a network error →
`saveDraft(cart)` → render the confirmation page with `draft.id` and a "pending
submission" badge.

*Rules (snapshot):*
- B-0001 R1: Order state is not stored server-side by Storefront.

*Verify:* `npm run test:e2e -- offline-checkout`

*Depends on:* STORE-124

---

## Sub-task STORE-127: Archive the spec

*Goal:* Fold the change into the living spec before merge.

*Files:* `openspec/`

*Contract:* `openspec archive offline-draft-orders` moves the delta into
`openspec/specs/checkout/spec.md` and removes the change folder.

*Verify:*
```sh
../adr-spec-architecture/scripts/check-adr-refs.sh .
```

*Depends on:* STORE-125, STORE-126
