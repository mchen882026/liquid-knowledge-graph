---
title: "Peg-In / Peg-Out Mechanism"
tags: [concept, bridge, peg-in, peg-out, lbtc]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Peg-In / Peg-Out Mechanism

The peg mechanism is how bitcoin moves (bridges) between the Bitcoin mainchain and the [[liquid-network-overview]]. It is the sole issuance/redemption mechanism for [[lbtc-liquid-bitcoin]].

## Peg-In (BTC → LBTC)

1. User deposits BTC on Bitcoin mainchain to the federation's multi-signature peg address
2. Wait for **102 Bitcoin confirmations** (~17 hours)
3. User claims the equivalent amount of LBTC on Liquid
4. The Liquid claim transaction includes a reference to the exact Bitcoin transaction, making the cross-chain transfer auditable

## Peg-Out (LBTC → BTC)

1. User initiates a peg-out on Liquid
2. LBTC is burned on Liquid
3. Corresponding BTC is released on Bitcoin mainchain by the federation

## Security Model

- Federation peg wallet secured by **11-of-15 multisig** from [[functionary-operators]]
- Proof of reserves is publicly auditable by anyone running a Liquid node
- Federation peg wallet publicly observable on Bitcoin blockchain
- Audit page: https://liquid.network/audit/pegs/1
- Federation wallet addresses: https://liquid.network/audit/wallet/addresses

## Integration Considerations

- **102-confirmation requirement** (~17 hours) is a significant delay for institutional onboarding
- Permissionless on-chain process — no KYC required at the protocol level
- Alternative access: atomic swaps via Boltz, Changelly, SideShift, SideSwap

## Q1 2026 Peg Activity

- 14,063 peg-ins totaling 1,252 BTC
- 1,201 peg-outs totaling 1,144 BTC
- Net inflow: +108 BTC

## Example Transactions

- Peg-in claim: https://liquid.network/tx/014f98938775ad84efc5e134e47795d190e123a93202f65193be9dcb968899d3
- Corresponding BTC tx: https://mempool.space/tx/9dc86842e89e04f22c4774ed8067179524a71be28e7ef4cd7ddcf82d143c9e16
- Peg-out: https://liquid.network/tx/f78b864fad7e83d29b16aa0670466a85dcef9d0521d6cbaf99209706c1bfd404

## Related

- [[lbtc-liquid-bitcoin]]
- [[federated-consensus]]
- [[functionary-operators]]
- [[liquid-federation]]
