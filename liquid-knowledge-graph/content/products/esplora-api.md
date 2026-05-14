---
title: "Esplora API"
tags: [product, api, block-explorer, developer-tools]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire]
date_created: 2026-05-14
---

# Esplora API

Esplora is the block explorer API used for programmatic access to [[liquid-network-overview]] blockchain data. It is used by [[liquid-wallet-kit]] for blockchain sync and transaction broadcasting.

## Endpoints

- https://blockstream.info/liquid/ (Blockstream-operated)
- https://liquid.network (Mempool Open Source Project-operated)
- REST API: https://blockstream.info/explorer-api

## Capabilities

- Transaction status polling
- Address-level deposit history
- Full transaction details with inputs and outputs
- LBTC reserve/audit status
- Supports unblinded transaction views via URL parameters

## Usage in LWK

LWK uses `EsploraClient` for:
- Blockchain sync
- Transaction broadcast (`EsploraClient::broadcast()`)
- Alternative: Electrum server sync also supported

## Related

- [[liquid-wallet-kit]]
- [[rpc-commands-liquid]]
- [[elements-node-operations]]
