# Contributing to PolicyMesh-Stellar

Welcome to **PolicyMesh-Stellar**! We appreciate every issue, pull request, test case, and security review.

## Repositories
- [`policymesh-contracts`](https://github.com/PolicyMesh-Stellar/policymesh-contracts) — Rust / Soroban smart contracts (`cargo test --workspace`, `cargo clippy --workspace --all-targets -- -D warnings`)
- [`policymesh-sdk`](https://github.com/PolicyMesh-Stellar/policymesh-sdk) — TypeScript ESM SDK, CLI & MPP 402 Watchtower (`npm run typecheck`, `npm run build`, `npm test`)
- [`policymesh-studio`](https://github.com/PolicyMesh-Stellar/policymesh-studio) — Next.js App Router dashboard (`npx tsc --noEmit`, `npm run build`)

## Engineering Standards
- **Rust / Soroban:** `#![no_std]`, no `unwrap()`/`expect()` outside `#[cfg(test)]`, integer/stroop math only, explicit `#[contracterror]` enums, `require_auth()`, TTL extensions, and structured events on state mutations.
- **TypeScript / Web:** Strict TypeScript (`tsc --noEmit` must exit 0), zero secrets committed (only `.env.example` / `.env.local.example`).
- **Commits:** Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat(scope): ...`, `fix(scope): ...`, `test(scope): ...`, `ci(scope): ...`, `docs(scope): ...`).
- **Scope:** Keep pull requests focused on a single logical change with accompanying tests.

## Pull Request Process
1. Fork the target repository and create a feature branch from `main`.
2. Ensure all local tests, typechecks, and linters pass.
3. Open a Pull Request filling out the PR template checklist.
