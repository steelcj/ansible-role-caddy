---
title: Filesystem and process isolation for ansible-role-caddy, Phase Two Report
description: Process isolation implementation, successful local Molecule lifecycle, measured exposure and remaining enforcement evidence.
version: 0.1.1
status: provisional
date: 2026-12-02
language: en-CA
---

# Process isolation for ansible-role-caddy, Phase Two Report

The maintainer confirmed the successful v0.2.3 lifecycle on 2026-12-02. This satisfies the agreed entry gate, although the detailed action recap was not supplied. The archived baseline is `VERSION=0.2.3`, commit `1f97b7e7c88b42d3e82403e9d05f7d456fb01229`. The archive has an unrelated nested `uc-contracts` extraction conflict and an untracked revised kickoff; neither is included in the patch. The tracked role files were checked against HEAD. The previous measured exposure score is 6.2 MEDIUM. On 2026-12-02 the maintainer supplied a successful complete Molecule run with a new score of 5.7 MEDIUM. Exposure scores are not measures of actual vulnerability probability.

<a id="navigation"></a>
## Navigation

~~~mermaid
flowchart TD
    accTitle: Process isolation acceptance
    accDescr: Start at accepted v0.2.3, apply and verify the process profile, record the successful container lifecycle, then review remaining enforcement evidence before VM validation.
    A["v0.2.3 lifecycle confirmed"] --> B["Process profile patch"] --> C["Static checks passed"] --> D["Container lifecycle passed: 5.7"] --> E{"Acceptance gates met?"}
    E -->|No| F["Investigate and remediate"] --> D
    E -->|Yes| G["Maintainer release decision"] --> H["Incus VM scenario"] --> I["Kernel and device protection"]
    classDef complete fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef current fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef future fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class A,B,C,D complete
    class E,F current
    class G,H,I future
    click A href "#baseline" "Baseline"
    click B href "#implementation" "Implementation"
    click C href "#validation" "Validation"
    click D href "#testing" "Local testing"
    click E href "#validation" "Acceptance"
    click F href "#testing" "Local testing"
    click G href "#next" "Next milestone"
    click H href "#next" "Next milestone"
    click I href "#next" "Next milestone"
~~~

Text alternative: the accepted v0.2.3 baseline precedes the process patch and static checks. The full container lifecycle passed. Review remaining evidence and limitations before the maintainer release decision and VM testing. Direct navigation: [Baseline](#baseline), [Implementation](#implementation), [Validation](#validation), [Local testing](#testing), [Next milestone](#next), [Resources](#resources), [References](#references).

<a id="baseline"></a>
## Baseline and consultation

The phase-one report and revised phase-two prompt establish the ownership and scope. Reuse the recorded consultation of Robert de Bock's `systemd` and `service` roles; no new external role dependency is required, and no new upstream review of those roles is claimed. The Caddy role retains ownership of the service-specific drop-in and does not manage host-wide policy. The maintainer confirmed lifecycle success; do not invent a task recap. No version bump is proposed in the patch.

[Return to navigation](#navigation)

<a id="implementation"></a>
## Implementation

~~~yaml
caddy_hardening_state: present
caddy_hardening_profile: process
~~~

The existing default state `unmanaged` and profile `initial` are unchanged. The process profile inherits filesystem isolation and adds the following to the existing managed drop-in:

~~~ini
RestrictSUIDSGID=true
RestrictRealtime=true
LockPersonality=true
SystemCallArchitectures=
SystemCallArchitectures=native
~~~

Reset the architecture list before selecting the native ABI to avoid retaining earlier entries. The role checks the loaded settings, with native or recognized normalized native architecture representation, then records actual process status. These directives use platform-dependent mechanisms; `NoNewPrivileges` is not explicitly changed. Loaded properties and seccomp counts are not proof that individual operations are denied <a id="cite-exec"></a>([systemd, n.d.](#ref-exec)). The Debian 13 systemd source exposes the loaded architecture list separately from process enforcement <a id="cite-dbus"></a>([systemd, 2024](#ref-dbus)). No package unit or Incus-generated drop-in is changed. Existing recovery logic remains intact.

The scenario selects `process`, retains prior regression tests, checks unmanaged state and downgrade/reapplication, reports transient-unit startup for each individual directive and compares a harmless setuid-bit operation in paired disposable test units. The test uses an empty, never-executed temporary file and cleans it up. If the control also denies the operation, attribution is inconclusive. The transient units approximate the Caddy policy but are not the Caddy process. Realtime, personality and non-native ABI denial are not independently proven by this implementation.

[Return to navigation](#navigation)

<a id="validation"></a>
## Validation and acceptance

| Check | Result |
| :--- | :--- |
| YAML parsing and duplicate keys | 17 files passed |
| Conditional data types | 153 entries passed |
| Existing profile rendering | Both byte-identical with baseline in Jinja test |
| Cumulative process rendering | Passed |
| Synthetic process assertion expressions | Passed with Jinja equivalents, not Ansible runtime |
| Harmless probe script | Python compilation and ordinary execution passed, not a systemd policy test |
| Patch applicability | Checked against tracked baseline |
| Ansible syntax | Successful in maintainer Molecule run |
| Ansible lint | No result supplied |
| Molecule convergence, idempotence and verification | Successful in maintainer run |
| Final destruction and instance ownership check | Successful in maintainer run |
| Independent host proxy cleanup check | Not supplied |
| Individual directive denial | Paired SUID probe included; attribution message not supplied. Other three denial probes deferred. |
| Deliberate hardening activation failure recovery | Outstanding |
| Exposure score | 5.7 MEDIUM; no numerical threshold |

### Maintainer runtime results

The maintainer supplied the following recap on 2026-12-02. The relevant output is transcribed without workstation paths.

~~~text
caddy-molecule-debian13: ok=363 changed=14 unreachable=0 failed=0 skipped=38 rescued=1 ignored=0
Return code: 0
Overall exposure level for caddy.service: 5.7 MEDIUM
localhost: ok=5 changed=2 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
Return code: 0
Molecule executed 1 scenario (1 successful)
default: actions=9 successful=8 disabled=0 skipped=0 missing=0 failed=0
~~~

The detailed action list reports successful dependency, initial destroy, syntax, create, prepare, converge, idempotence, verify and final destroy. The aggregate successful counter is eight despite nine successful action lines; no failed action is reported. The cause of the counter difference is not established. The destroy play verifies the ownership marker `steelcj.caddy`, deletes the disposable instance and empties the instance configuration. Independent host-side listener cleanup was not shown. The verification changed count reflects the verification phase, not the independently successful idempotence phase. The one rescue is consistent with the expected invalid configuration test but its task details were not supplied.

| Milestone | Exposure score | Classification |
| :--- | ---: | :--- |
| Functional baseline | 8.8 | EXPOSED |
| v0.2.2 initial hardening | 6.4 | MEDIUM |
| v0.2.3 filesystem isolation | 6.2 | MEDIUM |
| Unreleased process isolation | 5.7 | MEDIUM |

The score fell by 0.5 points in phase two (8.1% relative to 6.2) and by 3.1 points overall (35.2% relative to 8.8). These are changes in the assessment score, not estimates of reduced risk.

### Remaining evidence and release scope

The full container regression and destruction lifecycle passed. The recap does not contain the individual SUID attribution message, live NoNewPrivs value, seccomp filter counts or individual property outputs. The paired test can pass when both control and restricted units deny SUID creation, so a successful recap alone does not establish attribution. Independent realtime, personality and non-native ABI denial tests remain deferred. Deliberate hardening activation failure recovery remains outstanding. Record these limitations explicitly if the maintainer accepts a container-compatible process profile for release; do not claim that all controls are proven. VM validation is the next planned increment, not a completed gate.

[Return to navigation](#navigation)

<a id="testing"></a>
## Local testing

~~~bash
git apply --check ~/Downloads/ansible-role-caddy-v0.2.3-process-isolation.patch
git apply ~/Downloads/ansible-role-caddy-v0.2.3-process-isolation.patch
molecule destroy
molecule test --destroy=never
~~~

After a successful run, inspect the live service:

~~~bash
incus exec caddy-molecule-debian13 -- systemctl show caddy.service -p RestrictSUIDSGID -p RestrictRealtime -p LockPersonality -p SystemCallArchitectures -p NoNewPrivileges
incus exec caddy-molecule-debian13 -- sh -c 'grep -E "^(Umask|Uid|Gid|Cap|NoNewPrivs|Seccomp)" /proc/$(systemctl show -p MainPID --value caddy.service)/status'
incus exec caddy-molecule-debian13 -- systemd-analyze security caddy.service
~~~

The complete lifecycle recap is now recorded above; the container was destroyed. Do not recreate it solely to repeat a successful lifecycle. If the saved detailed log exists, retain the individual test messages, especially the SUID attribution and live process status. Check that the scenario-owned proxy listener is gone independently, if not already checked. Do not weaken container isolation to obtain a pass. On activation failure the role attempts to restore its previous drop-in and restart; inspect the journal and report failures. Runtime evidence comes from the maintainer’s local run; no actual Ansible, Incus, systemd service or Molecule run was performed by the report author.

[Return to navigation](#navigation)

<a id="next"></a>
## Next milestone

After maintainer review of the successful lifecycle and remaining enforcement limitations, create a separate `debian13-vm` Molecule scenario, retaining the existing container scenario. This is the maintainer-agreed ordering before kernel and device protection. VM provisioning, reboot, low-port binding, TLS and recovery remain future gates. The maintainer decides release numbering and publication. Document timestamp uses the execution environment clock in America/Toronto, not the maintainer workstation clock.

[Return to navigation](#navigation)

<a id="resources"></a>
## Resources

- [Phase one report](2026-12-01--21-57-45-ansible-role-caddy-filesystem-and-process-isolation-phase-one-report.md)
- [Phase two prompt](2026-12-02--11-58-51-ansible-role-caddy-filesystem-and-process-isolation-phase-two-prompt.md)
- [Session naming convention](README.md)

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-exec"></a>systemd. (n.d.). *systemd.exec* (Version 257) [Manual page]. https://www.freedesktop.org/software/systemd/man/257/systemd.exec.html

[Return to citation](#cite-exec)

<a id="ref-dbus"></a>systemd. (2024). *dbus-execute.c* (Version 257) [Source code]. GitHub. https://github.com/systemd/systemd/blob/v257/src/core/dbus-execute.c

[Return to citation](#cite-dbus)

[Return to navigation](#navigation)

## License

Apache-2.0, consistent with the repository license.

## Changelog

| Version | Date | Change |
| :--- | :--- | :--- |
| 0.1.1 | 2026-12-02 | Recorded successful maintainer lifecycle, exposure 5.7, ownership-checked destruction and outstanding enforcement evidence. |
| 0.1.0 | 2026-12-02 | Initial implementation report and pending runtime acceptance checks. |
