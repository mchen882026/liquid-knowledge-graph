---
title: "Transaction Serialization (Liquid)"
tags: [concept, serialization, pset, binary-format]
source_documents: [Anchorage Questionnaire]
date_created: 2026-05-14
---

# Transaction Serialization

The [[liquid-network-overview]] uses two serialization formats at different stages.

## Construction Phase: PSET
**Partially Signed Elements Transaction** — used during the signing and construction phase. Compatible with the [[liquid-wallet-kit]] and [[amp2-pset-lifecycle]] workflows.

## Broadcast Phase: Elements Binary
Bitcoin-derived binary serialization: little-endian, length-prefixed. **Not RLP or JSON.**

## Related

- [[transaction-construction-liquid]]
- [[cryptographic-primitives-liquid]]
- [[liquid-wallet-kit]]
