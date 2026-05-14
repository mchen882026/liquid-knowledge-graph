---
title: "Q&A Source — Kraken Blockchain Integration Questionnaire"
tags: [qa, source, kraken, exchange-integration]
source_documents: [Kraken_Native_Asset_Technical_Questionnaire_-_Liquid_v1_2.docx]
date_created: 2026-05-14
---

# Kraken — Blockchain Integration Questionnaire

Source document for classifying Liquid into Kraken's blockchain integration model. Structured around chain classification, native asset/fee model, node/ecosystem, operational considerations, and custody/signing.

## Key Technical Details for Exchange Integration

- Min fee floor: 0.1 sat/vbyte
- Block weight: 4MB with 1-minute block times
- Max ~10 TPS at full capacity; currently ~0.2 TPS average
- Full sync: under 5 hours from local peer
- Docker: blockstream/elementsd:latest
- CT optional: explicit (unblinded) transactions are possible
- Lukka provides KYT compliance tooling
- Mempool expiry: 336 hours default

## Related

- [[qa-anchorage-digital]]
- [[qa-coinbase-listing]]
- [[liquid-network-overview]]
