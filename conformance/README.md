# conformance — the eCash Shuffle wire vectors

The kind-20010 registration wire is pinned by **fixed
registration-event vectors**: every vector is a fully valid NIP-01
event (id = sha256 of the canonical serialization, sig = schnorr over
the id) signed by one fixed throwaway round-key secret (it controls no
funds), differing from the base vector by exactly ONE shuffle-layer
rule:

- `BASE` — all rules pass (protocol tag + tier denom + network tag)
- `WRONG_SHUFFLE_TAG` — a foreign protocol tag
- `NON_TIER_DENOM` — a denomination outside the five tiers
- `MISSING_DENOM` — no denomination tag
- `MISSING_NETWORK` / `MALFORMED_NETWORK` — the wire v0.6 network rule
- `WRONG_KIND` — a non-20010 kind
- `MISMATCHED_ROUND_KEY` — the content's roundKey claims the input key
  (a valid key, but not the signer's; its x-only does not match the
  event pubkey)

## The regen tool

`regen-shuffle-relay-vectors.mjs` in this directory is the **canonical
reference copy** (owner order 2026-12-04; byte-identical to the sidecoin
monorepo copy at `packages/shared/scripts/`). The tool is
self-contained: it derives the fixed round key, signs every vector,
self-checks each signature, and prints the constants.

**Run AFTER any wire change to kind-20010 events:**

```
cd packages/shared && node scripts/regen-shuffle-relay-vectors.mjs
```

then paste the printed constants into the test file
(`src/__tests__/shuffle-relay.test.ts` in the sidecoin monorepo). The
vectors are self-verifying: the test suite's `nostrEventId` /
`verifyNostrEvent` oracles recompute everything from the shared module,
so a bad paste fails CI.

The tool's dependencies (`@noble/curves`, `@noble/hashes`) resolve
inside the sidecoin monorepo; when the shuffle protocol's canonical TS
home moves, the tool's execution home moves with it, and this copy must
stay byte-identical to it.

## The sync rule

As with the eCashFusion parity vectors (see the
[ecash-fusion conformance README](../eip-1337.md#test-vectors)): no
wire change without regenerating the vectors and landing the suites in
the same change. The spec text (EIP-1337 §4) and the consumer
implementations move together.
