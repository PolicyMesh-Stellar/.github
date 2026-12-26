# PolicyMesh — Stellar Drips Wave Submission Pack

## 1. Plain-English Project Description (Submission Form)

PolicyMesh is an open-source policy-as-code library, TypeScript SDK, MPP 402 Watchtower service, and web studio for OpenZeppelin Soroban Smart Accounts on Stellar. Standard smart account signers verify who signed a transaction but cannot stop a physically coerced owner from draining funds or an autonomous AI agent from overspending an API budget. PolicyMesh enforces those guardrails directly on-chain through modular Soroban contracts (`policy-registry`, `duress-policy` with timelocked guardian recovery, and `agent-spend-cap` with rolling stroop windows), pairs them with a pre-flight `HostError` simulator and a pay-per-alert Watchtower gated by `@stellar/mpp` Charge Mode (`0.05 XLM` per dispatch on Testnet), and ships an interactive studio with WebAuthn Passkey and Ed25519 Testnet Sandbox modes so any developer or evaluator can test coercion and overspend rejections live.

## 2. Repository Relationship Description

PolicyMesh is split cleanly into three interconnected repositories by runtime boundary:
- **`PolicyMesh-Stellar/policymesh-contracts`** (Rust / Soroban SDK 30): Pure `wasm32v1-none` workspace housing the on-chain `policy-registry`, `duress-policy`, and `agent-spend-cap` contracts, unit test suites, GitBook documentation (`docs/`), and Stellar Testnet deployment scripts.
- **`PolicyMesh-Stellar/policymesh-sdk`** (TypeScript / Node.js ESM): Consumes the deployed contract interfaces from `policymesh-contracts` to provide `PolicyMeshClient`, the read-only Soroban `HostError` `PolicySimulator`, the `policymesh sim` CLI, and the Express + `@stellar/mpp` Charge Mode Watchtower server and client.
- **`PolicyMesh-Stellar/policymesh-studio`** (Next.js 15 / Tailwind / TypeScript): Browser frontend connecting directly to Stellar Testnet Soroban RPC for policy simulation and to the `policymesh-sdk` Watchtower API for live HTTP 402 payment-gated alert dispatches.

## 3. Supporting Links

- **Organization:** https://github.com/PolicyMesh-Stellar
- **Contracts Repo:** https://github.com/PolicyMesh-Stellar/policymesh-contracts
- **SDK & Watchtower Repo:** https://github.com/PolicyMesh-Stellar/policymesh-sdk
- **Studio Repo:** https://github.com/PolicyMesh-Stellar/policymesh-studio
- **Documentation Site (GitBook-ready):** https://github.com/PolicyMesh-Stellar/policymesh-contracts/blob/main/docs/SUMMARY.md
- **On-Chain Stellar Testnet Contracts:**
  - `policy-registry`: https://stellar.expert/explorer/testnet/contract/CA46AUUJQV6XX3X5NPSGXB5W6ZXKAYCLGGQJWCQHXAIB6UMH4KKIRKRP
  - `duress-policy`: https://stellar.expert/explorer/testnet/contract/CDERPYJNBZIAGJ6SIKMGHNR74OBNKUN4CUQTSS5UJN74LSFRPJWY4DAW
  - `agent-spend-cap`: https://stellar.expert/explorer/testnet/contract/CAP54CZFFZRZU62JGECQQY5EKEYFQLZV23L4QZU2ESM432ZOTLQ5XHYA
- **Live Studio URL (Action Required):** Deploy `policymesh-studio` to Vercel with the `.env.local.example` Testnet Contract IDs and paste the URL here.
- **Live Watchtower URL (Action Required):** Deploy `policymesh-sdk` (`npm run watchtower`) to Render and set `NEXT_PUBLIC_WATCHTOWER_URL` in Vercel.
- **Demo Video (Action Required):** Record a 60–90s walkthrough showing Ed25519 Sandbox connect -> Policy Composer -> Coercion & Overspend `HostError` rejection -> MPP 402 Watchtower trigger -> Stellar Expert contract verification.

## 4. Planned Issues Roadmap (15 Scoped Issues Created)

### Smart Contracts (`policymesh-contracts`)
- `#1` `feat(duress): add guardian rotation with timelock confirmation` (`complexity: medium`)
- `#2` `feat(spend-cap): add per-asset SAC token scoping to rolling spend caps` (`complexity: high`)
- `#3` `feat(registry): support policy deprecation metadata and migration pointers` (`complexity: low`)
- `#4` `feat(policy): add OpenZeppelin Smart Account ContextRule trait adapter` (`complexity: high`)
- `#5` `test(contracts): add boundary tests for rolling window ledger overflow and reset` (`good first issue`, `complexity: low`)

### TypeScript SDK & MPP 402 Watchtower (`policymesh-sdk`)
- `#1` `feat(watchtower): add persistent SQLite/Postgres replay store for MPP 402 receipts` (`complexity: medium`)
- `#2` `feat(client): expose typed guardian recovery and rotation helpers` (`complexity: low`, depends on `policymesh-contracts#1`)
- `#3` `feat(watchtower): support @stellar/mpp channel mode for high-frequency AI agent alerts` (`complexity: high`)
- `#4` `feat(cli): add policymesh status command to inspect live Testnet lock and spend usage` (`good first issue`, `complexity: low`)
- `#5` `test(sdk): add Stellar Testnet integration suite for end-to-end 402 Charge settlement` (`complexity: medium`)

### Web Studio (`policymesh-studio`)
- `#1` `feat(studio): wire live on-chain PolicyComposer install transactions via Passkey/Ed25519` (`complexity: high`)
- `#2` `feat(studio): add Guardian Recovery Portal with live ledger countdown` (`complexity: medium`, depends on `policymesh-sdk#2`)
- `#3` `feat(studio): integrate PolicyRegistry catalog browser from live Testnet RPC` (`complexity: medium`, depends on `policymesh-contracts#3`)
- `#4` `feat(receipts): add JSON/CSV export and outcome filter controls to ReceiptDrawer` (`good first issue`, `complexity: low`)
- `#5` `test(studio): add Playwright E2E tests for Ed25519 Sandbox and AttackSandbox flows` (`complexity: medium`)
