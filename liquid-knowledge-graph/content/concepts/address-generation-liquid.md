---
title: "Address Generation (Liquid)"
tags: [concept, addresses, cryptography, confidential-addresses]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire]
date_created: 2026-05-14
---

# Address Generation

Address generation on the [[liquid-network-overview]] follows the Bitcoin model with extensions for [[confidential-transactions]].

## Standard Address Derivation

1. Generate secp256k1 keypair
2. RIPEMD-160(SHA256(pubkey))
3. Encode as base58check (legacy) or bech32 (SegWit)

## Confidential Addresses

A blinding public key is prepended and encoded into the address. CT descriptors use the format:
```
ct(slip77(...), elwpkh(...))
```

Every address has an associated unconfidential address that can be used to receive assets without CT if desired.

## AMP2 Wallet Addresses

Every [[amp-asset-management-platform]] wallet is a 2-of-2 multisig between the client's key and AMP2's server key:
```
ct(slip77(<master_blinding_key>), elwsh(multi(2, [<fp>/87'/1'/0']tpub..., [<fp>/87'/1'/0']tpub...)))
```

A deterministic **Wallet ID (WID)** is derived from the descriptor. For Transfer-Restricted assets, the issuer must register the WID to the appropriate restriction group's whitelist before the recipient can receive the asset.

## HD Wallet Support

- BIP32-based HD derivation
- LWK uses `--kind bip84` in wallet flows
- ELIP151 and SLIP77 for confidential descriptor blinding schemes

## Related

- [[cryptographic-primitives-liquid]]
- [[confidential-transactions]]
- [[amp-asset-management-platform]]
- [[liquid-wallet-kit]]
