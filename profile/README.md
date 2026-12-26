<p align="center">
  <img src="https://raw.githubusercontent.com/PolicyMesh-Stellar/.github/main/assets/logo.png" alt="PolicyMesh Logo" width="120" />
</p>

<h1 align="center">PolicyMesh</h1>

<p align="center">
  <strong>Open-source Policy-as-Code &amp; MPP 402 Watchtower infrastructure for OpenZeppelin Soroban Smart Accounts on Stellar.</strong>
</p>

[![Contracts CI](https://github.com/PolicyMesh-Stellar/policymesh-contracts/actions/workflows/rust-ci.yml/badge.svg)](https://github.com/PolicyMesh-Stellar/policymesh-contracts/actions/workflows/rust-ci.yml)
[![SDK CI](https://github.com/PolicyMesh-Stellar/policymesh-sdk/actions/workflows/ts-ci.yml/badge.svg)](https://github.com/PolicyMesh-Stellar/policymesh-sdk/actions/workflows/ts-ci.yml)
[![Studio CI](https://github.com/PolicyMesh-Stellar/policymesh-studio/actions/workflows/web-ci.yml/badge.svg)](https://github.com/PolicyMesh-Stellar/policymesh-studio/actions/workflows/web-ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/PolicyMesh-Stellar/.github/blob/main/LICENSE)

---

## Architecture

PolicyMesh gives human wallet owners and autonomous AI agents composable, on-chain authorization guardrails on **Stellar / Soroban**, backed by pay-per-alert **MPP 402** Watchtowers.

```mermaid
flowchart LR
    Studio["PolicyMesh Studio\n(Next.js + WebAuthn / Ed25519)"] -->|Pre-flight RPC Simulation| RPC["Stellar Testnet RPC\n(soroban-testnet.stellar.org)"]
    Studio -->|POST /api/watchtower/dispatch\n0.05 XLM MPP Charge| WT["MPP 402 Watchtower\n(@stellar/mpp + Express)"]
    SDK["PolicyMesh SDK & CLI\n(@policymesh/sdk)"] --> RPC
    WT --> RPC
    RPC --> Registry["policy-registry\n(WASM Hashes & Status)"]
    RPC --> Duress["duress-policy\n(Lockdown & Timelock Recovery)"]
    RPC --> SpendCap["agent-spend-cap\n(Rolling Stroop Spend Limits)"]
```

---

## Repositories

| Repository | Stack | Description |
| :--- | :--- | :--- |
| [**`policymesh-contracts`**](https://github.com/PolicyMesh-Stellar/policymesh-contracts) | Rust · Soroban SDK 30 | `policy-registry`, `duress-policy`, and `agent-spend-cap` smart contracts with `wasm32v1-none` build & Testnet deployment scripts |
| [**`policymesh-sdk`**](https://github.com/PolicyMesh-Stellar/policymesh-sdk) | TypeScript · `@stellar/mpp` · Express | Soroban `HostError` pre-flight simulator, `PolicyMeshClient`, `policymesh sim` CLI, and `0.05 XLM` MPP 402 Watchtower server & client |
| [**`policymesh-studio`**](https://github.com/PolicyMesh-Stellar/policymesh-studio) | Next.js · Tailwind · WebAuthn | Interactive Policy Composer, WebAuthn Passkey / Ed25519 Sandbox signer, Attack Sandbox, and Stellar Expert Receipt Drawer |

---

## Live Stellar Testnet Contracts

| Contract | Contract ID | Explorer |
| :--- | :--- | :--- |
| **`policy-registry`** | `CA46AUUJQV6XX3X5NPSGXB5W6ZXKAYCLGGQJWCQHXAIB6UMH4KKIRKRP` | [Stellar Expert](https://stellar.expert/explorer/testnet/contract/CA46AUUJQV6XX3X5NPSGXB5W6ZXKAYCLGGQJWCQHXAIB6UMH4KKIRKRP) |
| **`duress-policy`** | `CDERPYJNBZIAGJ6SIKMGHNR74OBNKUN4CUQTSS5UJN74LSFRPJWY4DAW` | [Stellar Expert](https://stellar.expert/explorer/testnet/contract/CDERPYJNBZIAGJ6SIKMGHNR74OBNKUN4CUQTSS5UJN74LSFRPJWY4DAW) |
| **`agent-spend-cap`** | `CAP54CZFFZRZU62JGECQQY5EKEYFQLZV23L4QZU2ESM432ZOTLQ5XHYA` | [Stellar Expert](https://stellar.expert/explorer/testnet/contract/CAP54CZFFZRZU62JGECQQY5EKEYFQLZV23L4QZU2ESM432ZOTLQ5XHYA) |

---

## Contributing & Community

We welcome open-source contributors, security researchers, and **Stellar Drips Wave** participants!

- Launch **[PolicyMesh Studio](https://policymesh-studio.vercel.app/)** (Live on Vercel)
- Read the **[PolicyMesh Documentation Site](https://policymesh-stellar.github.io)**
- Read our [Contributing Guidelines](https://github.com/PolicyMesh-Stellar/.github/blob/main/CONTRIBUTING.md)
- Review our [Code of Conduct](https://github.com/PolicyMesh-Stellar/.github/blob/main/CODE_OF_CONDUCT.md)
- Report vulnerabilities privately via [SECURITY.md](https://github.com/PolicyMesh-Stellar/.github/blob/main/SECURITY.md)

> **Security Notice:** All PolicyMesh contracts and services are currently **unaudited** and built for **Stellar Testnet** development and evaluation. Do not deploy to Mainnet with real funds without an independent security audit.
