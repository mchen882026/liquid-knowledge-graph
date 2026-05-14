---
title: "Liquid Wallet Kit (LWK)"
tags: [product, sdk, wallet, developer-tools]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Liquid Wallet Kit (LWK)

LWK is the official cross-platform wallet library and SDK for integrating with the [[liquid-network-overview]]. It handles transaction construction, signing, and wallet management.

## Core Workflow

1. **Signer** → manages keys (software or Jade hardware wallet)
2. **Wollet** → watch-only wallet with CT descriptor
3. **Client** → blockchain sync (via [[esplora-api]] or Electrum server)
4. **TxBuilder** → construct transaction (address/amount/asset)
5. **PSET** → `finish()` produces unsigned PSET → sign → `finalize()` → broadcast

## Capabilities

- Software signers and Jade hardware wallet signers
- Offline signing via PSET workflows
- BIP32 HD derivation with `--kind bip84`
- CT descriptor support (ELIP151, SLIP77)
- Go bindings available
- Docker support

## Links

- GitHub: https://github.com/Blockstream/lwk
- Documentation: https://blockstream.github.io/lwk/book/intro.html
- Developer guide: https://docs.liquid.net/docs/lwk-overview-and-examples

## Related

- [[transaction-construction-liquid]]
- [[elements-platform]]
- [[confidential-transactions]]
- [[address-generation-liquid]]
- [[esplora-api]]
