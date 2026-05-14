---
title: "Cryptographic Primitives (Liquid)"
tags: [concept, cryptography, security]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire, Coinbase Questionnaire]
date_created: 2026-05-14
---

# Cryptographic Primitives

The [[liquid-network-overview]] uses the following cryptographic stack, built on Bitcoin's foundation with extensions for [[confidential-transactions]].

## Signing
- **secp256k1 + ECDSA**: Standard transaction signing
- **Schnorr signatures**: Supported via Taproot

## Confidential Transactions
- **Pedersen Commitments**: Hide transaction amounts
- **Bulletproofs**: Range proofs (prove amounts are positive without revealing them)
- **Ring signature-based surjection proofs**: Asset proofs (hide asset types)

## Hashing
- **SHA256d** (double SHA-256): Transaction ID and block hashing
- **SHA256 + RIPEMD-160**: Script opcodes (e.g., `OP_HASH160`)

## Key Derivation & Addresses
- **SLIP77**: Blinding key derivation for [[confidential-transactions]]
- **BIP32**: HD wallet derivation
- **ELIP151**: Confidential descriptor blinding scheme
- **secp256k1 keypair → RIPEMD-160(SHA256(pubkey)) → base58check** (legacy) or **bech32** (SegWit)
- Confidential addresses prepend a blinding public key
- CT descriptors: `ct(slip77(...), elwpkh(...))`

## Serialization
- **PSET**: Partially Signed Elements Transaction (signing/construction phase)
- **Elements binary serialization**: Bitcoin-derived, little-endian, length-prefixed (final broadcast). Not RLP or JSON.

## Open-Source Libraries
- **secp256k1-zkp** (C): CT primitives including Bulletproofs, asset commitments, surjection proofs — https://github.com/ElementsProject/secp256k1-zkp
- **go-elements** (Go): Full transaction construction and signing
- **[[liquid-wallet-kit]]**: Cross-platform wallet library with Go bindings

## Related

- [[confidential-transactions]]
- [[address-generation-liquid]]
- [[transaction-construction-liquid]]
- [[transaction-serialization-liquid]]
