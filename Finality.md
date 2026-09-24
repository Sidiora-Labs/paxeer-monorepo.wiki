# Finality

This page covers the finality levels of an activity executed in the LayerX kernel and how its checkpoint settles on the Paxeer X chain.

Finality is a property of checkpoints. Activities produce receipts, receipts are sealed into batches, a checkpoint covers batches, and the checkpoint settles on the Paxeer X chain.

## The five levels

| Level | Name | Reached when | A holder may rely on |
| --- | --- | --- | --- |
| L0 | accepted | The sequencer admitted it | Nothing; a courtesy acknowledgement |
| L1 | sealed | Inside a signed, fsynced batch | Ordering is fixed and the sequencer is cryptographically accountable |
| L2 | distributed | The DA object is held by `T` guarantors | Anyone can replay and reproduce it; it survives sequencer loss |
| L3 | attested | `T` guarantor signatures exist | Bonded capital stands behind the state root |
| L4 | settled | Certificate accepted on the Paxeer X chain and the challenge window elapsed | Withdrawals and exits against this root are payable |

Clients must be told the level of every receipt. Anything at or below L1 is revocable by sequencer loss; nothing at L2 or above is. `PARAM_CHALLENGE_WINDOW_MS` separates L3 from L4. `N` is the number of active, fully bonded guarantors and `T` the threshold: `T >= floor(2N/3) + 1`, `T >= 3`, `N >= 4`.

## Public commitment names

The gateway's three commitment names are evidence requirements, not progress labels, and none replaces the L0 to L4 lifecycle.

| Name | Evidence |
| --- | --- |
| `executed` | A verified canonical receipt |
| `batched` | `executed`, plus the authenticated receipt proof whose `canonical_value` equals the receipt |
| `finalised` | `batched`, plus the latest finalised checkpoint evidence whose `canonical_header` equals the proof's signed batch header |

The gateway never converts a stronger request into a weaker success. The wire spelling is `finalised`; `ack`, `accepted` and `finalized` are invalid (`-32602`).

## Settlement on the Paxeer X chain

1. The sequencer seals each batch into a signed header that commits to its state and Merkle roots.
2. Each guarantor replays every transition from `previous_state_root`, recomputes every root without trusting the sequencer, and holds the DA object before it signs. A guarantor whose replay disagrees refuses to sign and publishes its own root.
3. `layerx-guarantor` submits the certificate to `layerxAnchor` (`0x1014`) with `submitCheckpoint`.
4. The chain verifies only hashes, signatures, counters and Merkle paths: `checkpoint_id` recomputes, the number is head plus one, the start root equals the stored end root, the epoch matches the sequencer registry, and at least `T` active members signed. It never parses an activity, receipt, order, agreement or transfer.
5. A withdrawal is a `402LXP` transfer to `system:paxeer-withdrawals`. It is payable only after a finalised checkpoint covers it, and at most once, by consuming a unique nullifier. Payouts are held while the challenge window is open; a successful fraud, availability or equivocation challenge cancels them and slashes the attesting guarantors.

## Limits

- An attestation is a bonded assertion, not a proof: if more than `N - T` guarantors collude with the sequencer, an invalid state root can settle.
- Finality does not guarantee censorship resistance, the truth of inputs or liveness.
- There is no fork-choice rule; ambiguity halts the chain. Sequencer equivocation stops attestation, and guarantor equivocation is slashable.
- After sequencer loss (no batch within `PARAM_LIVENESS_TIMEOUT_MS`, proven equivocation or a governance halt), the chain resumes from the highest batch at L2 or above. Later batches are discarded and their L1 receipts are void. A governance-selected successor replays from the last L4 checkpoint and must reproduce every root.
- If no successor is registered within `PARAM_EXIT_INACTIVITY_MS` of the last settled checkpoint, the Paxeer X chain enters emergency-exit mode: agents withdraw against the last settled `end_state_root` with balance proofs, and no sequencer is needed.

Sources: [checkpointing](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/spec/layerx-protocol/docs/checkpointing.md), [commitment levels](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/docs/wiki/CommitmentLevels.md). See also [[Protocol]], [[Modules]] and [[Security]].
