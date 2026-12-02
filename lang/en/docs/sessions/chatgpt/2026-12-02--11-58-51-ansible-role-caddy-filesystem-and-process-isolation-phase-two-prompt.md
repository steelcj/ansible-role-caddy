---
title: Filesystem and process isolation for ansible-role-caddy, Phase Two Prompt
description: Kickoff for incremental process restrictions after acceptance of the filesystem isolation profile.
version: 0.1.1
status: provisional
date: 2026-12-02
language: en-CA
---

# Filesystem and process isolation for ansible-role-caddy, Phase Two Prompt

## Abstract

Extend the existing Caddy service hardening policy with a small, opt-in process isolation profile. Preserve the working filesystem policy, package-provided service, existing ownership and recovery transaction, and unprivileged Incus test environment. The immediate goal is to establish compatibility and demonstrate the requested restrictions, not to reach a predetermined exposure score. This document is the next phase kickoff within the existing filesystem-and-process-isolation work, not a new release. The published starting point is now v0.2.3, as identified by the public main branch VERSION file and changelog <a id="cite-published-baseline"></a>([steelcj, 2026a](#ref-published-baseline); [steelcj, 2026b](#ref-published-changelog)). Confirm the exact commit or tag locally before editing; the v0.2.3 tag was not independently verified.

<a id="navigation"></a>
## Navigation

~~~mermaid
flowchart TD
    accTitle: Phase two process isolation kickoff
    accDescr: Confirm phase one acceptance, evaluate each proposed process restriction, test the cumulative profile, and proceed only when regression and security checks pass.
    A["v0.2.3: filesystem observations 6.2 MEDIUM"] --> B{"Phase one accepted?"}
    B -->|No or unknown| C["Collect regression and cleanup evidence"] --> B
    B -->|Yes| D["Confirm current repository and role consultation"]
    D --> E["Evaluate four process restrictions independently"]
    E --> F["Test cumulative process profile"]
    F --> G{"Required checks pass?"}
    G -->|No| H["Restore previous policy and investigate"] --> E
    G -->|Yes| I["Record results and maintainer release decision"]
    I --> J["Next: kernel and device protection"]
    classDef complete fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef decision fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef work fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef recover fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef future fill:#f3e8ff,stroke:#9333ea,color:#581c87
    class A complete
    class B,G decision
    class C,D,E,F work
    class H recover
    class I,J future
    click A href "#baseline" "Baseline"
    click B href "#entry-gate" "Entry gate"
    click C href "#entry-gate" "Entry gate"
    click D href "#ownership" "Ownership"
    click E href "#policy" "Proposed policy"
    click F href "#validation" "Validation"
    click G href "#acceptance" "Acceptance"
    click H href "#recovery" "Recovery"
    click I href "#deliverables" "Deliverables"
    click J href "#later" "Later work"
~~~

Text alternative: the filesystem observations are confirmed. First obtain full phase-one acceptance, then confirm the repository, consult reusable roles, evaluate each process restriction independently, and test the cumulative policy. Investigate and restore the previous policy on failure. Record successful results for the maintainer before considering kernel and device protection.

Direct navigation: [Baseline](#baseline), [Entry gate](#entry-gate), [Ownership](#ownership), [Policy](#policy), [Validation](#validation), [Acceptance](#acceptance), [Recovery](#recovery), [Deliverables](#deliverables), [Later work](#later), [Kickoff prompt](#kickoff), [Resources](#resources), [References](#references), [License](#license), [Changelog](#changelog).

<a id="baseline"></a>
## Baseline

The preceding phase report records the maintainer's manual inspection of the Debian 13 Incus container <a name="apa-phase-one-citation"></a>([Universal Cake, 2026](#apa-phase-one-reference)).

| Property | Latest evidence |
| :--- | :--- |
| Last confirmed version on public main | 0.2.3 (2026-12-02) |
| Original systemd exposure | 8.8 EXPOSED |
| Initial hardening exposure | 6.4 MEDIUM |
| Filesystem profile exposure | 6.2 MEDIUM |
| ProtectSystem | strict |
| ProtectHome | yes |
| ReadWritePaths | /var/lib/caddy |
| /etc/caddy and /srv/www | Read-only mounts in the service namespace |
| /var/lib/caddy | Read-write mount in the service namespace |
| UMask and capability policy | Previously verified in v0.2.2; retain and recheck |
| Full phase-one regression recap and cleanup | Not yet supplied |

The cumulative score reduction is 2.6 points (29.5% of the original score). This is a change in systemd's assessment, not a quantified change in attack risk. Do not treat the filesystem mount evidence as proof of certificate renewal or all filesystem restrictions.

[Return to navigation](#navigation)

<a id="entry-gate"></a>
## Entry gate

Before editing the role, confirm the current working tree, actual version, phase-one patch and any subsequent maintainer changes. Use the published v0.2.3 implementation as the starting point. Record the exact checked-out commit, VERSION and working-tree status. The published version does not itself prove phase-one acceptance; obtain the remaining evidence before changing the role. Do not reapply the v0.2.2 filesystem isolation patch.

- [ ] Obtain the successful phase-one Molecule action summary, including convergence, idempotence and verification, or run those tests if not already completed.
- [ ] Confirm the full destruction lifecycle and removal of the scenario-owned proxy.
- [ ] Confirm the v0.2.3 commit and a reproducible baseline, including any subsequent maintainer changes.
- [ ] Supply the current repository archive or identify the exact working tree and commit if using a coding agent with local access.

The current public roadmap still lists filesystem isolation as unassigned and the v0.2.3 changelog still marks runtime validation pending. Reconcile these records using the actual evidence; distinguish the already observed effective properties and live mounts from pending full regression and cleanup evidence. Review the stale README version header, using the repository's version conventions rather than assuming all document versions must equal the role version. Do not rewrite release history without maintainer approval.

Use the existing scenario on a disposable test instance. Do not repeat a successful test unnecessarily when its evidence is available.

~~~bash
molecule destroy
molecule test
incus list
ss -ltn 'sport = :8080'
~~~

Distinguish the scenario proxy from unrelated listeners. If acceptance is incomplete, resolve it first; drafting this prompt does not waive the gate.

[Return to navigation](#navigation)

<a id="ownership"></a>
## Role consultation and ownership

Continue the established consultation procedure: consult the local Robert de Bock catalogue, identify relevant candidates and read their authoritative repository defaults, documentation and tasks before creating new functionality. Report both positive and negative findings. Phase one recorded a provisional finding that the generic service and systemd roles do not meet this narrow transaction without taking on unrelated configuration. Reuse that evidence and recheck it if the scope changes; do not claim a new upstream review unless it occurred. No new dependency is proposed for phase two.

Caddy owns its service-specific drop-in only. The secure baseline owns host-wide hardening; Foomuuri owns server firewall configuration. Preserve the package unit, website deployment ownership and Incus-generated compatibility settings. Do not modify the global systemd daemon configuration or add a separate custom service unit.

[Return to navigation](#navigation)

<a id="policy"></a>
## Proposed process isolation policy

Extend the profile selector with `process`, cumulative with the accepted `filesystem` profile. This is a proposed design decision, not an implemented interface. Keep the existing `unmanaged`, `present`, `absent` states and `initial` default. Both earlier profiles should produce the same drop-in bytes as their accepted baseline.

~~~yaml
caddy_hardening_state: present
caddy_hardening_profile: process
~~~

Proposed additions to the existing role-owned `[Service]` section:

~~~ini
RestrictSUIDSGID=true
RestrictRealtime=true
LockPersonality=true
SystemCallArchitectures=native
~~~

| Directive | Intended restriction |
| :--- | :--- |
| RestrictSUIDSGID | Prevent creation of files with set-user-ID or set-group-ID bits. |
| RestrictRealtime | Prevent selection of realtime scheduling policies. |
| LockPersonality | Prevent changing the process execution personality. |
| SystemCallArchitectures | Limit the available system-call ABI to the native architecture. |

These restrictions depend on platform support. Several use seccomp and can imply `NoNewPrivileges` at runtime under the conditions described by systemd <a name="apa-systemd-citation"></a>([systemd, n.d.](#apa-systemd-reference)). The previously observed Incus-generated compatibility drop-in includes `NoNewPrivileges=no`; do not assume either that this disables every implied runtime restriction or that the new policy will necessarily set `NoNewPrivs=1`. Record what the running process actually reports. Check the installed systemd version and its local manual before interpreting property names or normalized architecture values.

Evaluate each addition separately in disposable development tests, then test their cumulative interaction. Avoid adding four permanent public variables merely to support experimentation. If a directive is unsupported or breaks service functionality, report it and propose a revised scope rather than silently omitting it or changing container privileges.

[Return to navigation](#navigation)

<a id="validation"></a>
## Validation procedure

Capture pre-change evidence from the accepted filesystem profile. Extend the existing role assertion and verification paths so the process profile inherits all filesystem checks. Retain the managed-drop-in ownership protection and existing activation, restart and recovery transaction. Set the default Molecule scenario explicitly to the new profile only when implementing this phase.

### Static checks

Validate Git patch applicability against the actual baseline, YAML duplicate keys, conditional expression types, Ansible syntax, template rendering of all profiles, whitespace, and preservation of the existing profile bytes. Run ansible-lint if available and report any exclusions. Do not modify version files or unrelated repository assets.

### Runtime checks

On the local controller run the full scenario, retaining the test instance for inspection:

~~~bash
molecule destroy
molecule test --destroy=never
incus exec caddy-molecule-debian13 -- bash
~~~

Inside the disposable instance, record the effective service properties and process state:

~~~bash
systemd --version
systemctl cat caddy.service
systemctl show caddy.service \
    -p RestrictSUIDSGID \
    -p RestrictRealtime \
    -p LockPersonality \
    -p SystemCallArchitectures \
    -p NoNewPrivileges \
    -p ProtectSystem \
    -p ProtectHome \
    -p ReadWritePaths \
    -p UMask \
    -p CapabilityBoundingSet \
    -p AmbientCapabilities
pid=$(systemctl show -p MainPID --value caddy.service)
if [ "$pid" -gt 0 ]; then
    grep -E '^(Umask|Uid|Gid|Cap|NoNewPrivs|Seccomp)' "/proc/$pid/status"
    for path in /etc/caddy /srv/www /var/lib/caddy; do
        findmnt --task "$pid" --target "$path" --output TARGET,VFS-OPTIONS
    done
else
    echo 'Caddy is not running; investigate before continuing.' >&2
fi
systemd-analyze security caddy.service
~~~

Property checks establish what systemd has loaded. Seccomp mode and filter counts indicate filtering but do not identify which specific operations are denied. To assess individual restrictions, use harmless positive and negative probes under equivalent service policy in a disposable test unit, with the same user, capabilities and relevant compatibility settings. Establish that each negative probe succeeds in a suitable control policy before attributing its denial to the new directive. If a probe is already blocked by capabilities or Incus, record that it cannot distinguish the additional control. Do not deliberately execute test operations against the production service or use unsafe host modifications. Clearly distinguish evidence from the test unit from direct observations of Caddy.

Retain HTTP site and asset checks, missing-file responses, admin loopback policy, validated Caddyfile changes, graceful reload, live mount checks, persisted configuration parsing, idempotence, profile downgrade and reapplication, and managed-policy removal. Verify that `unmanaged` leaves an existing policy untouched. Record process state again after profile transitions.

Exit the instance, then run the clean lifecycle on the controller after manual inspection.

~~~bash
molecule test
incus list
ss -ltn 'sport = :8080'
~~~

[Return to navigation](#navigation)

<a id="acceptance"></a>
## Acceptance criteria

| Check | Required result |
| :--- | :--- |
| Phase-one acceptance | Evidence recorded before phase-two implementation |
| Existing profiles | No unintended changes to `initial` or `filesystem` |
| New process profile | All selected directives loaded; native ABI values interpreted according to installed systemd |
| Runtime enforcement | Evidence per directive, or explicit limitation if it cannot be distinguished; do not claim unsupported controls are proven |
| Running process | Non-root, umask 0027, capability sets restricted to CAP_NET_BIND_SERVICE |
| Filesystem | Existing effective properties and mount flags retained |
| Regression | Successful convergence, idempotence, verification and expected negative tests |
| Policy transitions | Downgrade, removal and reapplication verified; unmanaged policy not overwritten |
| Recovery | Deliberate service-policy failure tested safely in disposable environment or recorded as an outstanding gate |
| Lifecycle | Scenario-owned instance and proxy removed after clean test |
| Exposure | Record the new score; no numerical threshold |

Any unresolved mandatory phase-two check prevents claiming full acceptance. An unsupported control requires a documented maintainer decision about scope; do not mark it passed because the unit is active. Public HTTPS, low-port binding, fresh certificate operations and reboot remain separate production-readiness gates unless actually tested.

[Return to navigation](#navigation)

<a id="recovery"></a>
## Recovery

When a policy change fails, preserve the failure output and service journal, and use the existing transaction to attempt restoration and restart. A change to the unit sandbox requires a service restart. A graceful Caddyfile reload alone is insufficient.

To return to the previous filesystem profile, select:

~~~yaml
caddy_hardening_state: present
caddy_hardening_profile: filesystem
~~~

The `initial` profile remains the minimal capability policy. The `absent` state removes only the role-owned drop-in; `unmanaged` makes no policy changes. Confirm restored effective settings and functional service, rather than merely confirming the file was restored. Keep ingress closed during provisioning. Do not weaken the Incus security configuration or edit the package service unit to make a test pass.

[Return to navigation](#navigation)

<a id="deliverables"></a>
## Deliverables

| Deliverable | Scope |
| :--- | :--- |
| Git-compatible patch | Against the actual accepted phase-one working tree |
| Role changes | Cumulative process profile, existing transaction and verification extensions |
| Molecule changes | Regression and profile-transition evidence, explicit process validation |
| Documentation | Updated role usage and limitations, Unreleased changelog and roadmap |
| Phase-two report | Actual changes, tests and results, evidence limitations, decisions and next steps |

Store the prompt and subsequent report in `lang/en/docs/sessions/chatgpt/` under the existing timestamped filename convention. Preserve creation timestamps, use independent document versions, and omit private infrastructure information. The maintainer chooses release numbers and controls publication.

[Return to navigation](#navigation)

<a id="later"></a>
## Later work

The next proposed phase is kernel and device protection. Incus VM and reboot validation follow, including controls limited by container compatibility, then secure baseline and Foomuuri integration and additional distribution support. Public TLS, privileged ports and certificate renewal must be explicitly validated before claiming production readiness. No version or target security score is assigned in this prompt.

[Return to navigation](#navigation)

<a id="kickoff"></a>
## Kickoff prompt for ChatGPT Code

Work on `ansible-role-caddy` in the existing filesystem-and-process-isolation development sequence. Before editing, read this prompt, the preceding plan and phase-one report, the repository's instructions and session naming conventions, and the supplied role consultation references. Start from the published v0.2.3 implementation; record the exact commit and working-tree status. Do not reapply the old filesystem patch. Confirm phase-one acceptance evidence. If the recap or cleanup evidence is missing, collect it on the disposable development scenario or report the blocker; do not advance past the gate without evidence.

Implement phase two only. Evaluate `RestrictSUIDSGID`, `RestrictRealtime`, `LockPersonality` and `SystemCallArchitectures=native` separately, then test a proposed cumulative opt-in `process` profile. Preserve both existing profiles, the unmanaged default state, ownership protection, rollback, package unit, Incus compatibility, filesystem assertions and existing functional tests. Use narrow changes and consult existing role implementations before adding dependencies. Do not alter host-wide security policy, introduce a separate service unit, weaken Incus isolation, modify the controller's hosts file, or cut a release.

Check actual loaded settings, running process status and live mounts. Where feasible validate each new control with safe, distinguishable test-unit probes. Record unsupported or inconclusive controls explicitly. Run syntax and static checks and the full Molecule scenario, including idempotence and cleanup. Exercise profile transitions and verify recovery where safe. Preserve exact test evidence and distinguish static checks, observed properties, runtime evidence and untested claims. If a test fails, investigate and report the cause; do not make tests less stringent merely to pass.

Deliver a reviewable patch or working-tree diff, update documentation and the Unreleased changelog, reconcile the roadmap and stale README version header with the repository conventions, and write a timestamped `phase-two-report` in web-ready Markdown with the session front matter, accessible unrendered Mermaid, reciprocal citation anchors and no private information. Report any decisions made without maintainer guidance. Keep version files and release tooling unchanged. Stop at the phase-two acceptance gate for maintainer review.

[Return to navigation](#navigation)

<a id="resources"></a>
## Resources

- [Original plan and kickoff](2026-12-01--21-27-09-ansible-role-caddy-filesystem-and-process-isolation-plan-and-kickoff.md)
- [Phase-one report](2026-12-01--21-57-45-ansible-role-caddy-filesystem-and-process-isolation-phase-one-report.md)
- [Session naming convention](README.md)
- [Caddy service documentation](https://caddyserver.com/docs/running)
- [Robert de Bock role catalogue upstream](https://robertdebock.nl/ansible.html)

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-published-baseline"></a>steelcj. (2026a, December 2). *ansible-role-caddy: VERSION* [Repository file]. GitHub. https://github.com/steelcj/ansible-role-caddy/blob/main/VERSION

[Return to citation](#cite-published-baseline)

<a id="ref-published-changelog"></a>steelcj. (2026b, December 2). *ansible-role-caddy: CHANGELOG* [Repository file]. GitHub. https://github.com/steelcj/ansible-role-caddy/blob/main/CHANGELOG.md

[Return to citation](#cite-published-baseline)

<a name="apa-systemd-reference"></a>systemd. (n.d.). *systemd.exec* [Manual page, version 257]. https://www.freedesktop.org/software/systemd/man/257/systemd.exec.html

[Return to citation](#apa-systemd-citation)

<a name="apa-phase-one-reference"></a>Universal Cake. (2026, December 1). *Filesystem and process isolation for ansible-role-caddy, phase one report* (Version 0.1.0) [Internal development record]. [Original](2026-12-01--21-57-45-ansible-role-caddy-filesystem-and-process-isolation-phase-one-report.md).

[Return to citation](#apa-phase-one-citation)

[Return to navigation](#navigation)

<a id="license"></a>
## License

This code documentation follows the repository's Apache-2.0 license, consistent with the preceding phase report. See the repository's LICENSE file. Prepared with AI assistance from ChatGPT (OpenAI).

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

| Version | Date | Change |
| :--- | :--- | :--- |
| 0.1.1 | 2026-12-02 | Rebased kickoff on published v0.2.3; retained acceptance gates and recorded documentation reconciliation. |
| 0.1.0 | 2026-12-02 | Initial phase-two prompt with phase-one entry gate, proposed cumulative process profile and validation requirements. |

[Return to navigation](#navigation)
