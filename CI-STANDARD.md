# Vectolith GitHub Actions Node standard

All new and existing Node.js repositories should use Node.js 24 in CI.

- Use `actions/setup-node@v7` with `node-version: "24"`.
- Use `actions/checkout@v7` for checkout.
- Prefer lockfile-backed installs (`npm ci`, `pnpm install --frozen-lockfile`, or `yarn --immutable`).
- Give CI workflows minimal explicit permissions, concurrency cancellation for PR CI, and job timeouts.
- Keep third-party actions updated; pin to verified immutable commit SHAs where supply-chain policy requires it and annotate the upstream release.
- Use Node 26 for application CI as the current LTS baseline. Where compatibility is a supported requirement, test Node 24 and 26 in a matrix. GitHub Actions' embedded JavaScript runtime is a separate concern and remains Node 24; pin and update actions independently. Python, Swift, Android, Solidity, and OS/kernel workflows retain their appropriate runtimes.
- Periodically review GitHub Actions upstream releases and Node LTS changes.

The reusable Node 26 workflow remains at `.github/workflows/node24-standard.yml` for path compatibility with existing callers. New repositories can call it for their conventional npm test/build pipeline, or adapt the contract for their package manager and project scripts.
