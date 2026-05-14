---
title: "Liquid Bitcoin (LBTC)"
tags: [concept, lbtc, native-asset, bitcoin-peg]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Liquid Bitcoin (LBTC)

LBTC is the native policy asset of the [[liquid-network-overview]], pegged 1:1 to BTC via the [[peg-in-peg-out]] mechanism. It is used to pay [[transaction-fees-liquid]] on the network.

## Key Properties

- **1:1 BTC peg**: Supply expands and contracts exclusively through peg-in/peg-out activity
- **Proof of reserves**: Verifiable and auditable by anyone running a Liquid node at any time
- **No tokenomics**: No ICO, TGE, pre-mine, vesting, staking rewards, or team allocations
- **Fee asset**: Sole currency for transaction fees (ELIP 204 proposes alternative fee assets, pending review)
- **Asset ID**: `6f0279e9ed041c3d710a9f57d0c02928416460c4b722ae3457a11eec381c526d`

## What LBTC Is NOT

- Does not provide governance rights
- Does not confer equity, revenue sharing, or dividends
- Is not issued as part of any capital-raising process
- Is not classified as ART or EMT under MiCA
- Does not evidence indebtedness
- No burns, buybacks, or yield distribution to holders

## How to Obtain LBTC

1. **Direct peg-in**: Deposit BTC to the federation's peg address → wait 102 Bitcoin confirmations (~17 hours) → claim LBTC on Liquid
2. **Peer-to-peer transfers**: Standard Liquid wallet transactions
3. **Atomic swaps**: Via services like Boltz (boltz.exchange) on BTC and Lightning
4. **No mining, staking, or airdrops**

## Comparison to WBTC

LBTC is secured by 15 globally distributed functionary operators vs. WBTC's single custodian model, offering a more decentralized Bitcoin-pegged asset.

## Related

- [[liquid-network-overview]]
- [[peg-in-peg-out]]
- [[transaction-fees-liquid]]
- [[lbtc-regulatory-status]]
- [[federated-consensus]]
