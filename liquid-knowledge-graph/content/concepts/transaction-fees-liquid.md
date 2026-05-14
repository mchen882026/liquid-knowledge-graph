---
title: "Transaction Fees (Liquid)"
tags: [concept, fees, lbtc]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Transaction Fees

The [[liquid-network-overview]] does not use a gas model. Fees are paid exclusively in [[lbtc-liquid-bitcoin]].

## Fee Calculation

- **Formula**: fee rate (sats/vbyte) × transaction vsize
- **SegWit witness discount** applied
- **Minimum fee floor**: 0.1 sat/vbyte (node relay policy)
- **No gas estimation, no refunds**

## Key Differences from Bitcoin

- Fees are **explicit unblinded outputs** in the transaction, not implicit
- Fee output is denominated in LBTC's native asset ID so validators can verify it
- Tooling must handle the explicit fee output correctly

## Alternative Fee Assets

Currently fees can only be paid in LBTC. **ELIP 204** proposes enabling fees in other Liquid assets (e.g., USDT), pending review from the [[liquid-federation]]'s Technology Board.

## Fee Collection

[[functionary-operators]] collect fees in a fee wallet. This is not a material percentage of circulating LBTC supply.

## Related

- [[lbtc-liquid-bitcoin]]
- [[liquid-network-overview]]
- [[transaction-construction-liquid]]
- [[elip-process]]
