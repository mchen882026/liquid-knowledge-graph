---
title: "AMP2 PSET Lifecycle"
tags: [process, amp2, pset, transaction-flow]
source_documents: [Anchorage Questionnaire]
date_created: 2026-05-14
---

# AMP2 PSET Lifecycle

Every mutating operation in [[amp-asset-management-platform]] (issue, send, reissue, burn) follows a 5-step PSET (Partially Signed Elements Transaction) lifecycle.

## Steps

### Step 1 — Request
The client calls the appropriate AMP2 endpoint with operation parameters. AMP2 selects UTXOs, constructs the transaction, and returns an **unsigned PSET**.

### Step 2 — Client Signing
The client signs the PSET locally with their own keys (e.g., LWK's SwSigner via [[liquid-wallet-kit]]).

### Step 3 — HSM Validation & Cosigning
The client sends the signed PSET. AMP2's [[hsm-security]] validates that the transaction complies with all restriction policies (whitelist, burn permissions, lock states). If compliant, it adds its cosignature.

**If any restriction policy is violated, the HSM refuses to cosign and the transaction cannot proceed.**

### Step 4 — Finalization & Broadcast
The client sends the fully signed PSET. AMP2 finalizes and broadcasts the transaction to the [[liquid-network-overview]].

### Step 5 — Confirmation
AMP2 returns the txid.

## Security Model

Neither the client nor AMP2 can unilaterally move assets — **both signatures are required** (2-of-2 multisig). This ensures policy compliance is cryptographically enforced, not just contractually agreed.

## Related

- [[amp-asset-management-platform]]
- [[transaction-construction-liquid]]
- [[liquid-wallet-kit]]
- [[hsm-security]]
- [[issued-assets-liquid]]
