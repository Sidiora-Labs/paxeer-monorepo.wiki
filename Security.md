# Security

**Bonded replay, then Paxeer custody.** A batch is not "proven valid." A threshold of bonded guarantors re-runs it and puts money behind the claim.

Site: [Security model](https://layerx.paxeer.app) · Normative: [Threat model](https://github.com/Sidiora-Labs/LayerX-Protocol/blob/main/spec/layerx-protocol/docs/threat-model.md) (`LXP1`)

Report a suspected vulnerability through GitHub **private** vulnerability reporting — see the repo [`SECURITY.md`](https://github.com/Sidiora-Labs/LayerX-Protocol/blob/main/SECURITY.md). Do not open a public issue.

[[Home]] · [[Finality]] · [[Status]]

---

## What the protocol protects

| | |
| --- | --- |
| **Value** | Custody on Paxeer; LayerX balances only move through `402LXP` |
| **History** | One append-only activity log; indexes are disposable |
| **Authority** | Keys, session keys, grants, revocations — live state, not HTTP middleware |
| **Replay** | Honest nodes on the same history compute the same state roots |
| **Exit** | Emergency withdrawal against the last finalized checkpoint, without a live sequencer |

Full asset list and attack catalogue: threat model §§1–4.

---

## Guarantors

Independent operators download the complete batch, verify every signature, replay every transition, recompute the roots, and sign only on byte-identical results.

They can **attest or withhold**. They cannot rewrite state.

A checkpoint accepted on Paxeer means: *a bonded quorum claims to have replayed this batch and stored its data.* That is an **economic attestation**, not a validity proof. If a threshold colludes — or they all run the same buggy binary — an invalid root can be finalized. The answer is bonds, slashing, a challenge window, and the right to exit — not a slogan that the math "proved" the batch.

Walk the ladder on [[Finality]] (L0 → L4).

---

## What stands behind a batch

| Control | Role |
| --- | --- |
| **Bonds** | Slashable stake sized against value that can move in one challenge window |
| **Challenge window** | Anyone may submit a re-execution disagreement before withdrawals finalize |
| **Withdrawal limits** | Caps how fast value can leave if a quorum is wrong |
| **Data availability** | Guarantors attest they hold the batch and must serve it |
| **Emergency exit** | Last finalized checkpoint + membership proof + nullifier. No sequencer required |

The sequencer is trusted for **liveness and short-horizon order**, not for validity. A lying sequencer produces a batch no guarantor attests. Equivocation is slashable on Paxeer.

---

## Who is trusted for what

| Actor | Trusted for | Not trusted for |
| --- | --- | --- |
| **Agent** | Its own keys and counterparties | Encoding, sequences, asserted balances |
| **Sequencer** | Order, batches, timestamps in bounds | Validity, minting, forging receipts |
| **Guarantor** | Independent full replay and DA | Individual honesty or liveness |
| **Service (402)** | Its own price and delivery claim | Debiting anyone without a live grant |
| **Paxeer contracts** | Custody, checkpoints, slashing, exits | LayerX business logic |

---

## Report a vulnerability

Use the repository **Security** tab (private advisory). Include commit, component, reproduction, violated invariant, and whether sequencer / guarantor / governance / custody privilege is required.

No public issue, no probing infrastructure you do not own. Policy: [`SECURITY.md`](https://github.com/Sidiora-Labs/LayerX-Protocol/blob/main/SECURITY.md).

Fees that pay sequencers, guarantors, and the insurance fund: [[Fees]].
