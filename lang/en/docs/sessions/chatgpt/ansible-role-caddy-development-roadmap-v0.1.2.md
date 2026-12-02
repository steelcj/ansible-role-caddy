---
dc:title: "Ansible Role Caddy: Development Roadmap and Service Hardening Plan"
dc:creator: "Christopher Steel"
dc:contributor: "GPT-6.2 (OpenAI)"
dc:description: "Current development status of steelcj.caddy v0.2.1, validation evidence, and an incremental roadmap for configurable systemd service hardening and production promotion."
dc:subject:
  - ansible
  - caddy
  - molecule
  - incus
  - systemd
  - service hardening
  - mcspf
dc:identifier: ansible-role-caddy-development-roadmap
dc:language: en
dc:format: text/markdown
dcterms:created: "2026-12-01"
dcterms:modified: "2026-12-01"
dcterms:version: "0.1.0"
dcterms:rightsHolder: "Christopher Steel"
dc:rights: "SPDX-License-Identifier: AGPL-3.0-or-later"
sat:language_bcp47: en
sat:uuid: ""
sat:version_at_creation: "0.1.0"
sat:migration_status: pre-sat
sat:changelog:
  - version: "0.1.1"
    date: "2026-12-01"
    notes: "Initial roadmap reflecting role version 0.2.1, local test evidence and proposed hardening milestones."
---

# Ansible Role Caddy: Development Roadmap and Service Hardening Plan

**Document version:** 0.1.0  
**Current role version:** 0.2.1  
**Role:** `steelcj.caddy`  
**Reference platform:** Debian 13 (trixie)  
**Status:** Development draft  
**Date:** December 1, 2026

## Purpose

We are developing a minimal, secure, reusable Caddy service foundation for the Modular Cross-Distribution System Provisioning Framework (MCSPF). The role installs and manages Caddy independently of website configuration and content publishing. The current release has passed functional regression testing in a local Incus container. The next milestone is configurable systemd service hardening, followed by validation of the effective security controls in an Incus virtual machine.

The document version is independent of the role version. The release history supplied by the maintainer takes precedence over earlier proposed version numbers. Future release numbers remain unassigned until their scope is determined.

<a id="development-flowchart"></a>

## Development flowchart

The chart identifies the current milestone, proposed development sequence and production validation gate. Select a node to navigate to its corresponding section. The text navigation below provides an equivalent alternative where Mermaid rendering or interactive links are unavailable.

~~~mermaid
flowchart TD
    accTitle: Caddy role development roadmap
    accDescr: Completed service foundation and repository updates lead to verified static website tests. The next stages are configurable systemd hardening, VM and reboot tests, secure baseline integration, distribution expansion and authorized production promotion.

    BASE["v0.1.0: Functional service foundation"]
    REPO["v0.2.0: Repository and release management"]
    CURRENT["v0.2.1: Functional regression tests"]
    HARD["Configurable systemd service hardening"]
    VM["Incus VM and reboot validation"]
    SEC["Secure baseline and Foomuuri integration"]
    DIST["Additional distribution support"]
    GATE{"Production requirements satisfied?"}
    FIX["Investigate and remediate"]
    PROD["v1.0.0 target: Production-validated foundation"]

    BASE --> REPO --> CURRENT --> HARD --> VM --> SEC --> DIST --> GATE
    GATE -->|Yes, with authorization| PROD
    GATE -->|No| FIX --> HARD

    click BASE "#development-roadmap" "Go to the release history"
    click REPO "#development-roadmap" "Go to the release history"
    click CURRENT "#validation-evidence" "Go to current validation evidence"
    click HARD "#service-hardening" "Go to service hardening"
    click VM "#testing-architecture" "Go to the testing architecture"
    click SEC "#secure-baseline" "Go to secure baseline integration"
    click DIST "#distribution-support" "Go to distribution support"
    click GATE "#production-promotion" "Go to production promotion criteria"
    click FIX "#service-hardening" "Go to the remediation process"
    click PROD "#production-promotion" "Go to production promotion"

    classDef complete fill:#dcfce7,stroke:#15803d,color:#14532d,stroke-width:2px
    classDef current fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:3px
    classDef proposed fill:#f3e8ff,stroke:#7e22ce,color:#581c87,stroke-width:2px
    classDef decision fill:#fef3c7,stroke:#b45309,color:#78350f,stroke-width:2px
    classDef remediation fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d,stroke-width:2px
    class BASE,REPO complete
    class CURRENT current
    class HARD,VM,SEC,DIST,PROD proposed
    class GATE decision
    class FIX remediation
~~~

### Text navigation

- [Development roadmap](#development-roadmap)
- [Validation evidence](#validation-evidence)
- [Configurable systemd service hardening](#service-hardening)
- [Incus testing architecture](#testing-architecture)
- [Secure baseline and Foomuuri integration](#secure-baseline)
- [Additional distribution support](#distribution-support)
- [Production promotion](#production-promotion)
- [Next actions](#next-actions)
- [Resources](#resources)
- [References](#references)

<a id="development-roadmap"></a>

## Development roadmap

| Role version | Objective | Status |
| --- | --- | --- |
| 0.1.0 | Functional service foundation | Validated |
| 0.2.0 | Repository and release-management updates | Existing |
| 0.2.1 | Improved tests, HTML websites, browser access, canonical formatting | Automated verification passed |
| TBD | Configurable systemd service hardening | Next milestone |
| TBD | Incus VM scenario and reboot validation | Proposed |
| TBD | Secure baseline and Foomuuri integration | Proposed |
| TBD | Additional distribution support | Proposed |
| 1.0.0 (target) | Production-validated service foundation | Future |

The milestone order is a proposed plan, not an assertion that the future features have been implemented. Version 1.0.0 is a target rather than a scheduled release.

[Return to the development flowchart](#development-flowchart)

<a id="validation-evidence"></a>

## Validation evidence

### Automated regression testing

The successful Molecule run reported the following verification recap after the site-template correction. <a id="cite-recap"></a>[Molecule verification transcript (Steel, 2026c)](#ref-recap).

~~~text
caddy-molecule-debian13 : ok=103 changed=6 unreachable=0 failed=0 skipped=2 rescued=1 ignored=0
Return code: 0
~~~

| Check | Evidence or status |
| --- | --- |
| Ansible syntax, convergence and idempotence | Passed |
| Static HTML websites, independent assets and HTTP 404 responses | Verification scenario passed |
| Controller-side HTTP access | Verification scenario passed |
| Intentional invalid-configuration rejection | Expected rescued failure |
| Graceful configuration reload | Verification scenario passed |
| Fresh container creation during this run | Skipped because an instance already existed |
| Final container and proxy removal during this run | Intentionally bypassed using `--destroy=never` |

The `changed=6` in the verification recap reflects deliberate configuration manipulation by the test. The single rescued failure is the expected negative test, not an unresolved provisioning failure. The successful idempotence action is separate from the verification recap.

### Browser access and trust boundary

The browser-testing record shows an Incus proxy named `caddy-browser` with `bind: host`, `nat: "false"`, and both endpoints set to `tcp:127.0.0.1:8080`. It also records a workstation listener on `127.0.0.1:8080`. <a id="cite-browser"></a>[Steel (2026b)](#ref-browser).

~~~mermaid
flowchart TD
    accTitle: Local Caddy website testing boundary
    accDescr: The workstation browser sends requests through a loopback-only Incus proxy to Caddy in the Debian container. Hostname routing selects independent document roots. The administration API is separate and not forwarded.

    subgraph HOST["Workstation"]
        BROWSER["Browser: first.example.test or second.example.test"]
        PROXY["Incus proxy: 127.0.0.1:8080"]
        BROWSER --> PROXY
    end
    subgraph CT["Incus Debian 13 container"]
        HTTP["Caddy HTTP: 127.0.0.1:8080"]
        FIRST["First site: /srv/www/first.example.test"]
        SECOND["Second site: /srv/www/second.example.test"]
        ADMIN["Admin API: 127.0.0.1:2019, not forwarded"]
        HTTP --> FIRST
        HTTP --> SECOND
    end
    PROXY --> HTTP
    classDef host fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef site fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef restricted fill:#fef3c7,stroke:#b45309,color:#78350f
    class BROWSER,PROXY,HTTP host
    class FIRST,SECOND site
    class ADMIN restricted
~~~

The administration API is not a website and must not be forwarded by the browser proxy. Browser test screenshots are referenced in the original record using local Typora paths; the image files themselves were not supplied for independent inspection. The recorded proxy and listener command outputs are available as text evidence.

### Outstanding lifecycle validation

The clean container lifecycle should be tested without `--destroy=never` so that both creation and destruction are exercised. Confirm that the disposable instance and its proxy listener are absent after the run. No completed clean-lifecycle transcript has yet been supplied.

~~~bash
molecule destroy
incus list
molecule test
incus list
ss -ltnp 'sport = :8080'
~~~

These commands are intended for the local disposable test scenario, not a production host. The final listener check should show that the test proxy is gone, assuming no unrelated service has subsequently occupied port 8080.

[Return to the development flowchart](#development-flowchart)

<a id="service-hardening"></a>

## Configurable systemd service hardening

### Motivation

The original Debian 13 container inspection recorded Caddy 2.6.2, Debian package revision `2.6.2-12+deb13u1`, a systemd exposure score of 8.8, a non-root service identity, and `CAP_NET_BIND_SERVICE` in the effective capability set. The same inspection recorded an LXC-generated service drop-in that relaxes certain systemd settings, including `NoNewPrivileges`. <a id="cite-observations"></a>[Steel (2026a)](#ref-observations).

The exposure score measures systemd sandboxing rather than establishing the existence of an exploitable Caddy vulnerability. Container and VM results must be interpreted in their respective isolation contexts. We should verify effective controls rather than optimize the score alone.

### Design objectives

- Preserve the package-maintained systemd unit and dedicated service account.
- Introduce an independently managed, configurable service hardening drop-in.
- Apply the `0027` service umask, consistent with the secure baseline.
- Minimize Linux capabilities and unnecessary access to kernel resources.
- Restrict filesystem writes while preserving required Caddy state and authorized logs.
- Preserve automatic HTTPS, certificate renewal, static file serving and graceful reloads.
- Maintain role idempotence and preserve unprivileged Incus isolation.
- Verify actual runtime restrictions and document exceptions.

The proposed role-managed configuration location is `/etc/systemd/system/caddy.service.d/99-hardening.conf`. The precise filename, variable interface, default enablement policy and rollback mechanism remain design decisions. The candidate settings in the earlier observations are not yet a tested policy. Changing systemd sandboxing or process capabilities generally requires restarting the service; a Caddy configuration reload alone is not sufficient to apply those restrictions.

### Implementation and validation flow

~~~mermaid
flowchart TD
    accTitle: Incremental systemd service hardening
    accDescr: Starting from the working role, audit effective privileges, define a policy, implement a drop-in, run container regression tests and remediate failures. Successful container tests proceed to VM validation, with a further remediation loop before accepting the hardened service.

    BASE["v0.2.1: Working foundation"]
    AUDIT["Review effective service privileges"]
    DESIGN["Define configurable hardening policy"]
    IMPLEMENT["Implement systemd drop-in"]
    TEST["Run Incus container regression tests"]
    CHECK{"Container tests pass?"}
    FIX["Investigate and remediate"]
    VM["Validate in an Incus VM"]
    VCHECK{"VM security and functional tests pass?"}
    READY["Validated hardened service candidate"]

    BASE --> AUDIT --> DESIGN --> IMPLEMENT --> TEST --> CHECK
    CHECK -->|No| FIX --> DESIGN
    CHECK -->|Yes| VM --> VCHECK
    VCHECK -->|No| FIX
    VCHECK -->|Yes| READY

    classDef complete fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef work fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef decision fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef remediation fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef virtual fill:#f3e8ff,stroke:#7e22ce,color:#581c87
    class BASE,READY complete
    class AUDIT,DESIGN,IMPLEMENT,TEST work
    class CHECK,VCHECK decision
    class FIX remediation
    class VM virtual
~~~

### Proposed acceptance criteria

| Requirement | Expected result |
| --- | --- |
| Package unit preservation | The package-maintained unit is not replaced. |
| Configuration management | The managed drop-in is reproducible, configurable and idempotent. |
| Runtime privileges | Effective user, capabilities, umask and applicable sandbox controls match the approved policy. |
| Filesystem access | Caddy reads approved content and writes only where required. |
| Functional regressions | Existing HTML, static asset, routing, negative configuration and reload tests pass. |
| TLS operation | Certificate issuance and renewal are tested under the intended policy. |
| Container compatibility | No privileged container or weakened Incus isolation is introduced to improve the score. |
| Recovery | A failed hardening change has a documented recovery path. |
| VM validation | Effective controls and service persistence are independently verified after reboot. |

The criteria are proposed development requirements, not results already obtained.

[Return to the development flowchart](#development-flowchart)

<a id="testing-architecture"></a>

## Incus testing architecture

We retain the existing fast local Incus container scenario and introduce a complementary Incus VM scenario for controls that depend on a separate kernel or a conventional systemd environment. Both test paths contribute to the evidence required for production promotion.

~~~mermaid
flowchart TD
    accTitle: Complementary container and virtual machine testing
    accDescr: The Caddy role is tested using Incus containers for rapid regression testing and Incus virtual machines for effective service hardening, reboot, firewall and TLS tests. Both paths contribute to a production promotion candidate.

    ROLE["steelcj.caddy"]
    CT["Incus container: rapid regression testing"]
    VM["Incus virtual machine: system and security validation"]
    CTTEST["Syntax, convergence, idempotence, rejection and website routing"]
    VMTEST["Systemd hardening, reboot persistence, firewall and TLS"]
    BOTH{"Both required test paths pass?"}
    FIX["Remediation and regression testing"]
    READY["Production promotion candidate"]

    ROLE --> CT --> CTTEST --> BOTH
    ROLE --> VM --> VMTEST --> BOTH
    BOTH -->|No| FIX --> ROLE
    BOTH -->|Yes| READY

    classDef container fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef vm fill:#f3e8ff,stroke:#7e22ce,color:#581c87
    classDef gate fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef ready fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef remediation fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class CT,CTTEST container
    class VM,VMTEST vm
    class BOTH gate
    class READY ready
    class FIX remediation
~~~

| Test domain | Incus container | Incus VM |
| --- | --- | --- |
| Syntax, convergence and idempotence | Existing primary scenario | Repeat for parity |
| HTML websites and configuration rejection | Existing primary scenario | Repeat for parity |
| Service privileges and sandboxing | Inspect supported effective settings | Primary validation environment |
| Reboot persistence | Useful supplementary check | Primary validation environment |
| Firewall integration and external TLS | Not established | Proposed controlled validation |

[Return to the development flowchart](#development-flowchart)

<a id="secure-baseline"></a>

## Secure baseline and Foomuuri integration

The role remains a service foundation, not a complete secure-host provisioning solution. Integration with the inherited secure baseline and Foomuuri is a separate milestone. The multisite customization describes these responsibilities and the separation of website management from service installation. <a id="cite-customization"></a>[Steel (2026d)](#ref-customization).

Preserve hardened SSH access, existing firewall policy, administrative accounts and other baseline controls. Permit public HTTP and HTTPS only through explicit authorization, with UDP 443 considered separately for HTTP/3. Keep the Caddy administration endpoint local. Website lifecycle management remains the responsibility of a separate `steelcj.caddy_sites` role or equivalent independently managed component.

[Return to the development flowchart](#development-flowchart)

<a id="distribution-support"></a>

## Additional distribution support

Debian 13 remains the reference platform. Additional distributions are proposed, not claimed as supported. Each new platform requires verification of package provenance, systemd behaviour, file permissions, mandatory access controls, service lifecycle and functional regression tests. The role should retain distribution-specific implementation details behind a consistent interface wherever practical.

[Return to the development flowchart](#development-flowchart)

<a id="production-promotion"></a>

## Production promotion

The target of version 1.0.0 is a production-validated service foundation. Promotion is not automatic after a successful Molecule run. Required evidence includes clean test lifecycle completion, effective service hardening, reboot persistence, secure baseline integration, controlled network exposure, TLS certificate issuance and renewal, and documented recovery procedures. Supported distributions should be explicitly identified. Production promotion requires authorization.

[Return to the development flowchart](#development-flowchart)

<a id="next-actions"></a>

## Next actions

- [ ] Preserve the current v0.2.1 release and its test evidence.
- [ ] Record a clean container creation and destruction test, including proxy cleanup.
- [ ] Obtain the actual v0.2.1 repository archive as the baseline for the next patch.
- [ ] Review effective systemd service settings and define the configurable hardening policy.
- [ ] Implement and review the hardening changes as an incremental Git-compatible patch.
- [ ] Run the existing container regression scenario, then establish the Incus VM scenario.
- [ ] Record test outcomes and assign a new role version only after the release scope is agreed.

No repository modifications, hardening changes or new version tags are performed by this document.

[Return to the development flowchart](#development-flowchart)

<a id="resources"></a>

## Resources

### Project records

- [Caddy v0.1.0 observations](#ref-observations)
- [Incus browser testing record](#ref-browser)
- [Molecule verification transcript](#ref-recap)
- [MCSPF Caddy multisite customization](#ref-customization)

### Technical documentation for implementation

The following are suggested implementation resources, not newly researched evidence for the current test results.

- [Caddy documentation](https://caddyserver.com/docs/)
- [Caddy automatic HTTPS](https://caddyserver.com/docs/automatic-https)
- [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
- [systemd-analyze](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)
- [Incus documentation](https://linuxcontainers.org/incus/docs/main/)
- [Molecule documentation](https://ansible.readthedocs.io/projects/molecule/)
- [Mermaid flowcharts](https://mermaid.js.org/syntax/flowchart.html)

[Return to the development flowchart](#development-flowchart)

<a id="references"></a>

## References

The project records below are local or unpublished sources supplied in the development conversation. Public URLs are not assigned to them. The filenames identify the source documents so they can be located in the project repository or conversation archive.

<a id="ref-observations"></a>Steel, C. (2026a, December 1). *Ansible role Caddy v0.1.0 observations* [Unpublished project record]. `ansible-role-caddy-v0.1.0-observations-with-flowchart.md`.

[Return to citation](#cite-observations)

<a id="ref-browser"></a>Steel, C. (2026b, December 1). *Testing Incus container test sites* (Version 0.1.0) [Unpublished test record]. `testing-incus-container-test-sites-v0.1.0.md`.

[Return to citation](#cite-browser)

<a id="ref-recap"></a>Steel, C. (2026c, December 1). *Molecule verification transcript following the site-template correction* [Unpublished command output supplied in the development conversation].

[Return to citation](#cite-recap)

<a id="ref-customization"></a>Steel, C. (2026d, November 25). *MCSPF customization: Caddy multisite web server* (Version 0.1.0) [Development draft]. `customization--caddy-multisite-v0.1.0.md`.

[Return to citation](#cite-customization)

[Return to the development flowchart](#development-flowchart)

## License

Copyright 2026 Christopher Steel. Prepared with AI assistance from GPT-6.2 (OpenAI). This draft follows the documentation licensing convention of the supplied MCSPF customization: [GNU Affero General Public License v3.0 or later](https://www.gnu.org/licenses/agpl-3.0.html). SPDX-License-Identifier: AGPL-3.0-or-later. This does not change the software role's license.

## Changelog

| Document version | Date | Status | Notes |
| --- | --- | --- | --- |
| 0.1.0 | 2026-12-01 | Development draft | Initial roadmap reflecting role v0.2.1, current validation evidence, hardening objectives and complementary Incus testing. |
