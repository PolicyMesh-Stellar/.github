## Summary

<!-- Describe what this PR changes and why. Link related issues with "Closes #123". -->

## Checklist

- [ ] Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat(scope): ...`, `fix(scope): ...`, `test(scope): ...`)
- [ ] All local checks pass (`cargo test` / `cargo clippy` for Rust, `tsc --noEmit` / `vitest` / `next build` for TypeScript)
- [ ] New or updated unit tests cover the change
- [ ] No secrets, `.env`, or `.env.local` files are included
- [ ] Soroban changes avoid `unwrap()`/`expect()` outside tests, avoid floats, and include explicit `require_auth()` + TTL extensions
