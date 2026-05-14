---
title: "Liquid Governance"
tags: [concept, governance, federation, boards]
source_documents: [Anchorage Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Liquid Governance

The [[liquid-network-overview]] has no on-chain governance (no DAO). Governance is handled by the [[liquid-federation]] and its three elected boards.

## Three Governance Boards (5 seats each, elected annually)

### Oversight Board
Recommends internal rules for structure and management, overseeing the network.

### Technology Board
Proposes technical roadmap for Blockstream based on Federation member needs. Example: Technology Board members wrote and advocated for ELIP 200 and ELIP 201 (dust-limit change).

### Membership Board
Develops criteria and provides recommendations for membership inclusion or removal.

## How Changes Are Enacted

1. Changes proposed through the [[elip-process]] (GitHub pull requests)
2. Discussion in comments
3. Federation Board approval
4. Software/client upgrades coordinated
5. [[functionary-operators]] signal support
6. Activation (e.g., Simplicity: 100% signaling threshold over 144-block epoch)

## Voting

- Voting takes place off-chain through the Federation and boards
- Federation members elect annual representatives from different member companies
- Blockstream (technical provider) does not have veto or voting power

## Public Documentation

- ELIPs on GitHub: https://github.com/ElementsProject/ELIPs
- Blog announcements: https://blog.liquid.net/
- Discussions held privately between Federation and board members

## Related

- [[liquid-federation]]
- [[elip-process]]
- [[federated-consensus]]
- [[functionary-operators]]
