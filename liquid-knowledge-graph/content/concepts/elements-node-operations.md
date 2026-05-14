---
title: "Elements Node Operations"
tags: [concept, node, operations, infrastructure]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Elements Node Operations

Running a Liquid node on the [[elements-platform]].

## Hardware Requirements

- Lightweight: runs on 8GB Raspberry Pi (similar to Bitcoin)
- Storage: 50–80 GB for full archival node
- Growth rate: ~5–10 GB/year depending on transaction volume

## Configuration

| Setting | Default | Notes |
|---|---|---|
| `prune` | 0 (off) | Full chain retained by default |
| `txindex` | 0 (off) | Enable for historical transaction lookups |
| `mempoolexpiry` | 336 hours | Mempool retention policy |

- Pruning incompatible with `txindex` and `rescan`
- Reverting pruning requires re-downloading the blockchain

## Deployment

- **Docker**: `docker pull blockstream/elementsd:latest` (or `:23.3.3`)
- **OS Support**: Linux, macOS, Windows, BSD
- **No public IP ingress required**
- **No automatic update mechanism**: Node operators manually update; protocol upgrades coordinated via [[elip-process]]

## Block Properties

- Block weight limit: 4MB (same as Bitcoin)
- Block time: 1 minute (fixed)
- ~60 blocks/hour (10x Bitcoin)
- [[confidential-transactions]] are larger, so fewer fit per block

## Sync

- Full sync from local peer: under 5 hours
- ~3x more blocks than Bitcoin (due to 1-minute block times)
- Block headers larger than Bitcoin (DynaFed and block signature data)

## Local Development

`elementsregtest` mode for testing — separate from live and test chain data.

## Related

- [[elements-platform]]
- [[rpc-commands-liquid]]
- [[esplora-api]]
- [[liquid-network-overview]]
