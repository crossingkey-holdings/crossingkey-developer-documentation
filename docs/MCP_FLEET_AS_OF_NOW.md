# MCP fleet production status as of 2026-12-10 00:16 UTC

This index summarizes observed production state across the three deployed MCP services. It is an operational snapshot, not a guarantee of settlement or a claim that every release gate is closed.

## Shared payment standard
- Chain: Base Mainnet (eip155:8453).
- Asset: Base USDC (0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913).
- Receiver: 0x93bdf0bf722e4977fefb866e31782d53d2152d41.
- Facilitator: PayAI (facilitator.payai.network).
- Intended buyer path: native x402 challenge/response, without a separate CrossingKey operation-authorization dependency.

## Main CrossingKey MCP
- Public health: HTTP 200, version 5.0.1.
- Active runtime: crossingkey-mcp-v4-staged.service (systemd user service).
- Running environment: Mainnet enabled, canonical receiver, PayAI.
- Public discovery advertises native MCP x402 v2 and HTTP v1/v2 fallback.
- Broad tests: 127/127 pass.
- Public root /catalog and /openapi.json return 404; use /.well-known/mcp.json and /mcp.

## Exchange MCP
- Public health: HTTP 200, nominal.
- Public catalog: HTTP 200, five paid capabilities.
- Live catalog: x402 exact, Base Mainnet, Base USDC, canonical receiver.
- Running environment: Mainnet, canonical receiver, PayAI.
- Tests: 75/75 pass.
- Configuration exception: base systemd unit still contains a Sepolia default, overridden by the Mainnet drop-in. Runtime is Mainnet, but the base unit remains to be reconciled.

## Revenue MCP
- Systemd service active and restarted.
- Local status reports receiver-only, Base Mainnet, Mainnet enabled, canonical receiver, PayAI, x402 v1/v2.
- Historical records preserved: one purchase, one entitlement, one receipt.
- Tests: 104/104 pass.
- Public hostname revenue-mcp.crossingkeyintelligence.com did not resolve during this check. Do not claim public availability until routing is verified.
- Deployed application directory is not a Git repository. The separate crossingkey-revenue-operator repository is a distinct product, not this MCP runtime's source.

## Settlement proof
No customer payment was initiated in this verification. Health, catalog, process environment, and local tests do not prove an on-chain settlement. The first customer-initiated Base Mainnet payment remains the live settlement proof.

## Evidence documents
- Main MCP: https://github.com/crossingkey-holdings/crossingkey-mcp/blob/main/docs/AS_OF_NOW_PRODUCTION_STATUS.md
- Exchange: https://github.com/crossingkey-holdings/ck-acn-runtime/blob/exchange-native-mcp-x402-v1/docs/release/AS_OF_NOW_PRODUCTION_STATUS.md
- Revenue: local deployed working tree docs/AS_OF_NOW_PRODUCTION_STATUS.md; no source Git remote identified for the deployed application.
