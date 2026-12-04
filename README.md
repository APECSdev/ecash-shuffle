# eCash Shuffle

eCash Improvement Proposals (EIPs) for the eCash Shuffle protocol — the
tier-floored CoinShuffle CoinJoin for eCash (ECX), over Nostr relays.

Mix ECX with strangers on a transparent chain. Fixed-denomination
CoinJoin rounds with no coordinator to trust and no custodian to rob you
— the CoinShuffle protocol, deployed on Bitcoin Cash as CashShuffle,
adapted for eCash and moved onto Nostr relays. Players keep custody of
their keys the whole time: nothing is signed until every player has
independently verified the assembled transaction.

| EIP | Title | Status |
| --- | --- | --- |
| [EIP-1337](eip-1337.md) | eCash Shuffle: CoinShuffle for eCash over Nostr | Draft |

**Numbering.** 1337 is the placeholder for a proposal awaiting number
assignment by the EIP editor (the BIP process convention for unnumbered
proposals). **EIP-1 is reserved** for the future EIP process document
("EIP Purpose and Guidelines").

## Live resources

- **This repository (EIP-1337) is the canonical full specification.**
- **Non-technical overview:** <https://sidecoin.app/shuffle>
- **Reference implementations:**
  - Protocol core (TypeScript, shipped):
    [`packages/shared/src/shuffle/`](https://github.com/APECSdev/sidecoin)
    in the sidecoin monorepo — the six-phase state machine, packet
    signatures, the onion, deterministic pool assembly, the
    multi-party transaction builder, the N−1 blame machinery, the
    relay wire layer, and the client-side pool coordinator
  - The liquidity player (an ordinary always-on participant keeping
    tier pools formable): [`apps/liquidity/`](https://github.com/APECSdev/sidecoin)
    in the sidecoin monorepo
- **Companion protocol:** [eCashFusion](https://github.com/APECSdev/ecash-fusion)
  — the variable-amount CoinJoin that dissolves the residue equal-amount
  shuffling cannot absorb
- **Research pages:** <https://hushyourmoney.com/ecash-shuffle> (the
  Hush Your Money technical reference)

Discussion: [open an issue](https://github.com/APECSdev/ecash-shuffle/issues).
This is a draft. Rip it apart.

## License

BSD-2-Clause — see [EIP-1337](eip-1337.md#copyright).
