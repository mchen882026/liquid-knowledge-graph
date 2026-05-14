---
title: "Transaction Finality (Liquid)"
tags: [concept, finality, consensus, settlement]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Transaction Finality

Transaction finality on the [[liquid-network-overview]] is **deterministic**, not probabilistic.

## Finality Model

- **Block time**: ~1 minute
- **Final after**: 2 confirmations (~2 minutes)
- **No chain reorganization risk**: Unlike PoW systems, once a block is signed by 11/15 [[functionary-operators]] and added to the chain, it is final
- **Atomic execution**: Transactions either fully confirm or are rejected — no partially executed states (unlike EVM)

## Comparison

| Property | Liquid | Bitcoin | Ethereum |
|---|---|---|---|
| Finality type | Deterministic | Probabilistic | Probabilistic* |
| Time to finality | ~2 min | ~60 min (6 conf) | ~15 min |
| Reorg risk | None | Yes | Yes |

*Ethereum has moved toward faster finality with Casper but still has probabilistic elements.

## Related

- [[federated-consensus]]
- [[functionary-operators]]
- [[liquid-network-overview]]
- [[transaction-construction-liquid]]
