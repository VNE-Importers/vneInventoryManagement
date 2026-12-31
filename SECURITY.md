# Security policy

This public repository contains source code and synthetic test fixtures only. Never commit real inventory or pricing exports, customer or supplier information, credentials, private configuration, invoices, tokens, or production logs. Use the approved server-side secret store and private business data systems.

## Report a vulnerability

Use GitHub's private vulnerability reporting feature under **Security → Advisories → Report a vulnerability**. Do not post secrets, private business data, screenshots, or exploit details in public issues, pull requests, or workflow logs. If a credential is exposed, revoke or rotate it promptly and notify the repository maintainers privately.

## Development checks

Changes require a pull request to the default branch. Native CodeQL, secret scanning and push protection, and Dependabot security alerts are enabled. The Inventory checks workflow verifies syntax, suspicious tracked file types, locked dependencies (when present), tests and minimum coverage. It uses read-only permissions, pinned actions, synthetic data and no production credentials or deployments.

Initial coverage floors preserve the existing baseline (80% lines, 24% branches, 100% functions). Improve coverage as the product evolves; the floor is not a claim of comprehensive testing. Keep dependency updates under review; do not automatically merge them.
