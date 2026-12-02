# Roadmap

| Version | Objective | Status |
| --- | --- | --- |
| 0.1.0 | Debian 13 service foundation | Validated. |
| 0.2.0 | Repository and release-management updates | Existing. |
| 0.2.1 | Clearer test messages, static HTML fixtures, loopback browser access, Caddyfile formatting | Automated and browser verification; clean lifecycle reported successful by maintainer. |
| 0.2.2 | Initial configurable systemd service hardening | Published; Molecule passed; effective umask/capabilities confirmed; exposure 6.4 (previously 8.8). |
| 0.2.3 | Filesystem isolation | Published; effective mounts verified; exposure 6.2; successful lifecycle confirmed by maintainer. |
| Unassigned | Process isolation | Implementation proposed; runtime validation pending. |
| Unassigned | Incus VM scenario and reboot validation | Next after process isolation acceptance. |
| Unassigned | Kernel and device isolation | Proposed after VM baseline validation. |
| Unassigned | Secure baseline and Foomuuri integration | Proposed. |
| Unassigned | Additional distribution support | Proposed. |
| 1.0.0 | Production-validated service foundation | Future. |

## Remaining development gates

- Validate hardening activation, removal, idempotence and recovery on a fresh local Incus container.
- Record exact controller tool versions, image fingerprint and package revision.
- Validate additional systemd restrictions on Incus containers and VMs without weakening container isolation; evaluate a local admin Unix socket.
- Validate `foundation_ssh` and `baseline_secure` integration, including policy ownership, umask, AppArmor and Foomuuri.
- Test package upgrades, low-port binding, TLS and configuration recovery, including a deliberately failed service activation and reboot.
- Decide package source, security maintenance and version pinning policy before production.

## Subsequent role

Implement `steelcj.caddy_sites` separately: static content roots, domain aliases, site lifecycle, per-site logging and transactional site configuration, while preserving active releases. Test public HTTPS only in a separately authorized environment.
