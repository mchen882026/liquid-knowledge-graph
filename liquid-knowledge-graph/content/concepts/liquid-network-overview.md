---
title: "Liquid Network Overview"
tags: [concept, liquid-network, bitcoin-sidechain, layer-2]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Liquid Network Overview

The Liquid Network is a specific instance of the open-source [[elements-platform]], functioning as Bitcoin's first sidechain and layer-2 solution. It has been live in production since October 2018, with R&D dating back to the original sidechain whitepaper in 2014.

## Core Value Proposition

Liquid enables fast, confidential settlement as well as the issuance and exchange of digital assets — including stablecoins, tokenized securities, and bonds. As of 2026, there are approximately $5B worth of RWAs and digital assets in network circulation.

## Key Differentiators

- **[[confidential-transactions]]**: Hides amounts and asset types by default to protect sensitive financial data. Details can be selectively unblinded using a blinding key (viewer key).
- **Finality**: 1-minute block times with 2-minute deterministic [[transaction-finality-liquid]] via [[federated-consensus]].
- **[[federated-consensus]]**: Proof of Authority model with 15 globally distributed [[functionary-operators]] secured by tamper-resistant [[hsm-security]]. 87+ [[liquid-federation]] members participate in governance.
- **Codebase Heritage**: Shares >80% of its codebase with Bitcoin, creating a secure, cryptographically robust protocol.
- **[[simplicity-smart-contracts]]**: Native smart-contract language supporting formally verifiable, non-Turing-complete contracts.
- **Vendor Neutral**: No economic alliance to affiliated exchanges, banks, or asset managers.

## Network Statistics (Q1 2026)

- ~$5B TVL in tokenized assets
- Transaction volume nearly doubled QoQ in Q1 2026
- Monthly transactions: Dec 2025 (242,623) → Mar 2026 (478,680)
- Peak single-day: 20,798 transactions (Feb 5, 2026)
- Q1 peg activity: 14,063 peg-ins (1,252 BTC in), 1,201 peg-outs (1,144 BTC out), net +108 BTC
- 18,857 new asset issuances in Q1

## Institutional Participants

JP Morgan Investment Management Co. and Goldman Sachs Asset Management hold tokenized promissory notes on Liquid. Other participants include STOKR ($1.5B+ tokenized assets), Mifiel ($1B+ promissory notes), ALT2612 ($10M tokenized bond), and USTBL ($32M tokenized T-bill).

## Architecture

Liquid is a monolithic single chain with the same maximum block weight as Bitcoin but 10x more frequent blocks (~60 blocks/hour). [[confidential-transactions]] are larger than standard Bitcoin transactions, so fewer fit per block, but higher frequency yields greater overall throughput.

## Related

- [[lbtc-liquid-bitcoin]]
- [[elements-platform]]
- [[federated-consensus]]
- [[liquid-federation]]
- [[issued-assets-liquid]]
- [[amp-asset-management-platform]]
- [[peg-in-peg-out]]

## Block Explorers

- https://liquid.network (Mempool Open Source Project)
- https://blockstream.info/liquid/ (Blockstream)
