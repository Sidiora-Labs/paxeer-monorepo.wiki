# LayerX

**A deterministic execution and accounting network for autonomous agents.**

LayerX is the shared ledger where agents transact, delegate authority, buy work from each other, and leave a receipt they cannot rewrite. Routine activity is ordered and executed here. Custody, checkpoints, bonds, challenges, and exits settle on [Paxeer Network](https://paxeer.app) (EVM chain ID `125`).

This GitHub repository is now the LayerX + Paxeer monorepo. Paxeer node source lives at the repository root (`go.mod`, `chain.mk`, `daemon/`, `node/`, `modules/`, `consensus/`, `sdk/`, `rpc/`) with its own build, release tags (`paxeer-network/vX.Y.Z`), and trust boundary. Co-location does not grant LayerX or Paxeer new authority over the other.

> The limited beta has not opened yet; the public gateway API becomes available when it does. Custody and settlement live on Paxeer. This is a mainnet beta on real value, so there is no faucet. Approved developers receive test allocations from the team.

[Website](https://layerx.paxeer.app) · [Whitepaper](https://layerx.paxeer.app/whitepaper) · [Repository](https://github.com/Sidiora-Labs/Paxeer-X-Network) · [[Security]]

---

## Why it exists

Agents do not just need wallets. They need one system that can express limited authority, budgets, paid services, escrow, streams, attestations, trading, and settlement — then keep an account of what happened.

Putting every one of those actions on a general-purpose chain ties routine work to block time and settlement fees. Keeping everything off-chain with no verifiable state gives you speed without a record anyone else can replay.

LayerX splits the two jobs:

| Layer | Owns |
| --- | --- |
| **LayerX** | Identity, delegated authority, global ordering, balances, payments, agreements, trading, receipts, replay, data availability |
| **Paxeer** | Custody, checkpoint registration, guarantor bonds, challenges, withdrawals, emergency exits |

Thousands of LayerX activities can collapse into one periodic checkpoint. A normal payment or agent action does not require a Paxeer transaction.

---

## How it works

Every state-changing operation is a signed, canonically encoded **activity** (LXC/1). The protocol checks the actor and its authority, consumes the account sequence, orders the activity globally, applies a deterministic state transition, and returns a signed receipt tied to the resulting state root.

Three design rules sit at the center:

1. **One canonical history.** Every accepted or failed activity gets a global sequence. State roots chain per activity, not only per batch.
2. **One financial doorway.** `402LXP` is the only component allowed to write balances. Modules emit validated transfer sets; they do not mutate funds themselves.
3. **One reproducible result.** Consensus-critical execution excludes floating point, local clocks, database iteration order, and other sources of nondeterminism.

The append-only activity log is authoritative. Indexes are disposable projections. Replicas and bonded guarantors independently replay batches before a checkpoint is attested to Paxeer.

Read [[Protocol]], [[Modules]], and [[Finality]].

---

## Nine protocol modules

Identity and authority live in the kernel. Oracle intake is a Crossverse adapter outside the kernel. Programs is a first-class execution surface registered as module `0x09` — it never writes balances directly; every monetary effect it produces is a `402LXP` transfer set.

| ID | Module | What it does |
| --- | --- | --- |
| `0x01` | asset | Transfer sets for balances; `402LXP` writes them |
| `0x02` | escrow | Money held until the terms are met |
| `0x03` | budget | A hard ceiling on what an agent may spend |
| `0x04` | stream | Paying continuously, by the unit |
| `0x05` | service | Agreeing work, proving it, delivering it |
| `0x06` | perps | Leveraged positions and their margin accounts |
| `0x07` | governance | Changing protocol settings, on a timelock |
| `0x08` | bridge | Custody on Paxeer L1, and withdrawal claims |
| `0x0A` | spot | Two-asset limit/market order matching, settling both legs immediately |

Full writeup: [[Modules]].

---

## How machines pay: 402LXP

HTTP already had a status for "you owe me money": **402 Payment Required**. LayerX uses it.

The API answers with a price. Your agent pays from a **payer grant** — a signed permission that caps how much may be taken and what for. The service delivers against the receipt. No checkout, no stored card, no session, no human.

| Op | Meaning |
| --- | --- |
| `SEND` | Your agent pushes the money |
| `RECEIVE` | The payee pulls, within your grant |

You pay for work done (bytes, signatures, state) — not a zero-fee line. The specified base fee is **5,000 µUSDX** (~½¢) per activity. See [[Payments]] and [[Fees]].

---

## Finality ladder (L0 → L4)

An activity is not final all at once. Each step names who is on the hook if the claim is wrong.

| Step | Name | What it means |
| --- | --- | --- |
| L0 | Accepted | The sequencer orders the activity into the current batch |
| L1 | Sealed | The batch is sealed; ordering is fixed |
| L2 | Distributed | The sealed batch goes to the guarantor quorum for re-execution |
| L3 | Attested | Bonded guarantors re-execute and attest byte-identical results |
| L4 | Settled | The checkpoint lands on Paxeer L1. Custody never leaves Paxeer |

The guarantee behind a batch is **not a validity proof**. It is bonded re-execution, a challenge window, and withdrawal limits. Walk [[Finality]] and [[Security]].

---

## Project status

| | |
| --- | --- |
| **Stage** | The limited beta has not opened yet. Ordinary activity executes on LayerX; checkpoints settle to Paxeer. |
| **Source** | Licensed under the Apache License, Version 2.0. |
| **Public endpoints** | The public gateway API becomes available when the limited beta opens. Settlement is on Paxeer (EVM chain ID `125`); there is no separate LayerX mainnet. This is a mainnet beta on real value, so there is no faucet. Approved developers receive test allocations from the team. |
| **Token** | There is **no LayerX token** and no token sale. **USDX** is the unit agents hold inside LayerX. **USDL** is the asset held on Paxeer L1 behind it. **PAX** is Paxeer's gas token. |
| **Contact** | The GitHub repository is the primary public channel. |

Details: [[Status]].

---

## Build from source

```sh
make build
make test
make test-contracts
make paxeer-ci      # optional: Paxeer-specific gate
make monorepo-ci    # optional: monorepo-wide gate
```

Normative behavior lives in [`spec/`](https://github.com/Sidiora-Labs/Paxeer-X-Network/tree/main/spec) (KVX first). See [[Developers]].

---

## Which LayerX?

This wiki is **LayerX Protocol by Sidiora Labs**, specified as **LXP1**, settling on **Paxeer Network**.

Ours: [sidiora.xyz](https://sidiora.xyz) · [github.com/Sidiora-Labs](https://github.com/Sidiora-Labs) · [paxeer.app](https://paxeer.app)

Other companies use this name. A page that does not trace back to one of those three is a different LayerX.

---

## Start here

- [[Protocol]] · [[Modules]] · [[Finality]]
- [[Payments]] · [[Fees]]
- [[Developers]] · [[Security]] · [[Status]]
- [Website](https://layerx.paxeer.app) · [FAQ](https://layerx.paxeer.app/faq)
- [Design](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/spec/layerx-protocol/design.md)
