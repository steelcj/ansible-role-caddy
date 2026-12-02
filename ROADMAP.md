# Roadmap

| Version | Objective | Status |
| --- | --- | --- |
| 0.1.0 | Debian 13 service foundation | Local Molecule scenario passed on 2026-12-01; destroy bypassed. |
| 0.1.1 | Clearer test messages, static HTML fixtures, loopback browser access, Caddyfile formatting | Implemented; local integration test pending. |
| 0.2.0 | Configurable systemd hardening | Proposed. |
| 0.2.1 | Incus VM scenario and reboot validation | Proposed. |
| 0.3.0 | Secure baseline and Foomuuri integration | Proposed. |
| 0.4.0 | Additional distribution support | Proposed. |
| 1.0.0 | Production-validated service foundation | Future. |

## Remaining development gates

- Run v0.1.1 Molecule tests locally, inspect both websites in a browser, and verify container/proxy cleanup.
- Record exact controller tool versions, image fingerprint and package revision.
- Validate systemd restrictions on Incus containers and VMs without weakening container isolation; evaluate a local admin Unix socket.
- Validate `foundation_ssh` and `baseline_secure` integration, including umask, AppArmor and Foomuuri.
- Test package upgrades and configuration recovery, including a deliberately failed activation and reboot.
- Decide package source, security maintenance and version pinning policy before production.

## Subsequent role

Implement `steelcj.caddy_sites` separately: static content roots, domain aliases, site lifecycle, per-site logging and transactional site configuration, while preserving active releases. Test public HTTPS only in a separately authorized environment.
