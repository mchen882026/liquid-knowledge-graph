---
title: "Liquid Asset Registry"
tags: [concept, asset-registry, metadata, identity]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire]
date_created: 2026-05-14
---

# Liquid Asset Registry

The Liquid Asset Registry provides the public metadata and identity layer for [[issued-assets-liquid]] on the [[liquid-network-overview]].

## What It Provides

- Asset ticker
- Logo
- Domain-backed asset verification
- Readable metadata mapped to on-chain asset IDs

## Important Distinction

- The canonical asset identifier is always the **32-byte hex asset ID** on-chain
- Asset labels are **node-local only** and are not part of protocol rules
- The registry provides the human-readable layer on top of protocol-level asset IDs
- Integrated with [[amp-asset-management-platform]]

## API

- Endpoint: https://assets.blockstream.info/
- Documentation: https://docs.liquid.net/docs/blockstream-liquid-asset-registry

## Related

- [[issued-assets-liquid]]
- [[amp-asset-management-platform]]
- [[liquid-network-overview]]
