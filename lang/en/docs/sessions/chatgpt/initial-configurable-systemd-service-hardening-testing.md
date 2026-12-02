# Initial configurable systemd service hardening testing

## **Run Molecule**

The Molecule scenario explicitly enables the new policy. You do not need to change inventory variables manually.

```
molecule destroy
molecule test --destroy=never
```

The expanded verification includes policy removal, reapplication, effective process capability assertions, idempotence and continued operation of both static websites.

## **Collect the new security assessment**

After successful testing:

```
incus exec caddy-molecule-debian13 -- bash
```

Inside the container:

```
systemctl cat caddy.service

systemd-analyze security caddy.service

grep -E '^(Umask|Uid|Gid|Cap|NoNewPrivs|Seccomp)' \
    /proc/$(systemctl show -p MainPID --value caddy)/status
```

We can compare these results with our original assessment of 8.8.

## **Included documentation**

The patch includes a new web-ready Markdown design document with YAML metadata, accessible Mermaid navigation, role consultation findings, references and testing procedures.

```
lang/en/docs/design/
└── caddy-systemd-hardening-v0.1.0.md
```

It also updates `README.md`, `ROADMAP.md` and the Unreleased section of `CHANGELOG.md`.

## **Validation and outstanding decisions**

| Check                                          | Status  |
| ---------------------------------------------- | ------- |
| Patch generated against your actual repository | Passed  |
| Git patch applicability                        | Passed  |
| Patch application on a separate copy           | Passed  |
| YAML parsing                                   | Passed  |
| Synthetic process assertion tests              | Passed  |
| Git whitespace validation                      | Passed  |
| Actual Molecule integration                    | Pending |
| Hardening activation rollback testing          | Pending |
| HTTPS and privileged-port validation           | Pending |

I deliberately deferred `ProtectSystem=strict`, `NoNewPrivileges`, kernel protection, device isolation and syscall filtering until we establish this smaller increment works reliably.

Changing systemd hardening requires a service restart, not merely a graceful Caddyfile reload. Also, on initial installation, the existing foundation starts Caddy before applying the optional hardening policy. Network ingress should remain closed during provisioning.

Neither version file, your release-management infrastructure nor the Incus compatibility configuration has been modified.

**Make it work. Make it correct. Make it fast.**

We are now incrementally working through the correctness and security phase, with a reliable functional testing foundation already established.

## Round 2

## **Validation performed**

This time, I extended my static validation to check the **data types of conditional expressions**, rather than simply checking whether the YAML parses successfully.

| Test                                                       | Result  |
| ---------------------------------------------------------- | ------- |
| Patch applicability                                        | Passed  |
| YAML parsing                                               | Passed  |
| Conditional expression types (121 entries across 14 files) | Passed  |
| Recognize role-managed drop-in                             | Passed  |
| Reject unmanaged drop-in                                   | Passed  |
| Reject incorrect ownership marker                          | Passed  |
| Reverse patch applicability                                | Passed  |
| Actual Molecule integration                                | Pending |

No other malformed conditional data types were detected.

## **Resume testing**

Since the initial convergence appears to have succeeded, we could first test idempotence independently:

```bash
molecule idempotence
```

If that succeeds, run:

```bash
molecule verify
```

Finally, perform a complete clean test:

```
molecule destroy
molecule test --destroy=never
```

## **Lessons learned**

This exposes a shortcoming in my previous static validation methodology.

Valid YAML does not necessarily constitute valid Ansible configuration. We should eventually incorporate conditional-expression type checking and `ansible-lint` into our standard role development validation process.

The patch preserves the original ownership protection, hardening policy and recovery logic. No security restrictions have been relaxed to resolve this error.