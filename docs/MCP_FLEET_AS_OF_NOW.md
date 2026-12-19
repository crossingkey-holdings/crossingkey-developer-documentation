# MCP Fleet Verification Snapshot

**Evidence date:** 2026-12-10 00:16 UTC  
**Document type:** Historical operational snapshot  
**Status:** Superseded for current-state decisions

This document preserves a point-in-time observation of the CrossingKey MCP service family. It is not a live health check, settlement attestation, security certification, or guarantee of present availability. Re-check the public endpoints and current release records before relying on any operational claim.

## Shared payment architecture recorded at the time

- Network: Base Mainnet (`eip155:8453`).
- Asset: Base USDC.
- Payment protocol: x402, with PayAI listed as the facilitator.
- Intended buyer flow: native x402 challenge/response.
- The buyer-facing protocol description is not a substitute for inspecting current runtime configuration or verifying an on-chain settlement.

The public receiver address and exact paid-tool pricing should be read from the current public service catalog and payment challenge, not copied from a historical status note.

## Main MCP

The recorded observation reported HTTP 200 health, version 5.0.1, native MCP x402 discovery, and 127/127 tests passing at that time. The note also recorded that the public root, catalog, and OpenAPI paths were not supported, while the documented MCP discovery and transport paths were available.

These results are historical. They do not establish the current version, current test status, or current public availability.

## Exchange MCP

The recorded observation reported HTTP 200 health, a five-capability public catalog, x402 exact payment on Base Mainnet, and 75/75 tests passing at that time.

A configuration inconsistency was noted in the historical deployment record: a legacy non-production network default remained in a base service definition while a production override was active. This document intentionally does not reproduce internal unit names, file paths, or deployment configuration. The configuration should be reconciled and re-verified before a new production claim is made.

## Revenue MCP

The recorded observation reported an active service, receiver-only payment posture, Base Mainnet configuration, PayAI, and 104/104 tests passing. It also recorded that the public hostname did not resolve during that check and that the deployed working directory did not have an identified source repository remote.

The hostname and source-of-truth status were known exceptions at the time. Do not represent the Revenue MCP as publicly available or fully source-reproducible based on this historical snapshot.

## Settlement proof boundary

No customer payment was initiated during the recorded verification. Health responses, catalog visibility, process state, and passing local tests do not prove an on-chain payment settlement.

A settlement claim requires a verifiable transaction and corresponding payment/fulfillment evidence. Until that evidence exists, describe payment support as implemented or configured only to the extent supported by current inspection, not as a completed customer transaction.

## Current verification procedure

Before publishing a fresh fleet status:

1. Record the exact UTC observation time and source revision.
2. Check each public endpoint from an external network.
3. Inspect the advertised MCP tools and payment requirements.
4. Confirm the chain, asset, receiver, amount, and facilitator from the live challenge/catalog.
5. Verify that unpaid requests receive the expected payment challenge.
6. Run the repository's documented test suite and record the exact command and result.
7. For settlement claims, verify the on-chain transaction and the corresponding fulfillment receipt.
8. Record unresolved exceptions and avoid describing them as resolved until re-tested.

## Evidence references

- Main MCP status documentation: https://github.com/crossingkey-holdings/crossingkey-mcp/blob/main/docs/AS_OF_NOW_PRODUCTION_STATUS.md
- Exchange MCP release documentation: https://github.com/crossingkey-holdings/ck-acn-runtime
- Revenue MCP: consult its current source repository and public endpoint only after confirming the authoritative source location.

