---
title: "HSM Security"
tags: [concept, security, hsm, hardware-security-module]
source_documents: [Anchorage Questionnaire, Kraken Questionnaire]
date_created: 2026-05-14
---

# HSM Security

Hardware Security Modules (HSMs) are tamper-resistant hardware devices used by both [[functionary-operators]] for block signing and by [[amp-asset-management-platform]] for policy enforcement.

## Usage in Liquid

### Block Signing (Functionaries)
- All 15 [[functionary-operators]] use HSMs for signing blocks
- Prevents key extraction and unauthorized block production
- Physical tamper resistance ensures even compromised operators cannot extract signing keys

### AMP Policy Enforcement
- In the [[amp2-pset-lifecycle]], the HSM at Step 3 validates that transactions comply with all restriction policies
- If any policy is violated, the HSM refuses to cosign
- Provides cryptographic enforcement of transfer restrictions, whitelist compliance, and burn permissions

## Related

- [[functionary-operators]]
- [[federated-consensus]]
- [[amp-asset-management-platform]]
- [[amp2-pset-lifecycle]]
