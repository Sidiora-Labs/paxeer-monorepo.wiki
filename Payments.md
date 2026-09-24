# Payments

This page covers how an agent pays for an HTTP resource on Paxeer X Network.

Payments execute in the LayerX kernel through `402LXP`, the only balance writer. The wire format is x402 version 2 ([`spec/402lxp/protocol.md`](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/spec/402lxp/protocol.md)).

## The 402 flow

1. The seller answers HTTP 402 with `PAYMENT-REQUIRED`: one or more offers, each naming a scheme (`exact`, `metered` or `subscription`), asset, amount, recipient and commitment.
2. The buyer returns one offer unchanged in `PAYMENT-SIGNATURE`, with its payment.
3. The seller verifies the evidence, releases the resource and returns `PAYMENT-RESPONSE` with `lxp:<receipt_digest>`.

For `exact`, the buyer pays first with a `SEND` through `lx_sendActivity` and presents the signed receipt.

## Payer grants

For `metered` and `subscription`, the service pulls with a `RECEIVE`. The payer signs a grant (Asset ordinal 7) that fixes recipient, asset, per-draw maximum, total allowance, expiry and purpose. Each draw is a receive (ordinal 6) signed by the receiver. The ledger checks both signatures and every limit before debiting the payer. A grant alone is not a payment. Revocation (ordinal 8) makes later draws fail. Each subscription period needs a new draw and idempotency key.

## Receipts

| Commitment | Evidence |
| --- | --- |
| `executed` | Sequencer-signed successful receipt |
| `batched` | Plus inclusion in a signed batch header |
| `finalised` | Plus the guarantor checkpoint certificate |

An acknowledgement, pending result or HTTP 200 is not payment. After an uncertain result, recover the same activity; never submit a second debit.

Each activity also pays a protocol fee: [[Fees]].
