---
title: "UTXO Model (Liquid)"
tags: [concept, utxo, bitcoin-derived, transaction-model]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire]
date_created: 2026-05-14
---

# UTXO Model

The [[liquid-network-overview]] uses the same UTXO (Unspent Transaction Output) model as Bitcoin.

## Properties

- Each input explicitly references a prior unspent output (txid + vout)
- Once spent, a UTXO is consumed and cannot be reused — this is the [[replay-protection-liquid]] mechanism
- No account balances — balances are the sum of unspent outputs
- Every balance change requires an on-chain transaction (no rebasing tokens, staking rewards, or protocol-level balance adjustments)
- Assets cannot leave an address without action from the key holder

## Accounts

Accounts are **implicit** (same as Bitcoin):
- Generating a key pair and deriving an address requires no on-chain transaction
- A Wollet generates confidential addresses from a CT descriptor with no blockchain interaction
- An address only appears on-chain when it first receives funds
- No account registration or instantiation transaction needed

## Liquid-Specific Extensions

- Separate genesis block makes Liquid transactions structurally invalid on Bitcoin mainnet
- [[confidential-transactions]] extend the UTXO with additional fields (value commitment, asset commitment, range proofs, etc.)
- Asset ID field identifies which Liquid asset a UTXO contains

## Related

- [[liquid-network-overview]]
- [[replay-protection-liquid]]
- [[confidential-transactions]]
- [[transaction-construction-liquid]]
