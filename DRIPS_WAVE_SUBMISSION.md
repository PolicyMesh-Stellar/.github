# PolicyMesh — Stellar Drips Wave Submission Pack

## 1. Plain-English Project Description (Submission Form)

PolicyMesh is an open-source policy-as-code library, TypeScript SDK, MPP 402 Watchtower service, and web studio for OpenZeppelin Soroban Smart Accounts on Stellar. Standard smart account signers verify who signed a transaction but cannot stop a physically coerced owner from draining funds or an autonomous AI agent from overspending an API budget. PolicyMesh enforces those guardrails directly on-chain through modular Soroban contracts (`policy-registry`, `duress-policy` with timelocked guardian recovery, and `agent-spend-cap` with rolling stroop windows), pairs them with a pre-flight `HostError` simulator and a pay-per-alert Watchtower gated by `@stellar/mpp` Charge Mode (`0.05 XLM` per dispatch on Testnet), and ships an interactive studio with WebAuthn Passkey and Ed25519 Testnet Sandbox modes so any developer or evaluator can test coercion and overspend rejections live.

## 2. Repository Relationship Description

PolicyMesh is split cleanly into three interconnected repositories by runtime boundary:
- **`PolicyMesh-Stellar/policymesh-contracts`** (Rust / Soroban SDK 30): Pure `wasm32v1-none` workspace housing the on-chain `policy-registry`, `duress-policy`, and `agent-spend-cap` contracts, unit test suites, protocol specs, and Stellar Testnet deployment scripts.
- **`PolicyMesh-Stellar/policymesh-sdk`** (TypeScript / Node.js ESM): Consumes the deployed contract interfaces from `policymesh-contracts` to provide `PolicyMeshClient`, the read-only Soroban `HostError` `PolicySimulator`, the `policymesh sim` CLI, and the Express + `@stellar/mpp` Charge Mode Watchtower server and client.
- **`PolicyMesh-Stellar/policymesh-studio`** (Next.js 15 / Tailwind / TypeScript): Browser frontend connecting directly to Stellar Testnet Soroban RPC for policy simulation and to the `policymesh-sdk` Watchtower API for live HTTP 402 payment-gated alert dispatches.

## 3. Supporting Links

- **Organization:** https://github.com/PolicyMesh-Stellar
- **Contracts Repo:** https://github.com/PolicyMesh-Stellar/policymesh-contracts
- **SDK & Watchtower Repo:** https://github.com/PolicyMesh-Stellar/policymesh-sdk
- **Studio Repo:** https://github.com/PolicyMesh-Stellar/policymesh-studio
- **Unified Documentation Site (GitHub Pages):** https://policymesh-stellar.github.io
- **Live Studio URL (Vercel):** https://policymesh-studio.vercel.app/
- **Live Watchtower URL (Render):** https://policymesh-watchtower.onrender.com/api/health (`POST /api/watchtower/dispatch` gated by `0.05 XLM` MPP 402 Charge Mode)
- **On-Chain Stellar Testnet Contracts:**
  - `policy-registry`: https://stellar.expert/explorer/testnet/contract/CA46AUUJQV6XX3X5NPSGXB5W6ZXKAYCLGGQJWCQHXAIB6UMH4KKIRKRP
  - `duress-policy`: https://stellar.expert/explorer/testnet/contract/CDERPYJNBZIAGJ6SIKMGHNR74OBNKUN4CUQTSS5UJN74LSFRPJWY4DAW
  - `agent-spend-cap`: https://stellar.expert/explorer/testnet/contract/CAP54CZFFZRZU62JGECQQY5EKEYFQLZV23L4QZU2ESM432ZOTLQ5XHYA
- **Demo Video (Action Required):** Record a 60–90s walkthrough showing Ed25519 Sandbox connect -> Policy Composer -> Coercion & Overspend `HostError` rejection -> MPP 402 Watchtower trigger -> Stellar Expert contract verification.

## 4. Planned Issues Roadmap (39 Scoped Issues — 13 per Repo)

### Smart Contracts (`PolicyMesh-Stellar/policymesh-contracts` — `#1`–`#13`)
- **Duress & Security (`area: duress`, `area: security`):** Guardian rotation with timelock (`#1`), `cancel_recovery` (`#6`), M-of-N multi-guardian recovery (`#7`).
- **Spend Cap (`area: spend-cap`):** Per-asset SAC token scoping (`#2`), per-tx max amount guard (`#8`), owner pause & uninstall (`#9`).
- **Registry (`area: registry`):** Deprecation metadata & migration pointers (`#3`), two-step admin transfer (`#10`), paginated `list_policies` (`#11`).
- **Smart Accounts, Testing & DevOps (`area: smart-accounts`, `area: testing`, `area: devops`):** OpenZeppelin `ContextRule` policy trait adapter (`#4`), boundary/overflow tests (`#5`), `allowlist-policy` contract (`#12`), CI WASM size check (`#13`).

### TypeScript SDK & Watchtower (`PolicyMesh-Stellar/policymesh-sdk` — `#1`–`#13`)
- **Watchtower & MPP (`area: watchtower`, `area: mpp`):** Persistent SQLite/Postgres replay store (`#1`), `@stellar/mpp` Channel Mode support (`#3`), signed webhook alert forwarding (`#9`), rate limiting & helmet headers (`#10`), fee-sponsored Charge Mode (`#11`).
- **Client & Simulator (`area: client`, `area: simulator`):** Guardian recovery/rotation helpers (`#2`, depends on `policymesh-contracts#1`), `getPolicy`/`listPolicies` (`#6`), install tx builders (`#7`), diagnostic event & resource fee decoding (`#8`).
- **CLI & Testing (`area: cli`, `area: testing`):** `policymesh status` CLI (`#4`), Testnet E2E 402 integration test (`#5`), `policymesh watchtower-ping` CLI (`#12`), `PolicyMeshClient` unit tests (`#13`).

### Web Studio (`PolicyMesh-Stellar/policymesh-studio` — `#1`–`#13`)
- **Composer & Signer (`area: composer`, `area: signer`):** Live on-chain `install` transactions (`#1`), returning Passkey sign-in (`#6`), live XLM balance & ledger ticker (`#7`), policy preset templates (`#8`), StrKey guardian validation (`#9`).
- **RPC & Sandbox (`area: rpc`, `area: sandbox`):** Guardian Recovery Portal with live ledger countdown (`#2`), live `PolicyRegistry` catalog browser (`#3`), raw Soroban simulation XDR inspector (`#10`), Watchtower health indicator & endpoint override (`#11`).
- **Receipts, UI & Testing (`area: receipts`, `area: ui`, `area: testing`):** JSON/CSV export & filters (`#4`), Playwright E2E suite (`#5`), contract address bar with copy/explorer links (`#12`), `localStorage` receipt persistence (`#13`).
