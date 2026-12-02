---
title: Filesystem and process isolation for ansible-role-caddy, Phase One Report
description: Recorded filesystem isolation results and remaining acceptance checks for the v0.2.2 development increment.
version: 0.1.0
status: provisional
date: 2026-12-01
language: en-CA
---

# Filesystem and process isolation for ansible-role-caddy, Phase One Report

The maintainer's returned plan-and-kickoff record confirms the effective filesystem policy and live mount permissions on the Debian 13 Incus test container. Full Molecule regression acceptance is not yet evidenced in that record. No new role release is assigned.

<a id="navigation"></a>
## Navigation

~~~mermaid
flowchart TD
    accTitle: Phase one acceptance
    accDescr: Filesystem observations passed, while full regression and lifecycle evidence remain necessary before phase two.
    A["v0.2.2 baseline: 6.4"] --> B["Filesystem properties verified"]
    B --> C["Live mounts verified"] --> D["Exposure recorded: 6.2"]
    D --> E{"Full regression and lifecycle pass?"}
    E -->|No or unknown| F["Collect results or remediate"] --> E
    E -->|Yes| G["Accept phase one"] --> H["Phase two: process restrictions"]
    classDef complete fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef pending fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef proposed fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class A,B,C,D complete
    class E,F pending
    class G,H proposed
    click A href "#results" "Results"
    click B href "#results" "Results"
    click C href "#results" "Results"
    click D href "#results" "Results"
    click E href "#acceptance" "Acceptance"
    click F href "#next" "Next actions"
    click G href "#acceptance" "Acceptance"
    click H href "#next" "Next actions"
~~~

Text alternative: the baseline, effective properties, live mounts and exposure assessment are recorded. Full regression and lifecycle evidence must be collected before accepting phase one and moving to phase two. Direct links: [Results](#results), [Acceptance](#acceptance), [Next actions](#next), [Resources](#resources), [References](#references).

<a id="results"></a>
## Results

The following outputs are transcribed from the maintainer's returned plan-and-kickoff record <a id="cite-results"></a>([Universal Cake, 2026](#ref-results)).

~~~text
ReadWritePaths=/var/lib/caddy
ProtectHome=yes
ProtectSystem=strict
~~~

| Path inspected in the Caddy process mount namespace | Mount target | VFS options | Result |
| :--- | :--- | :--- | :--- |
| `/etc/caddy` | `/` | `ro,relatime,idmapped` | Pass |
| `/srv/www` | `/` | `ro,relatime,idmapped` | Pass |
| `/var/lib/caddy` | `/var/lib/caddy` | `rw,relatime,idmapped` | Pass |

The read-only mount flags demonstrate an effective restriction on configuration and published content. The writable state mount permits writes subject to ordinary permissions, but does not alone demonstrate a successful fresh write or certificate renewal. The reported `ProtectHome=yes` establishes the effective unit property; no independent home-directory access probe was supplied. These distinctions follow the semantics of the service sandbox directives <a id="cite-exec"></a>([systemd, n.d.](#ref-exec)).

| Milestone | Exposure score | Classification |
| :--- | :--- | :--- |
| Initial foundation | 8.8 | EXPOSED |
| Published v0.2.2 | 6.4 | MEDIUM |
| Filesystem isolation, unreleased | 6.2 | MEDIUM |

The latest reduction is 0.2 points (3.1% relative to 6.4). The cumulative reduction is 2.6 points (29.5% relative to 8.8). These are changes in the systemd exposure score, not estimates of the reduction in actual security risk.

[Return to navigation](#navigation)

<a id="acceptance"></a>
## Acceptance

| Gate | Status |
| :--- | :--- |
| Default initial profile renders identically to v0.2.2 | Previously reported static check passed |
| Effective systemd filesystem properties | Confirmed |
| Configuration and document root mounts read-only | Confirmed |
| Caddy state mount read-write | Confirmed |
| Exposure assessment recorded | Confirmed |
| Persisted configuration and functional regression checks | Awaiting new Molecule recap |
| Convergence, idempotence, profile removal and reapplication | Awaiting new Molecule recap |
| Clean destruction lifecycle | Awaiting confirmation |
| Deliberate service hardening failure recovery, public HTTPS, low-port binding and VM reboot | Outstanding |

This report does not infer a successful full scenario from the manual inspection alone. No source or release files have been changed.

[Return to navigation](#navigation)

<a id="next"></a>
## Next actions

Retain the current evidence and run the complete scenario if the successful recap is not already available:

~~~bash
molecule destroy
molecule test
incus list
ss -ltn 'sport = :8080'
~~~

Run these commands from the role repository on the local development controller. Check that the scenario-owned container and proxy were removed; unrelated listeners on port 8080 must be distinguished from the scenario proxy. If the full scenario has already completed successfully, share its action summary and return code rather than repeating it unnecessarily.

After acceptance, the maintainer may commit and publish the increment under a chosen role version. Phase two proposes independent evaluation of `RestrictSUIDSGID`, `RestrictRealtime`, `LockPersonality` and `SystemCallArchitectures`. Preserve the package service unit, the existing profiles and Incus-generated compatibility configuration. Do not weaken container isolation to obtain a lower score.

[Return to navigation](#navigation)

<a id="resources"></a>
## Resources

- [Plan and kickoff](2026-12-01--21-27-09-ansible-role-caddy-filesystem-and-process-isolation-plan-and-kickoff.md)
- [Session naming convention](README.md)
- [Caddy service documentation](https://caddyserver.com/docs/running)

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-exec"></a>systemd. (n.d.). *systemd.exec* [Manual page]. https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html

[Return to citation](#cite-exec)

<a id="ref-results"></a>Universal Cake. (2026, December 1). *Filesystem and process isolation for ansible-role-caddy, plan and kickoff* (Version 0.1.0, maintainer-annotated copy) [Internal development record].

[Return to citation](#cite-results)

[Return to navigation](#navigation)

## License

Apache-2.0, consistent with the repository's existing plan-and-kickoff document.

## Changelog

| Version | Date | Change |
| :--- | :--- | :--- |
| 0.1.0 | 2026-12-01 | Record phase-one manual results and outstanding acceptance checks. |

[Return to navigation](#navigation)

