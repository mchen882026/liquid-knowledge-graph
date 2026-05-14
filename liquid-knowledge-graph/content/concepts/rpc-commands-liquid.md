---
title: "RPC Commands (Liquid)"
tags: [concept, rpc, node-operations, developer-tools]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire]
date_created: 2026-05-14
---

# RPC Commands

The [[elements-platform]] node (`elementsd`) exposes Bitcoin-derived RPC commands for interacting with the [[liquid-network-overview]].

## Key Commands

### Transaction Queries
- `gettransaction <txid>` — wallet-level detail (confirmation count, block hash, block height)
- `getrawtransaction <txid> 1` — public view of a transaction (requires `-txindex` for historical lookups)

### Address/Balance Queries
- `listreceivedbyaddress` — deposit history per address
- `listsinceblock` — transactions since a given block

### Node Info
- Standard Bitcoin Core-derived RPC set

## Important Notes

- `getrawtransaction` requires `-txindex` enabled for historical (non-mempool) lookups
- For non-wallet addresses, [[esplora-api]] or Electrum server is the standard approach
- For [[amp-asset-management-platform]] assets, institutions often use AMP's API in addition to node queries (AMP provides privileged reporting view for confidential data)

## Related

- [[elements-node-operations]]
- [[elements-platform]]
- [[esplora-api]]
