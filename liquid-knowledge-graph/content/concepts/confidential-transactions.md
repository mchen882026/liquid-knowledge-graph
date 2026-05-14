---
title: "Confidential Transactions"
tags: [concept, privacy, cryptography, confidential-transactions]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Confidential Transactions (CT)

Confidential Transactions are a core privacy feature of the [[liquid-network-overview]], enabled by default for all transactions. CT hides transaction amounts and asset types from third parties while keeping the transaction graph, inputs/outputs, and fees publicly visible.

## How CT Works

- **Pedersen Commitments**: Hide transaction amounts
- **Bulletproofs**: Provide range proofs (proving amounts are positive without revealing them)
- **Ring signature-based surjection proofs**: Hide asset types (asset proofs)
- All implemented in the open-source `secp256k1-zkp` library (C)

## Key Characteristics

- **On by default**: All Liquid addresses are confidential by default
- **Not anonymity**: Transactions are recorded on the public blockchain; addresses are pseudonymous (same as Bitcoin)
- **Opt-out possible**: Users can send to unconfidential addresses, but CT is strongly recommended
- **Selective disclosure**: Recipients can share blinding/unblinding data with auditors to prove details of specific outputs without exposing the full transaction graph
- **Transaction size impact**: CT transactions are ~10x larger than standard Bitcoin transactions

## Transaction Output Fields (CT-specific)

Instead of a plain `value` field, CT outputs contain:
- `value-minimum` / `value-maximum`
- `valuecommitment` (Pedersen commitment)
- Asset commitment (hiding asset type)
- Bulletproof range proof
- Asset surjection proof
- Blinding factor
- ECDH nonce (communicates blinding key to recipient)

## Auditing & Compliance

- Blinding keys (viewer keys) allow selective unblinding by sender or receiver
- For [[amp-asset-management-platform]] assets, the issuer has a **master viewer key** enabling full visibility of all AMP transfers
- Block explorers support unblinded links using `#blinded=` URL parameters
- KYT provider Lukka provides risk scoring and compliance tooling for Liquid

## Integration Gotcha

`blindrawtransaction` must be called explicitly when constructing raw CT transactions, or outputs will be unblinded by default. Tooling must handle the explicit fee output correctly (fees are named unblinded outputs, unlike Bitcoin's implicit fees).

## Related

- [[cryptographic-primitives-liquid]]
- [[liquid-network-overview]]
- [[amp-asset-management-platform]]
- [[privacy-compliance-liquid]]
- [[transaction-construction-liquid]]
