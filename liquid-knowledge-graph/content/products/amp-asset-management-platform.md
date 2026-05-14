---
title: "AMP (Asset Management Platform)"
tags: [product, amp, tokenization, compliance, regulated-assets]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# AMP (Asset Management Platform)

AMP is Blockstream's issuer policy and compliance engine built on top of the [[liquid-network-overview]]'s native asset model. It enables ownership tracking and transfer restrictions for regulated financial products and securities.

## Architecture

AMP assets settle natively on Liquid but are governed by a **2-of-2 multisig model** between the client's key and AMP's server key, with an **HSM-enforced policy layer**. Neither the client nor AMP can unilaterally move assets — both signatures are required.

## Policy Engine Capabilities

- Recipient eligibility checks
- Transfer restrictions (whitelist/blacklist models)
- Wallet whitelisting
- Category-based controls
- Issuer-defined authorization logic

## Two Asset Types

1. **Issuer-Tracked** (blacklist model): Ownership transfers are tracked but not pre-restricted by investor categories
2. **Transfer Restricted** (whitelist model): Recipients must be authorized in advance; transfers enforced by AMP-integrated wallets

## AMP Wallet Descriptors (AMP2)

Every AMP2 wallet is a 2-of-2 multisig expressed as a descriptor:
```
ct(slip77(<master_blinding_key>), elwsh(multi(2, [<fp>/87'/1'/0']tpub..., [<fp>/87'/1'/0']tpub...)))
```
Wallet ID (WID) is deterministically derived from the descriptor.

## Issuer Visibility

AMP provides the issuer with a **master viewer key**, enabling full visibility of all AMP transfers for compliance — including UTXO data, outputs, and the ability to share unblinded block explorer links with auditors. This contrasts with standard [[confidential-transactions]] where only the user can share unblinding data.

## AMP2 PSET Lifecycle

See [[amp2-pset-lifecycle]] for the 5-step transaction flow.

## Integration with Liquid Asset Registry

The [[liquid-asset-registry]] provides the asset's public metadata and identity layer (ticker, logo, domain-backed verification) and is integrated with AMP.

## Related

- [[amp2-pset-lifecycle]]
- [[issued-assets-liquid]]
- [[liquid-network-overview]]
- [[confidential-transactions]]
- [[liquid-asset-registry]]
- [[privacy-compliance-liquid]]
