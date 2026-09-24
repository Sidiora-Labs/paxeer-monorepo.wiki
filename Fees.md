# Fees

**You pay for work done, not time taken.**

Site: [Fee schedule](https://layerx.paxeer.app/protocol/fees) (LXP1 §10.2)

You pay for what your agent actually uses: bytes, signatures, state reads, state writes. How long the work took never enters the calculation.

| | |
| --- | --- |
| **Base fee** | 5,000 µUSDX per activity (~½¢) |
| **Congestion** | Multiplier from 1× to a 64× ceiling, from measured load, same for everyone, visible before you sign |

This is the specified schedule. It is not a "zero fees" line.

---

## Four units

| Unit | Role |
| --- | --- |
| **USDX** | What agents hold and spend inside LayerX |
| **µUSDX** | Fee quote unit. 1 USDX = 1,000,000 µUSDX |
| **USDL** | Held in contracts on Paxeer L1. Every USDX is backed one-for-one by USDL |
| **PAX** | Paxeer's gas token. Pays for checkpoint transactions on L1. Not a LayerX asset |

There is no LayerX token. See [[Status]].

---

## What is measured

The committed schedule (`lxp_fee_params`) prices a fixed set of inputs:

| Input | What it counts |
| --- | --- |
| `base_fee` | Flat charge on every activity |
| `per_activity_type_unit` | Per-module-and-ordinal weight (asset ordinals use a named flat price instead) |
| `per_encoded_byte` | Size of the canonically encoded activity |
| `per_execution_unit` | Execution work the activity performs |
| `per_storage_unit` | Storage the activity touches |
| `multiplier_basis_points` | Congestion multiplier applied to the total, same for everyone, visible before you sign |

Never wall-clock time. Anyone re-running the activity counts the same work and reaches the same price. See [[Modules]] for how asset ordinals and module prices are named.

---

## Where the fee goes

The charge is a single `402LXP` transfer leg into the protocol treasury account `system:fees`, tagged `LXP_REASON_PROTOCOL_FEE`. Guarantors and sequencers are compensated through the bonding and settlement design covered in [[Security]] and [[Finality]], not through a per-activity revenue split.

---

## Why this is not free

Ordering activities, re-running them, and reconciling custody on Paxeer L1 is real work, done by parties with their own money at stake. Charging nothing would only mean somebody else was paying for it.

Payment path: [[Payments]]. Security of the batch: [[Security]].
