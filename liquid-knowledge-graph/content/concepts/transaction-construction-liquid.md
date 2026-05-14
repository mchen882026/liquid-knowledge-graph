---
title: "Transaction Construction (Liquid)"
tags: [concept, transactions, lwk, pset]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire]
date_created: 2026-05-14
---

# Transaction Construction

The [[liquid-network-overview]] supports two transaction construction flows depending on asset type.

## Standard Liquid Transactions (via [[liquid-wallet-kit]])

1. Create a **Signer**
2. Create a **Wollet** (watch-only wallet with CT descriptor)
3. Sync with blockchain via a **Client**
4. Build with **TxBuilder** specifying address/amount/asset
5. `finish()` produces a **PSET**
6. Signer signs the PSET
7. `Wollet::finalize()` extracts the raw transaction
8. Broadcast via `EsploraClient::broadcast()`

## AMP Transactions

For [[amp-asset-management-platform]] assets, see the [[amp2-pset-lifecycle]] for the 5-step PSET flow. For legacy AMP (v1), distributions use a Python client (`blockstream-amp-confirm.py`) with issuer Elements node data plus AMP API data.

## Offline Signing

Supported via PSET workflows — a transaction can be created unsigned, signed locally/offline, then finalized and broadcast later by an online system.

## Transaction Validity

No protocol-level expiry. A signed transaction can be broadcast any time as long as referenced UTXOs remain unspent and any timelocks are satisfied. Mempool retention default: 336 hours (`mempoolexpiry` in `liquid.conf`).

## Important Notes

- `blindrawtransaction` must be called explicitly when constructing raw CT transactions
- Fees are explicit unblinded outputs (not implicit like Bitcoin)
- Transactions are atomic — fully confirm or are rejected, no partial execution

## Related

- [[liquid-wallet-kit]]
- [[amp2-pset-lifecycle]]
- [[confidential-transactions]]
- [[transaction-serialization-liquid]]
- [[transaction-fees-liquid]]
