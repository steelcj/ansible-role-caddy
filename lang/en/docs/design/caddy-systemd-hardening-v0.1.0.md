---
dcterms:title: "Caddy service-specific systemd hardening"
dcterms:identifier: caddy-systemd-hardening
dcterms:version: "0.1.0"
dcterms:created: "2026-12-01"
dcterms:modified: "2026-12-01"
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Apache-2.0 (repository licence)"
---

# Caddy service-specific systemd hardening

The first increment targets the observed Caddy process's broad capability bounding set and service umask, not a numerical exposure score. The current role baseline is v0.2.1. Maintainer reports clean Molecule test and destruction; this change has not yet run on the controller.

<a id="navigation"></a>
## Navigation

~~~mermaid
flowchart TD
    accTitle: Service hardening responsibilities and activation
    accDescr: Host policies remain in the secure baseline, while a Caddy-specific drop-in is validated, activated and verified. Failure triggers attempted restoration.
    B["Secure baseline"] --> C["Caddy service policy"]
    C --> V["Verify unit and restart"] --> P{"Running process matches policy?"}
    P -->|Yes| T["Molecule regression tests"]
    P -->|No| R["Restore previous policy and fail"]
    classDef blue fill:#dbeafe,stroke:#1d4ed8,color:#172554
    classDef green fill:#dcfce7,stroke:#166534,color:#14532d
    classDef amber fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef red fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class B,C,V blue
    class T green
    class P amber
    class R red
    click B href "#ownership" "Ownership"
    click C href "#policy" "Policy"
    click V href "#activation" "Activation"
    click P href "#validation" "Validation"
    click T href "#validation" "Validation"
    click R href "#activation" "Recovery"
~~~

Text navigation: [Ownership](#ownership), [Consultation](#consultation), [Policy](#policy), [Activation](#activation), [Validation](#validation), [References](#references).

<a id="ownership"></a>
## Ownership

The supplied Ansible roles, secure baseline and normalization/specialization documents distinguish universal, family-specific and application-specific capabilities. They require one owner per setting and consultation before creation. Host-level sysctl, PAM, SSH, firewall, mount options, AppArmor and audit remain outside this role. The source drafts differ on whether DevSec or individual roles own host-wide hardening; this patch does not settle that decision. The service-level `UMask` is distinct from shell/PAM umask and uses the same 0027 policy. The Caddy-specific drop-in does not change any other service. The specialized orchestration layer remains responsible for firewall ingress.

[Return to navigation](#navigation)

<a id="consultation"></a>
## Consultation

Need: configure and verify a package-managed Caddy service drop-in, without replacing the unit or applying host-wide policy.

| Candidate | Finding and decision |
| --- | --- |
| `robertdebock.systemd` | [Repository](https://github.com/robertdebock/ansible-role-systemd). README, defaults and tasks inspected. Exposes system-wide configuration including default target, journald, logind and resolved, not the required per-service transaction. Do not add a dependency. |
| `robertdebock.service` | [Repository](https://github.com/robertdebock/ansible-role-service). README, defaults and tasks inspected. `service_list` creates full custom service units. Replacing the packaged Caddy unit is outside our design. Do not reuse here. |
| `devsec.hardening` | Supplied baseline proposes OS/SSH hardening. Keep the baseline decision separate; no claim of a verified Caddy-specific drop-in interface. |
| `steelcj.caddy` | Extend the existing role with a narrowly scoped systemd drop-in using built-in Ansible modules. No new dependency. |

The role catalogue dated 2026-11-29 identifies the candidates; their own repositories, not the catalogue, establish their interfaces. No upstream source code is copied. See <a id="cite-systemd-role"></a>[de Bock (n.d.-b)](#ref-systemd-role) and <a id="cite-service-role"></a>[de Bock (n.d.-a)](#ref-service-role).

[Return to navigation](#navigation)

<a id="policy"></a>
## Policy

Opt in through inventory:

~~~yaml
caddy_hardening_state: present
~~~

`unmanaged` (default) leaves policy untouched; `absent` removes the managed file only. `present` owns `/etc/systemd/system/caddy.service.d/90-steelcj-caddy-hardening.conf`. The first increment contains:

~~~ini
[Service]
UMask=0027
CapabilityBoundingSet=
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=
AmbientCapabilities=CAP_NET_BIND_SERVICE
~~~

The empty assignments reset accumulated capability lists before setting the only required capability for conventional low-port HTTP/HTTPS. See <a id="cite-exec"></a>[systemd (n.d.)](#ref-exec). The service is already non-root. Other sandbox directives and Incus compatibility settings are not changed. The policy does not claim to isolate different websites within one Caddy process or guarantee TLS compatibility. Additional filesystem restrictions, NoNewPrivileges, device and kernel controls and syscall filters are candidates for a later controlled increment, especially in an Incus VM.

[Return to navigation](#navigation)

<a id="activation"></a>
## Activation

The package unit remains intact, following Caddy's documented override model (<a id="cite-caddy"></a>[Caddy, n.d.](#ref-caddy)). The existing configuration transaction runs first. The role refuses unexpected symlinks, file types and unmarked drop-ins at its own path. It retains prior bytes and metadata, updates or removes the managed file, runs `systemd-analyze verify caddy.service`, reloads the systemd manager, restarts Caddy and checks its local API and actual process policy. On error, it attempts to restore the prior file or remove the new one, restart, and check the API, then fails the play. If recovery fails, the play fails at that step; manual intervention may be needed. Other drop-ins are not removed. An unchanged policy does not restart the service; it still checks process properties. A restart causes a brief interruption, so schedule a maintenance window. On first installation the existing foundation starts Caddy before this policy is applied; keep ingress closed throughout provisioning. Check mode does not activate or simulate these controls.

[Return to navigation](#navigation)

<a id="validation"></a>
## Validation

The existing default Molecule scenario explicitly enables the policy, checks idempotence and retains the two independent static sites, invalid configuration rejection and graceful reload tests. Verification then removes and restores the managed policy and checks both sites. The role checks actual `/proc` fields for umask, bounding, permitted, effective and ambient capabilities. The numeric systemd exposure score is informational. The negative configuration test remains separate from a hardening activation rollback test, which is not yet implemented. The current HTTP fixture uses 8080, not privileged ports or HTTPS.

~~~bash
molecule destroy
molecule test --destroy=never
incus exec caddy-molecule-debian13 -- systemctl cat caddy.service
incus exec caddy-molecule-debian13 -- systemd-analyze security caddy.service
incus exec caddy-molecule-debian13 -- sh -c 'grep -E "^(Umask|Uid|Gid|Cap|NoNewPrivs|Seccomp)" /proc/$(systemctl show -p MainPID --value caddy)/status'
~~~

Expected for this policy: `Umask: 0027` and capability masks ending in `0400` (only bit 10, CAP_NET_BIND_SERVICE) for bounding, effective, permitted and ambient. `NoNewPrivs` may remain zero in the container. Compare with the prior observed broad bounding set and original 8.8 exposure score, but do not require a particular score. Verify browser access and then `molecule destroy; molecule test` for a fresh full lifecycle. Do not weaken Incus isolation to make tests pass.

[Return to navigation](#navigation)

## Resources

- Supplied `robertdebock-ansible-roles-cache-v0.1.1.md`, `ansible-roles-v0.1.1.md`, `secure-baseline-roles-v0.1.0.md`, and `deciding-on-normalized-and-specialized-ansible-roles.md` (internal reference snapshots).
- [systemd unit documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Caddy role development roadmap](../../../../ROADMAP.md) (repository root)

<a id="references"></a>
## References

<a id="ref-caddy"></a>Caddy. (n.d.). *Keep Caddy running*. https://caddyserver.com/docs/running

[Return to citation](#cite-caddy)

<a id="ref-service-role"></a>de Bock, R. (n.d.-a). *Ansible role service* [Computer software]. GitHub. https://github.com/robertdebock/ansible-role-service

[Return to citation](#cite-service-role)

<a id="ref-systemd-role"></a>de Bock, R. (n.d.-b). *Ansible role systemd* [Computer software]. GitHub. https://github.com/robertdebock/ansible-role-systemd

[Return to citation](#cite-systemd-role)

<a id="ref-exec"></a>systemd. (n.d.). *systemd.exec*. https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html

[Return to citation](#cite-exec)

[Return to navigation](#navigation)

## License

Apache-2.0, consistent with the repository licence. Source document rights remain unchanged.

## Changelog

| Version | Date | Notes |
| --- | --- | --- |
| 0.1.0 | 2026-12-01 | Initial limited service policy, consultation, transaction and tests. Runtime validation pending. |
