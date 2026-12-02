# session-initial-configurable-systemd-service-hardening

The `rescued=1` remains expected, and the `changed=10` reflects deliberate configuration changes during verification rather than an idempotence failure.

Incremental Caddy service hardening Completed functional and initial security milestones followed by proposed incremental hardening and production validation.

## hardening progress

The initial Caddy service hardening reduced the reported systemd exposure score from 8.8 (EXPOSED) to 6.4 (MEDIUM). Molecule verification passed. Subsequent hardening and production validation remain proposed.

~~~mermaid
flowchart TD
    accTitle: Incremental Caddy service hardening
    accDescr: Completed functional and initial security milestones followed by proposed incremental hardening and production validation.

    A["Functional service foundation"]
    B["Static website regression testing"]
    C["Initial exposure: 8.8 EXPOSED"]
    D["Service umask 0027"]
    E["Restrict Linux capabilities"]
    F["Regression tests passed"]
    G["Current exposure: 6.4 MEDIUM"]
    H["Filesystem isolation"]
    I["Additional process restrictions"]
    J["Kernel and device protection"]
    K["Incus VM validation"]
    L["Secure baseline integration"]
    M["Production validation"]

    A --> B --> C --> D --> E --> F --> G
    G --> H --> I --> J --> K --> L --> M

    classDef complete fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef original fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef current fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:3px
    classDef proposed fill:#dbeafe,stroke:#2563eb,color:#1e3a8a

    class A,B,D,E,F complete
    class C original
    class G current
    class H,I,J,K,L,M proposed
~~~

### Chart legend

| Colour | Meaning                             |
| ------ | ----------------------------------- |
| Green  | Completed and validated             |
| Red    | Original exposure assessment        |
| Amber  | Current security milestone          |
| Blue   | Proposed development and validation |

### Accessible text alternative

The functional service foundation and static website regression tests are complete. Following the initial exposure assessment of 8.8, the service umask was set to 0027 and Linux capabilities were restricted.

Regression tests passed, with a new exposure score of 6.4.

Proposed next steps include filesystem isolation, additional process restrictions, kernel and device protection, Incus VM validation, secure baseline integration and production validation.

The exposure score measures systemd sandboxing, not the probability of a successful attack.

## Hardening policy status

| Security control                      | Status    |
| ------------------------------------- | --------- |
| Dedicated non-root service account    | Validated |
| Loopback-only administration API      | Validated |
| Restrictive configuration permissions | Validated |
| Service umask `0027`                  | Validated |
| Restricted capability bounding set    | Validated |
| Restricted ambient capabilities       | Validated |
| Configurable hardening policy         | Validated |
| Reversible hardening policy           | Validated |
| Filesystem isolation                  | Pending   |
| `NoNewPrivileges`                     | Pending   |
| Kernel protection                     | Pending   |
| Device isolation                      | Pending   |
| System call filtering                 | Pending   |
| VM security validation                | Pending   |

## **What I would like next**

Since you retained the container, let's collect the actual effective process and service settings for our development records.

```
incus exec caddy-molecule-debian13 -- bash
```

Inside the container:

```bash
systemctl cat caddy.service
```

Output:

```bash
# /usr/lib/systemd/system/caddy.service
# caddy.service
#
# For using Caddy with a config file.
#
# Make sure the ExecStart and ExecReload commands are correct
# for your installation.
#
# See https://caddyserver.com/docs/install for instructions.
#
# WARNING: This service does not use the --resume flag, so if you
# use the API to make changes, they will be overwritten by the
# Caddyfile next time the service is restarted. If you intend to
# use Caddy's API to configure it, add the --resume flag to the
# `caddy run` command or use the caddy-api.service file instead.

[Unit]
Description=Caddy
Documentation=https://caddyserver.com/docs/
After=network.target network-online.target
Requires=network-online.target

[Service]
Type=notify
User=caddy
Group=caddy
ExecStart=/usr/bin/caddy run --environ --config /etc/caddy/Caddyfile
ExecReload=/usr/bin/caddy reload --config /etc/caddy/Caddyfile --force
TimeoutStopSec=5s
LimitNOFILE=1048576
LimitNPROC=512
PrivateTmp=true
ProtectSystem=full
AmbientCapabilities=CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target

# /etc/systemd/system/caddy.service.d/90-steelcj-caddy-hardening.conf
# Managed by Ansible (steelcj.caddy): service hardening
[Service]
UMask=0027
CapabilityBoundingSet=
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=
AmbientCapabilities=CAP_NET_BIND_SERVICE

# /run/systemd/system/service.d/zzz-lxc-service.conf
[Service]
ProcSubset=all
ProtectProc=default
ProtectControlGroups=no
ProtectKernelTunables=no
NoNewPrivileges=no
LoadCredential=
PrivateNetwork=no
ImportCredential=
```

and run

```bash
systemd-analyze security caddy.service
```

Ouput:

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
✗ ProtectSystem=                                              Service has very limited write access to the OS file hierarchy          0.1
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
✗ ProtectProc=                                                Service has full access to process tree (/proc hidepid=)                0.2
✗ ProcSubset=                                                 Service has full access to non-process /proc files (/proc subset=)      0.1
✗ ProtectHome=                                                Service has full access to home directories                             0.2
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

→ Overall exposure level for caddy.service: 6.4 MEDIUM 😐
```

Next we run:

```
grep -E '^(Umask|Uid|Gid|Cap|NoNewPrivs|Seccomp)' \
    /proc/$(systemctl show -p MainPID --value caddy)/status
```

Ouitput:

```bash
Umask:	0027
Uid:	989	989	989	989
Gid:	989	989	989	989
CapInh:	0000000000000400
CapPrm:	0000000000000400
CapEff:	0000000000000400
CapBnd:	0000000000000400
CapAmb:	0000000000000400
NoNewPrivs:	0
Seccomp:	2
Seccomp_filters:	1

```

And then we record these effective systemd properties:

```
systemctl show caddy.service \
    -p UMask \
    -p CapabilityBoundingSet \
    -p AmbientCapabilities \
    -p NoNewPrivileges \
    -p ProtectSystem \
    -p ProtectHome \
    -p PrivateDevices
```

Output:

```bash
UMask=0027
CapabilityBoundingSet=cap_net_bind_service
AmbientCapabilities=cap_net_bind_service
PrivateDevices=no
ProtectHome=no
ProtectSystem=full
NoNewPrivileges=no
```

These results will provide our new reference point for subsequent hardening.

## **Updated roadmap**

| Version    | Objective                                          | Status          |
| ---------- | -------------------------------------------------- | --------------- |
| 0.1.0      | Functional service foundation                      | Validated       |
| 0.2.0      | Repository and release-management updates          | Existing        |
| 0.2.1      | HTML websites, browser access and regression tests | Validated       |
| Unreleased | Initial configurable systemd service hardening     | Molecule passed |
| TBD        | Additional filesystem and process isolation        | Next milestone  |
| TBD        | Incus VM scenario and reboot validation            | Proposed        |
| TBD        | Secure baseline and Foomuuri integration           | Proposed        |
| TBD        | Additional distribution support                    | Proposed        |
| TBD        | Production-validated service foundation            | Future          |

I would commit this successful increment before adding further restrictions.

We still need to validate hardening failure recovery, HTTPS certificate operations, binding to privileged ports and the hardened container's complete destruction lifecycle. We should also avoid targeting an arbitrary systemd exposure score at the expense of functionality or weakening Incus isolation.

Our incremental development strategy is working: small, reversible security improvements backed by functional regression tests.