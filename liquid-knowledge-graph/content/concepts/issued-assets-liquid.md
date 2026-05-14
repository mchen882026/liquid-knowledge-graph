---
title: "Issued Assets (Liquid)"
tags: [concept, issued-assets, tokenization, native-issuance]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Issued Assets

The [[liquid-network-overview]] supports native asset issuance at the protocol level — not via smart contracts or token standards like ERC-20. Assets are first-class citizens that inherit the same core transaction framework as [[lbtc-liquid-bitcoin]], including [[confidential-transactions]].

## Issuance Model

- Assets issued natively at the protocol level
- Blockchain records the **asset ID** (32-byte hex identifier)
- External [[liquid-asset-registry]] supplies readable metadata (ticker, logo, domain verification)
- Issuers may create a **[[reissuance-tokens]]** at genesis for future supply expansion

## Two Issuance Paths

1. **Standard Liquid Assets**: Move permissionlessly over the network using CT. No policy restrictions.
2. **[[amp-asset-management-platform]] Assets**: Also settle natively on Liquid but governed by AMP's 2-of-2 multisig and HSM-enforced policy layer for regulated use cases.

## Asset Types in Production

- Stablecoins (e.g., USDT on Liquid)
- Tokenized securities and bonds
- Tokenized promissory notes
- Tokenized T-bills
- Real-world assets (RWAs)
- Fungible tokens and unique/limited-supply assets

## Key Advantage

Issuance, transfers, and confidentiality are built into the base protocol rather than layered externally — providing high-assurance security inherited from the Bitcoin-derived codebase.

## Related

- [[liquid-network-overview]]
- [[amp-asset-management-platform]]
- [[liquid-asset-registry]]
- [[reissuance-tokens]]
- [[confidential-transactions]]
