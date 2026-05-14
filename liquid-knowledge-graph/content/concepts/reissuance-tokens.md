---
title: "Reissuance Tokens"
tags: [concept, issuance, supply-management, tokens]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire]
date_created: 2026-05-14
---

# Reissuance Tokens

Reissuance tokens are an optional cryptographic mechanism created at genesis when issuing assets on the [[liquid-network-overview]].

## Purpose

A reissuance token serves as **cryptographic authority to expand supply later** under controlled conditions. The holder of the reissuance token can mint additional units of the associated asset.

## How It Works

- Created optionally during initial asset issuance
- Transferable as a standard Liquid UTXO
- Whoever controls the reissuance token UTXO can create new units of the asset
- For [[amp-asset-management-platform]] assets, reissuance follows the AMP policy and [[amp2-pset-lifecycle]] workflow

## Related

- [[issued-assets-liquid]]
- [[amp-asset-management-platform]]
- [[utxo-model-liquid]]
