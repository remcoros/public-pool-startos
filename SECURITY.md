# Security Policy

This policy covers the Public Pool package for StartOS, including its code,
any patches it carries, and how it configures and runs Public Pool.
For vulnerabilities in Public Pool itself, use
[Public Pool’s private reporting form](https://github.com/benjamin-wilson/public-pool/security/advisories/new).

## Reporting a vulnerability

Use either of these private channels to reach the maintainer. If you are unsure
whether the package caused the problem, report it here privately.

- [Private GitHub form in `remcoros/public-pool-startos`](https://github.com/remcoros/public-pool-startos/security/advisories/new)
- [Email remcoros@proton.me](mailto:remcoros@proton.me)

For sensitive information sent by email, consider encrypting your report with the
[OpenPGP public key](https://mail-api.proton.me/pks/lookup?op=get&search=remcoros@proton.me).
Verify its fingerprint before encrypting.

`9281 B7A6 163B 4FA1 BADA 01BE 9C08 566E B462 AC5F`

Please keep the details out of public issues, pull requests, and discussions.
Remove Bitcoin RPC credentials, API tokens, and private hostnames from any
logs or examples.

### What to include

- The exact package version shown in StartOS.
- What an attacker could do and what access they would need.
- Steps to reproduce the problem, ideally from a fresh install.
- Whether you would like credit in the release notes and which name to use.
