---
title: "KYC/AML on Liquid"
tags: [concept, compliance, kyc, aml]
source_documents: [Anchorage Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# KYC/AML on Liquid

## Protocol Level

- The [[liquid-network-overview]] is a sidechain with no customers in the traditional sense
- Blockstream (technology provider) does not custody assets, control user funds, or act as a financial intermediary
- AML requirements for financial institutions are not applicable to the protocol itself
- [[lbtc-liquid-bitcoin]] can be obtained without centralized KYC via permissionless [[peg-in-peg-out]]

## Application Level

- Exchanges, wallet providers, and applications that facilitate LBTC transactions may impose their own KYC/AML requirements per their jurisdictions
- For [[amp-asset-management-platform]] assets (regulated securities), KYC/investor eligibility is enforced by the asset issuer through AMP's policy engine
- No protocol-level feature for registering PII

## Chain Analysis

- Lukka provides KYT (Know Your Transaction) risk scoring and compliance tooling for regulated businesses on Liquid

## Related

- [[lbtc-regulatory-status]]
- [[privacy-compliance-liquid]]
- [[amp-asset-management-platform]]
- [[liquid-network-overview]]
