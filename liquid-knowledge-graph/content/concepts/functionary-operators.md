---
title: "Functionary Operators"
tags: [concept, validators, functionaries, consensus]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Functionary Operators

Functionaries are the 15 globally distributed validators that produce blocks on the [[liquid-network-overview]]. They are the operational core of the [[federated-consensus]] model.

## Role

- Propose, validate, and sign blocks
- At least **11 of 15** must sign for a block to be valid
- Use tamper-resistant [[hsm-security]] for block signing
- Analogous to miners — proposing, validating, and adding blocks to the chain
- Selected and authorized by the [[liquid-federation]]

## Security Properties

- Independent, geographically distributed entities
- No single entity controls enough consensus to DoS or take over
- HSMs prevent key extraction and unauthorized signing
- Functionary services are not outsourced like PoS validator services

## Fee Collection

Functionaries collect transaction fees in LBTC, held in a fee wallet. This is not a material percentage of circulating LBTC supply.

## Related

- [[federated-consensus]]
- [[liquid-federation]]
- [[hsm-security]]
- [[transaction-finality-liquid]]
