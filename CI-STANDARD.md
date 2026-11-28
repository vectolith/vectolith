# Vectolith GitHub Actions Node standard

Node.js project CI should use Node 26 as the current LTS baseline and test Node 24 compatibility where supported. The reusable workflow runs both versions by default.

- Use `actions/setup-node@v7` with a Node 24/26 matrix for compatibility coverage.
- Use `actions/checkout@v7` for checkout.
- Prefer lockfile-backed installs (`npm ci`, `pnpm install --frozen-lockfile`, or `yarn --immutable`).
- Give CI workflows minimal explicit permissions, concurrency cancellation for PR CI, and job timeouts.
- Keep third-party actions updated; pin to verified immutable commit SHAs where supply-chain policy requires it and annotate the upstream release.
- Node 26 is the application CI baseline; Node 24 is the compatibility target. GitHub Actions' embedded JavaScript runtime is a separate concern and remains Node 24; pin and update actions independently. Python, Swift, Android, Solidity, and OS/kernel workflows retain their appropriate runtimes.
- Periodically review GitHub Actions upstream releases and Node LTS changes.

The reusable workflow remains at `.github/workflows/node24-standard.yml` for path compatibility with existing callers. It tests Node 24 and 26 for its conventional npm test/build pipeline, or callers can adapt the contract for their package manager and project scripts.
