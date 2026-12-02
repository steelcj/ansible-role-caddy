---
dc:title: "Ansible Role Caddy: Systemd Hardening Next Steps"
dc:creator: "Christopher Steel"
dc:contributor: "GPT-6.2 (OpenAI)"
dc:description: "Prerequisites, proposed design principles, development workflow and deliverables for configurable systemd service hardening of steelcj.caddy."
dc:subject:
  - ansible
  - caddy
  - systemd
  - service hardening
  - incus
  - molecule
  - mcspf
dc:identifier: ansible-role-caddy-systemd-hardening-next-steps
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
  - version: "0.1.0"
    date: "2026-12-01"
    notes: "Initial implementation preparation checklist and proposed hardening workflow for role v0.2.1."
---

# Ansible Role Caddy: Systemd Hardening Next Steps

**Document version:** 0.1.0  
**Current role version:** 0.2.1  
**Role:** `steelcj.caddy`  
**Reference platform:** Debian 13 (trixie)  
**Status:** Proposed implementation plan

## Purpose

We are ready to begin configurable systemd service hardening while preserving the working Caddy service foundation and the existing local Incus functional regression tests. This document identifies the information required from the maintainer, the proposed implementation process and the expected deliverables. It complements the <a id="cite-roadmap"></a>[development roadmap (Steel, 2026a)](#ref-roadmap).

The only essential new input is an archive of the current `ansible-role-caddy` v0.2.1 repository. Future role version numbers remain unassigned until the scope of a release is agreed.

<a id="development-flowchart"></a>

## Development flowchart

The chart illustrates the proposed incremental development process. Select a node to navigate to the corresponding section. Equivalent text links are provided below the chart for environments without interactive Mermaid support.

~~~mermaid
flowchart TD
    accTitle: Caddy service hardening development workflow
    accDescr: Obtain the current repository archive, define a configurable hardening policy, implement a systemd drop-in and validate it through functional regression testing. Failed tests return to policy review. Successful tests proceed to effective security assessment and a release candidate.

    A["v0.2.1: Working foundation and repository archive"]
    B["Configurable hardening policy"]
    C["Ansible-managed systemd drop-in"]
    D["Validate service configuration"]
    E["Functional regression tests"]
    F{"All required tests pass?"}
    G["Investigate and remediate"]
    H["Compare effective security controls"]
    I["Release candidate"]

    A --> B --> C --> D --> E --> F
    F -->|No| G --> B
    F -->|Yes| H --> I

    click A "#prerequisites" "Go to prerequisites"
    click B "#design-principles" "Go to design principles"
    click C "#implementation" "Go to implementation"
    click D "#implementation" "Go to implementation and validation"
    click E "#regression-testing" "Go to regression testing"
    click F "#regression-testing" "Go to regression testing and acceptance"
    click G "#regression-testing" "Go to remediation"
    click H "#security-assessment" "Go to security assessment"
    click I "#deliverables" "Go to deliverables"

    classDef foundation fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef development fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef remediation fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class A,I foundation
    class B,C,D,E,H development
    class F decision
    class G remediation
~~~

### Text navigation

- [Prerequisites](#prerequisites)
- [Design principles](#design-principles)
- [Proposed implementation](#implementation)
- [Regression testing and remediation](#regression-testing)
- [Effective security assessment](#security-assessment)
- [Proposed deliverables](#deliverables)
- [Resources](#resources)
- [References](#references)

<a id="prerequisites"></a>

## Prerequisites

### Essential input from the maintainer

- [ ] Provide a `tar.gz` archive of the current `ansible-role-caddy` v0.2.1 repository.

The supplied repository becomes the authoritative implementation baseline. Changes will be delivered as Git-compatible patches rather than replacement repositories. Existing repository organization, release-management infrastructure and version files will be preserved. Do not include secrets, private keys or credentials in the archive.

### Useful but not essential: clean Molecule lifecycle test

- [ ] If not already completed, execute and record a clean Molecule lifecycle test from the role repository.

~~~bash
molecule destroy
molecule test
~~~

Omit `--destroy=never` for this test. Verify that the disposable instance and its local browser proxy are created and removed correctly, in addition to successful convergence, idempotence and functional verification. The existing <a id="cite-browser"></a>[Incus browser testing record (Steel, 2026c)](#ref-browser) documents local access and the loopback-only proxy; a completed clean lifecycle is not yet documented in that record.

### Useful but not essential: Incus virtual machine support

- [ ] Record the following outputs from the controller in preparation for the later Incus VM testing milestone.

~~~bash
ls -l /dev/kvm
incus version
incus list
~~~

These commands provide preliminary information about virtualization support and the Incus environment. They do not by themselves establish that a virtual machine can be launched successfully. An actual VM test will be required at the appropriate milestone.

### Evidence already available

The <a id="cite-observations"></a>[Caddy observations record (Steel, 2026b)](#ref-observations) contains the original systemd exposure assessment, effective service configuration, process capabilities, Debian package provenance and expanded Incus configuration. There is no need to collect these again before providing the repository archive. A fresh baseline measurement may still be appropriate when comparing the implementation against the current version.

[Return to the development flowchart](#development-flowchart)

<a id="design-principles"></a>

## Design principles

| Principle | Proposed implementation |
| --- | --- |
| KISS | Minimal additional tasks and variables. |
| Configurable | Hardening controlled through role defaults. |
| Reversible | Ability to remove the managed hardening policy. |
| Least privilege | Restrict unnecessary Linux capabilities. |
| Restrictive permissions | Service-level umask of `0027`. |
| Package integrity | Preserve the package-maintained systemd unit. |
| Compatibility | Respect Incus container restrictions. |
| Idempotence | No unnecessary service restarts. |
| Resilience | Recovery from unsuccessful hardening changes. |
| Portability | Avoid unnecessary Debian-specific implementation. |
| Validation | Extend existing Molecule regression tests. |

[Return to the development flowchart](#development-flowchart)

<a id="implementation"></a>

## Proposed implementation

Introduce a configurable, independently managed systemd drop-in rather than replacing the package-maintained service. The hardening configuration should be reversible, validated before activation where practical, and tested against actual Caddy operation. The exact variable interface, default enablement policy, directive set and recovery mechanism will be determined after examining the v0.2.1 repository.

Preserve the existing configuration validation, graceful reload, local administration interface and website-independent service foundation. Service hardening changes may require a restart to take effect; unchanged configurations must not trigger unnecessary restarts. Do not weaken Incus isolation simply to improve the systemd exposure score.

[Return to the development flowchart](#development-flowchart)

<a id="regression-testing"></a>

## Regression testing and remediation

Extend the existing Molecule scenario to verify functionality and effective service restrictions. Maintain the previously validated independent HTML websites, static assets, HTTP 404 responses, controller-side HTTP access, deliberate invalid-configuration rejection and graceful Caddy reload. Preserve idempotence and test the ability to remove the managed hardening policy.

If a proposed restriction causes a failure, investigate the cause and revise the policy before proceeding. Distinguish an expected negative test from an unexpected provisioning or verification failure. Validate additional requirements, including reboot persistence and public HTTPS certificate lifecycle, at the appropriate later milestones rather than treating local HTTP tests as evidence that they are satisfied.

[Return to the development flowchart](#development-flowchart)

<a id="security-assessment"></a>

## Effective security assessment

Compare the service configuration and effective runtime restrictions before and after implementing hardening. The existing observation of `8.8 EXPOSED` is a systemd sandboxing assessment inside an Incus container, not an actual vulnerability rating. Container-specific drop-ins and runtime isolation must be considered when interpreting the result.

The later Incus VM scenario should complement container testing by validating service restrictions and reboot persistence in an environment with its own kernel. A lower exposure score alone is not an acceptance criterion. Functional correctness, least privilege and preservation of the intended trust boundary remain essential.

[Return to the development flowchart](#development-flowchart)

<a id="deliverables"></a>

## Proposed deliverables

| Deliverable | Purpose |
| --- | --- |
| Git-compatible patch | Apply implementation changes to the actual v0.2.1 repository. |
| Hardening policy documentation | Explain each selected security directive and its rationale. |
| Updated Molecule scenario | Verify functionality and effective restrictions. |
| Before-and-after assessment | Record measured security improvements and limitations. |
| Updated roadmap | Record progress and remaining requirements. |
| Changelog entries | Record changes under `Unreleased` without modifying version files. |

All deliverables are proposed. This document does not implement hardening, execute tests, modify the repository or assign a new role release number.

**Immediate next action:** provide the current v0.2.1 repository archive. The optional lifecycle and virtualization checks can follow as part of the iterative testing process.

[Return to the development flowchart](#development-flowchart)

<a id="resources"></a>

## Resources

### Project records

- [Development roadmap](#ref-roadmap)
- [Original Caddy service observations](#ref-observations)
- [Incus browser testing record](#ref-browser)

### Implementation resources

The following documentation links are resources for the forthcoming implementation, not newly researched evidence of completed tests.

- [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
- [systemd-analyze](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)
- [Caddy documentation](https://caddyserver.com/docs/)
- [Incus documentation](https://linuxcontainers.org/incus/docs/main/)
- [Molecule documentation](https://ansible.readthedocs.io/projects/molecule/)
- [Mermaid flowcharts](https://mermaid.js.org/syntax/flowchart.html)

[Return to the development flowchart](#development-flowchart)

<a id="references"></a>

## References

The following sources are local project records. Filenames identify the documents; no public URLs are assumed.

<a id="ref-roadmap"></a>Steel, C. (2026a, December 1). *Ansible role Caddy: Development roadmap and service hardening plan* (Version 0.1.0) [Development draft]. `ansible-role-caddy-development-roadmap-v0.1.0.md`.

[Return to citation](#cite-roadmap)

<a id="ref-observations"></a>Steel, C. (2026b, December 1). *Ansible role Caddy v0.1.0 observations* [Unpublished project record]. `ansible-role-caddy-v0.1.0-observations-with-flowchart.md`.

[Return to citation](#cite-observations)

<a id="ref-browser"></a>Steel, C. (2026c, December 1). *Testing Incus container test sites* (Version 0.1.0) [Unpublished test record]. `testing-incus-container-test-sites-v0.1.0.md`.

[Return to citation](#cite-browser)

[Return to the development flowchart](#development-flowchart)

## License

Copyright 2026 Christopher Steel. Prepared with AI assistance from GPT-6.2 (OpenAI). This draft follows the project's documentation licensing convention: [GNU Affero General Public License v3.0 or later](https://www.gnu.org/licenses/agpl-3.0.html). SPDX-License-Identifier: AGPL-3.0-or-later. This does not change the software role's license.

## Changelog

| Document version | Date | Status | Notes |
| --- | --- | --- | --- |
| 0.1.0 | 2026-12-01 | Development draft | Initial prerequisites, workflow, design principles and proposed deliverables for the hardening milestone. |
