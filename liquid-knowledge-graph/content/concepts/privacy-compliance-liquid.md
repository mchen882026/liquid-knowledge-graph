---
title: "Privacy & Compliance (Liquid)"
tags: [concept, compliance, privacy, auditing]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Privacy & Compliance

The [[liquid-network-overview]] balances privacy through [[confidential-transactions]] with compliance capabilities for regulated use cases.

## Privacy Layer

- Amounts and asset types hidden by default via CT
- Transaction graph, inputs/outputs, and fees remain publicly visible
- Addresses are pseudonymous (same as Bitcoin)
- Not designed for untraceable payments — every transaction is on the public blockchain

## Compliance Mechanisms

### Selective Disclosure (Standard Assets)
- Sender or receiver can share blinding keys (viewer keys) with auditors
- Proves details of specific outputs without exposing the full transaction graph

### Issuer Visibility (AMP Assets)
- [[amp-asset-management-platform]] gives issuers a **master viewer key**
- Full visibility of all AMP transfers including UTXO data and outputs
- Issuer can share unblinded block explorer links with auditors or third parties
- For standard Liquid assets, only the user can share unblinding data; for AMP assets, the issuer can also do so

### Chain Analysis
- KYT provider **Lukka** provides risk scoring, monitoring, and compliance tooling for regulated businesses on Liquid

## Unblinded Explorer Links

Block explorers support `#blinded=` URL parameters for sharing unblinded transaction views.

## Related

- [[confidential-transactions]]
- [[amp-asset-management-platform]]
- [[lbtc-regulatory-status]]
- [[kyc-aml-liquid]]
