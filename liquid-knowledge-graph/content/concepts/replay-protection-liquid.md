---
title: "Replay Protection (Liquid)"
tags: [concept, security, replay-protection, utxo]
source_documents: [Anchorage Questionnaire]
date_created: 2026-05-14
---

# Replay Protection

The [[liquid-network-overview]] prevents transaction replay through two mechanisms:

## 1. UTXO Model (same as Bitcoin)
Each input explicitly references a prior unspent output (txid + vout). Once spent, that UTXO is gone and cannot be reused in another transaction.

## 2. Separate Genesis Block
Liquid has its own genesis block, making Liquid transactions **structurally invalid on Bitcoin mainnet** and vice versa. This provides cross-chain replay protection without requiring additional fields.

## Related

- [[utxo-model-liquid]]
- [[liquid-network-overview]]
- [[transaction-construction-liquid]]
