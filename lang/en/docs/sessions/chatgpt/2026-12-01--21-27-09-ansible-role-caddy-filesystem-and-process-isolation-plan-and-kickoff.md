---
title: Filesystem and process isolation for ansible-role-caddy, Plan and Kickoff
description: Incremental filesystem and process isolation starting from the published v0.2.2 service hardening baseline.
version: 0.1.0
status: provisional
date: 2026-12-01
language: en-CA
---

# Filesystem and process isolation for ansible-role-caddy

This session starts from the published v0.2.2 repository. The maintainer reported successful Molecule verification and a reduction in systemd exposure from 8.8 to 6.4. The previous session recorded `UMask=0027` and a capability bounding, permitted, effective and ambient set restricted to `CAP_NET_BIND_SERVICE`. These observations are a baseline for comparison, not proof of production security.

<a id="navigation"></a>
## Navigation

~~~mermaid
flowchart TD
    accTitle: Incremental filesystem and process isolation
    accDescr: Review the baseline and ownership, apply the opt-in filesystem profile, validate it, then consider later process restrictions and VM testing.
    A["Published v0.2.2"]
    B["Role consultation and ownership"]
    C["Phase one: filesystem profile"]
    D["Molecule regression and live mounts"]
    E{"Required checks pass?"}
    F["Investigate and remediate"]
    G["Phase two: process restrictions"]
    H["Phase three: kernel and device protection"]
    I["Phase four: VM and reboot validation"]
    A --> B --> C --> D --> E
    E -->|No| F --> C
    E -->|Yes| G --> H --> I
    classDef complete fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef current fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef decision fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef proposed fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef remediate fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class A complete
    class B,C,D current
    class E decision
    class F remediate
    class G,H,I proposed
    click A href "#baseline" "Baseline"
    click B href "#consultation" "Consultation"
    click C href "#phase-one" "Phase one"
    click D href "#validation" "Validation"
    click E href "#validation" "Acceptance checks"
    click F href "#recovery" "Recovery"
    click G href "#later-phases" "Later phases"
    click H href "#later-phases" "Later phases"
    click I href "#later-phases" "Later phases"
~~~

Text alternative and direct navigation: begin with the [baseline](#baseline), review [consultation](#consultation), implement [phase one](#phase-one), perform [validation](#validation), use [recovery](#recovery) if necessary, and proceed to [later phases](#later-phases) only after acceptance. See the [kickoff prompt](#kickoff), [resources](#resources) and [references](#references).

<a id="baseline"></a>
## Baseline

| Property | Observed in v0.2.2 |
| :--- | :--- |
| Role version | 0.2.2, published by maintainer |
| Reference platform | Debian 13, local Incus system container |
| Exposure | 6.4 MEDIUM (previously 8.8 EXPOSED) |
| UMask | 0027 |
| CapabilityBoundingSet | CAP_NET_BIND_SERVICE |
| ProtectSystem | full |
| ProtectHome | no |
| PrivateDevices | no |
| NoNewPrivileges | no |

The existing state interface (`unmanaged`, `present`, `absent`) and ownership marker protect the independently managed service drop-in. Maintain the existing recovery transaction and package unit. The Incus-generated compatibility drop-in remains untouched.

[Return to navigation](#navigation)

<a id="consultation"></a>
## Consult before creating

The supplied role cache and secure baseline documentation require narrow ownership. Host-wide system policy belongs to the secure baseline; application-specific service policy belongs to the Caddy role. The earlier consultation found Robert de Bock's `service` role manages custom service units and is not a fit for preserving the package unit; its defaults page could not be retrieved in this session. The `systemd` role's defaults were reviewed again and cover the default boot target and global daemon settings <a id="cite-systemd-role"></a>([de Bock, n.d.-b](#ref-systemd-role)). No new role dependency is introduced. The earlier `service` finding remains provisional for this session <a id="cite-service-role"></a>([de Bock, n.d.-a](#ref-service-role)). DevSec is a host baseline candidate and is not embedded in Caddy.

[Return to navigation](#navigation)

<a id="phase-one"></a>
## Phase one: filesystem isolation

Add one selector, `caddy_hardening_profile`, with values `initial` (default) and `filesystem`. The profile is effective when `caddy_hardening_state: present`. It must not change unmanaged deployments or the behaviour of the published initial profile.

~~~yaml
caddy_hardening_state: present
caddy_hardening_profile: filesystem
~~~

Extend the existing role-owned drop-in, without creating a competing unit:

~~~ini
[Service]
UMask=0027
CapabilityBoundingSet=
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=
AmbientCapabilities=CAP_NET_BIND_SERVICE
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/caddy
~~~

| Directive | Purpose |
| :--- | :--- |
| ProtectSystem=strict | Mount most of the filesystem read-only in the service namespace. |
| ProtectHome=true | Hide normal user home directories, `/root` and `/run/user` from the service. |
| ReadWritePaths=/var/lib/caddy | Retain writes to package-provided persistent state. |

These settings follow the semantics documented by <a id="cite-exec"></a>[systemd (n.d.)](#ref-exec). Private temporary directories can remain writable, and API filesystems require separate restrictions. The new profile targets static content outside home directories, standard state storage, and journal logging. Custom file-based log destinations and alternate storage are out of scope. Existing systemd overrides that conflict with these settings may cause validation to fail; do not disable Incus isolation to force a pass.

[Return to navigation](#navigation)

<a id="validation"></a>
## Validation and acceptance

The default Molecule scenario selects the filesystem profile explicitly. Run on a disposable local container with its existing loopback proxy. Retain the existing static sites, assets, missing-file tests, invalid Caddyfile rejection, graceful reload, removal and reapplication checks.

~~~bash
molecule destroy
molecule test --destroy=never
~~~

Inspect the effective properties and the actual process's mount flags. `findmnt` is supplied by util-linux on the reference platform.

```bash
incus exec caddy-molecule-debian13 -- bash
```

then

```bash
systemctl show caddy.service -p ProtectSystem -p ProtectHome -p ReadWritePaths
```

Ouput:

```bash
ReadWritePaths=/var/lib/caddy
ProtectHome=yes
ProtectSystem=strict
```

then

```bash
pid=$(systemctl show -p MainPID --value caddy.service)
for path in /etc/caddy /srv/www /var/lib/caddy; do
    findmnt --task "$pid" --target "$path" --output TARGET,VFS-OPTIONS
done
```

Output:

```bash
TARGET VFS-OPTIONS
/      ro,relatime,idmapped
TARGET VFS-OPTIONS
/      ro,relatime,idmapped
TARGET         VFS-OPTIONS
/var/lib/caddy rw,relatime,idmapped
```

And

~~~bash
systemd-analyze security caddy.service
~~~

Output example:

```bash
  NAME                                                        DESCRIPTION                                                        EXPOSURE
✗ RemoveIPC=                                                  Service user may leave SysV IPC objects around                          0.1
✗ RootDirectory=/RootImage=                                   Service runs within the host's root directory                           0.1
✓ User=/DynamicUser=                                          Service runs under a static non-root user identity                         
✗ NoNewPrivileges=                                            Service processes may acquire new privileges                            0.2
✓ CapabilityBoundingSet=~CAP_SYS_TIME                         Service processes cannot change the system clock                           
✗ AmbientCapabilities=                                        Service process receives ambient capabilities                           0.1
✗ PrivateDevices=                                             Service potentially has access to hardware devices                      0.2
✗ ProtectClock=                                               Service may write to the hardware clock or system clock                 0.2
✗ ProtectKernelLogs=                                          Service may read from or write to the kernel log ring buffer            0.2
✓ CapabilityBoundingSet=~CAP_BPF                              Service may not load BPF programs                                          
✗ ProtectControlGroups=                                       Service may modify the control group file system                        0.2
✗ ProtectKernelModules=                                       Service may load or read kernel modules                                 0.2
✗ SystemCallArchitectures=                                    Service may execute system calls with all ABIs                          0.2
✗ MemoryDenyWriteExecute=                                     Service may create writable executable memory mappings                  0.1
✗ RestrictNamespaces=~user                                    Service may create user namespaces                                      0.3
✗ RestrictNamespaces=~pid                                     Service may create process namespaces                                   0.1
✗ RestrictNamespaces=~net                                     Service may create network namespaces                                   0.1
✗ RestrictNamespaces=~uts                                     Service may create hostname namespaces                                  0.1
✗ RestrictNamespaces=~mnt                                     Service may create file system namespaces                               0.1
✗ RestrictNamespaces=~cgroup                                  Service may create cgroup namespaces                                    0.1
✗ RestrictSUIDSGID=                                           Service may create SUID/SGID files                                      0.2
✗ RestrictNamespaces=~ipc                                     Service may create IPC namespaces                                       0.1
✗ ProtectHostname=                                            Service may change system host/domainname                               0.1
✗ LockPersonality=                                            Service may change ABI personality                                      0.1
✗ ProtectKernelTunables=                                      Service may alter kernel tunables                                       0.2
✗ RestrictAddressFamilies=~AF_PACKET                          Service may allocate packet sockets                                     0.2
✗ RestrictAddressFamilies=~AF_NETLINK                         Service may allocate netlink sockets                                    0.1
✗ RestrictAddressFamilies=~AF_UNIX                            Service may allocate local sockets                                      0.1
✗ RestrictAddressFamilies=~…                                  Service may allocate exotic sockets                                     0.3
✗ RestrictAddressFamilies=~AF_(INET|INET6)                    Service may allocate Internet sockets                                   0.3
✗ RestrictRealtime=                                           Service may acquire realtime scheduling                                 0.1
✓ ProtectSystem=                                              Service has strict read-only access to the OS file hierarchy               
✓ SupplementaryGroups=                                        Service has no supplementary groups                                        
✓ CapabilityBoundingSet=~CAP_SYS_RAWIO                        Service has no raw I/O access                                              
✓ CapabilityBoundingSet=~CAP_SYS_PTRACE                       Service has no ptrace() debugging abilities                                
✓ CapabilityBoundingSet=~CAP_SYS_(NICE|RESOURCE)              Service has no privileges to change resource use parameters                
✓ CapabilityBoundingSet=~CAP_NET_ADMIN                        Service has no network configuration privileges                            
✗ DeviceAllow=                                                Service has no device ACL                                               0.2
✓ CapabilityBoundingSet=~CAP_AUDIT_*                          Service has no audit subsystem access                                      
✓ CapabilityBoundingSet=~CAP_SYS_ADMIN                        Service has no administrator privileges                                    
✓ PrivateTmp=                                                 Service has no access to other software's temporary files                  
✓ CapabilityBoundingSet=~CAP_SYSLOG                           Service has no access to kernel logging                                    
✓ ProtectHome=                                                Service has no access to home directories                                  
✗ ProtectProc=                                                Service has full access to process tree (/proc hidepid=)                0.2
✗ ProcSubset=                                                 Service has full access to non-process /proc files (/proc subset=)      0.1
✗ CapabilityBoundingSet=~CAP_NET_(BIND_SERVICE|BROADCAST|RAW) Service has elevated networking privileges                              0.1
✗ PrivateNetwork=                                             Service has access to the host's network                                0.5
✗ PrivateUsers=                                               Service has access to other users                                       0.2
✓ KeyringMode=                                                Service doesn't share key material with other services                     
✓ Delegate=                                                   Service does not maintain its own delegated control group subtree          
✗ SystemCallFilter=~@clock                                    Service does not filter system calls                                    0.2
✗ SystemCallFilter=~@cpu-emulation                            Service does not filter system calls                                    0.1
✗ SystemCallFilter=~@debug                                    Service does not filter system calls                                    0.2
✗ SystemCallFilter=~@module                                   Service does not filter system calls                                    0.2
✗ SystemCallFilter=~@mount                                    Service does not filter system calls                                    0.2
✗ SystemCallFilter=~@obsolete                                 Service does not filter system calls                                    0.1
✗ SystemCallFilter=~@privileged                               Service does not filter system calls                                    0.2
✗ SystemCallFilter=~@raw-io                                   Service does not filter system calls                                    0.2
✗ SystemCallFilter=~@reboot                                   Service does not filter system calls                                    0.2
✗ SystemCallFilter=~@resources                                Service does not filter system calls                                    0.2
✗ SystemCallFilter=~@swap                                     Service does not filter system calls                                    0.2
✗ IPAddressDeny=                                              Service does not define an IP address allow list                        0.2
✓ NotifyAccess=                                               Service child processes cannot alter service state                         
✓ CapabilityBoundingSet=~CAP_SYS_PACCT                        Service cannot use acct()                                                  
✓ CapabilityBoundingSet=~CAP_KILL                             Service cannot send UNIX signals to arbitrary processes                    
✓ CapabilityBoundingSet=~CAP_WAKE_ALARM                       Service cannot program timers that wake up the system                      
✓ CapabilityBoundingSet=~CAP_(DAC_*|FOWNER|IPC_OWNER)         Service cannot override UNIX file/IPC permission checks                    
✓ CapabilityBoundingSet=~CAP_LINUX_IMMUTABLE                  Service cannot mark files immutable                                        
✓ CapabilityBoundingSet=~CAP_IPC_LOCK                         Service cannot lock memory into RAM                                        
✓ CapabilityBoundingSet=~CAP_SYS_MODULE                       Service cannot load kernel modules                                         
✓ CapabilityBoundingSet=~CAP_SYS_TTY_CONFIG                   Service cannot issue vhangup()                                             
✓ CapabilityBoundingSet=~CAP_SYS_BOOT                         Service cannot issue reboot()                                              
✓ CapabilityBoundingSet=~CAP_SYS_CHROOT                       Service cannot issue chroot()                                              
✓ PrivateMounts=                                              Service cannot install system mounts                                       
✓ CapabilityBoundingSet=~CAP_BLOCK_SUSPEND                    Service cannot establish wake locks                                        
✓ CapabilityBoundingSet=~CAP_LEASE                            Service cannot create file leases                                          
✓ CapabilityBoundingSet=~CAP_MKNOD                            Service cannot create device nodes                                         
✓ CapabilityBoundingSet=~CAP_(CHOWN|FSETID|SETFCAP)           Service cannot change file ownership/access mode/capabilities              
✓ CapabilityBoundingSet=~CAP_SET(UID|GID|PCAP)                Service cannot change UID/GID identities/capabilities                      
✓ CapabilityBoundingSet=~CAP_MAC_*                            Service cannot adjust SMACK MAC                                            
✗ UMask=                                                      Files created by service are group-readable by default                  0.1

→ Overall exposure level for caddy.service: 6.2 MEDIUM 😐
```



| Acceptance check | Required result |
| :--- | :--- |
| Existing profile | Default renders the same drop-in as v0.2.2. |
| Effective properties | strict, yes, and `/var/lib/caddy` respectively. |
| Live configuration and document root mounts | Read-only. |
| Live Caddy state mount | Read-write. |
| Persisted configuration | Autosave exists and parses as JSON; this alone does not prove a fresh write or certificate renewal. |
| Existing Molecule checks | Successful convergence, idempotence, verification, removal and reapplication. |
| Service assessment | Record the score, do not require an arbitrary threshold. |
| Clean lifecycle | Run `molecule test` without retaining the container after manual inspection. |

The patch is statically checked in the development environment. Runtime acceptance requires the maintainer's local Incus controller. Public HTTPS, low-port binding, deliberate hardening activation failure recovery and reboot remain outstanding.

[Return to navigation](#navigation)

<a id="recovery"></a>
## Recovery

The existing service policy transaction attempts restoration of the previous managed drop-in and service restart if activation or runtime assertions fail. A service policy change requires a restart, not merely a Caddyfile reload. Apply in a maintenance window; keep ingress closed during provisioning. On a disposable test instance, retain the journal and effective properties before destroying the instance. To return to the initial profile, set `caddy_hardening_profile: initial` with `caddy_hardening_state: present`. To remove only the managed policy, select `absent`; `unmanaged` leaves it untouched. Do not manually modify package units or generated compatibility overrides. A failed recovery requires manual investigation.

[Return to navigation](#navigation)

<a id="later-phases"></a>
## Later phases

| Phase | Proposed scope |
| :--- | :--- |
| Two | Independently test RestrictSUIDSGID, RestrictRealtime, LockPersonality and SystemCallArchitectures. |
| Three | Evaluate device and kernel isolation without overriding Incus compatibility. |
| Four | Incus VM scenario, reboot, low-port binding, TLS and recovery tests; verify effective NoNewPrivileges and other controls there when supported. |

Do not assign release numbers before scope and test results are known. Host baseline and Foomuuri integration and additional distributions remain separate future milestones.

[Return to navigation](#navigation)

<a id="kickoff"></a>
## Kickoff prompt

Work from the supplied published v0.2.2 repository. Implement phase one only, using an opt-in filesystem profile and the existing hardening transaction. Preserve the package service, Incus compatibility settings, repository layout, release tooling, versions and all unrelated changes. Add actual runtime assertions and retain all existing Molecule regressions. Use the role catalogue and upstream consultation before adding dependencies. Deliver a Git-compatible patch, changelog entries under Unreleased and a report distinguishing static checks from local runtime validation. Do not cut a release or modify the controller's hosts file. Record decisions, limitations and remediation steps in the session report, without private infrastructure information.

[Return to navigation](#navigation)

<a id="resources"></a>
## Resources

- [Existing hardening design](../../design/caddy-systemd-hardening-v0.1.0.md)
- [Initial hardening session](session-initial-configurable-systemd-service-hardening.md)
- [Caddy service documentation](https://caddyserver.com/docs/running)
- [Session naming convention](README.md)

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-service-role"></a>de Bock, R. (n.d.-a). *Ansible role service* [Computer software]. GitHub. https://github.com/robertdebock/ansible-role-service

[Return to citation](#cite-service-role)

<a id="ref-systemd-role"></a>de Bock, R. (n.d.-b). *Ansible role systemd: Default variables* [Computer software]. GitHub. https://github.com/robertdebock/ansible-role-systemd/blob/master/defaults/main.yml

[Return to citation](#cite-systemd-role)

<a id="ref-exec"></a>systemd. (n.d.). *systemd.exec* [Manual page]. https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html

[Return to citation](#cite-exec)

[Return to navigation](#navigation)

## License

Apache-2.0, consistent with the repository license.

## Changelog

| Version | Date | Change |
| :--- | :--- | :--- |
| 0.1.0 | 2026-12-01 | Initial plan, phase-one design, acceptance gates and kickoff prompt. |

[Return to navigation](#navigation)
