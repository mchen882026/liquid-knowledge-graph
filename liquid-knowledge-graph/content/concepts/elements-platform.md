---
title: "Elements Platform"
tags: [concept, elements, open-source, bitcoin-fork]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire]
date_created: 2026-05-14
---

# Elements Platform

Elements is the open-source platform on which the [[liquid-network-overview]] is built. It is a direct codebase fork of Bitcoin Core, sharing >80% of Bitcoin's code while adding features specific to confidential settlement and asset issuance.

## Key Extensions Beyond Bitcoin

- [[confidential-transactions]] (Pedersen Commitments, Bulletproofs, surjection proofs)
- [[issued-assets-liquid]] at the protocol level
- [[federated-consensus]] (Proof of Authority block signing via two-way peg)
- Additional opcodes
- [[simplicity-smart-contracts]] language
- DynaFed (dynamic federation management)

## Node Software

- **Daemon**: `elementsd` — full node
- **CLI**: `elements-cli` — command-line RPC interface
- **GUI**: `elements-qt` — GUI wallet and node application
- **License**: MIT open-source
- **Repo**: https://github.com/ElementsProject/elements

## Deployment

- Supports Linux, macOS, Windows, BSD
- Docker images available: `blockstream/elementsd:latest`
- Can run on lightweight hardware (e.g., 8GB Raspberry Pi)
- Full archival node: 50–80 GB, growing ~5–10 GB/year
- Pruned mode supported (`prune=1` for manual, `prune>550` for automatic)
- `txindex=1` required for historical transaction lookups
- Full sync from local peer: under 5 hours

## Local Development

Elements supports `elementsregtest` mode (similar to Bitcoin regtest) for local testing and development — generate blocks, issue assets, and send funds without risk to real funds.

## Related

- [[liquid-network-overview]]
- [[rpc-commands-liquid]]
- [[elements-node-operations]]
- [[simplicity-smart-contracts]]
