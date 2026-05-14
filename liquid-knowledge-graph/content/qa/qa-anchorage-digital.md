---
title: "Q&A Source — Anchorage Digital Custody Questionnaire"
tags: [qa, source, anchorage, custody]
source_documents: [Native_Asset_Technical_Questionnaire_-_Liquid_Final__OUTBOUND_4_30_26_.pdf]
date_created: 2026-05-14
---

# Anchorage Digital — Native Asset Preliminary Custody Questionnaire

Source document for technical integration assessment with Anchorage Digital custody.

## Scope

Covers custody integration topics including protocol architecture, transaction construction and signing, cryptographic primitives, address generation, replay protection, confidential transactions, fees, peg-in/peg-out, node operations, governance, and regulatory status.

## Key Integration Gotchas Highlighted

1. CT amounts are opaque — no plain value field, only commitments
2. Fees are explicit unblinded outputs (not implicit)
3. Peg-in requires 102 Bitcoin confirmations (~17 hours)
4. No partial execution — transactions are atomic
5. Asset labels are node-local only; canonical ID is 32-byte hex
6. `blindrawtransaction` must be called explicitly for raw CT transactions

## Related

- [[qa-kraken-integration]]
- [[qa-coinbase-listing]]
- [[liquid-network-overview]]
