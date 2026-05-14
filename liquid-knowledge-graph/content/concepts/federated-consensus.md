---
title: "Federated Consensus (Proof of Authority)"
tags: [concept, consensus, proof-of-authority, federation]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Federated Consensus

The [[liquid-network-overview]] uses a Proof of Authority (Federated) consensus mechanism, distinct from Proof of Work or Proof of Stake models. There is no protocol-native staking.

## How It Works

- **15 [[functionary-operators]]** globally distributed propose, validate, and sign blocks
- **Block signing threshold**: At least 11 of 15 functionary signatures required to produce a valid block
- Functionaries use tamper-resistant [[hsm-security]] for block signing
- **Block time**: ~1 minute
- **Finality**: Deterministic after 2 confirmations (~2 minutes) — no chain reorganization risk

## Key Differences from PoW/PoS

- No mining, no staking, no delegation
- No staking rewards or slashing
- Participants cannot freely join consensus — functionaries are elected by the [[liquid-federation]]
- No single entity controls enough consensus to DoS or take over (11/15 threshold)

## Federation Role in Consensus

The 87+ [[liquid-federation]] members govern the network, but only the 15 functionary operators directly participate in block production. Federation members:
- Operate full nodes
- Participate in governance via three boards
- Can run for board seats
- Elect functionary operators

## Protocol Upgrades

Changes activated through [[elip-process]] with functionary signaling. Example: [[simplicity-smart-contracts]] activated August 1, 2025 via soft fork with 100% signaling threshold over a 144-block epoch.

## Related

- [[liquid-federation]]
- [[functionary-operators]]
- [[hsm-security]]
- [[transaction-finality-liquid]]
- [[liquid-governance]]
