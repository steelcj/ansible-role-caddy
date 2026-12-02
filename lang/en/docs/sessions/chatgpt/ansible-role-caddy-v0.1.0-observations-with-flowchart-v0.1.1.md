

Yes, that is an excellent result for our initial v0.1.0 implementation. **The entire Molecule scenario passed, including idempotence.**

# **Validation successful**

steelcj.caddy v0.1.0 · Debian 13 · Local Incus

Scenarios passed

# **1/1**

Failures

# **0**

Exit code

# **0**

Dependency resolution

Passed

Ansible syntax validation

Passed

Incus container creation

Passed

System preparation

Passed

Role convergence

Passed

Idempotence

Passed

Functional and security verification

Passed

Intentional configuration rejection

Passed

Container destruction

Intentionally bypassed

## **Particularly encouraging results**

Three things stand out:

- **Idempotence:** Reapplying the role does not introduce unnecessary changes.
- **Configuration protection:** Invalid configuration is rejected while preserving the working service.
- **Local Incus testing:** Our testing architecture from the Foomuuri role is successfully reusable.

The `changed=6` in the verification recap is expected because verification deliberately manipulates configuration to test Caddy's behaviour. It does not contradict the successful idempotence test.

## **Proposed roadmap**

| Version   | Objectives                                                   | Status             |
| --------- | ------------------------------------------------------------ | ------------------ |
| **0.1.0** | Functional Caddy service foundation                          | Passed local tests |
| 0.1.1     | Improved test messages, HTML dummy websites and browser access | Proposed           |
| 0.2.0     | Additional distribution support                              | Proposed           |
| 0.3.0     | Expanded security and operational resilience testing         | Proposed           |
| 1.0.0     | Production-ready service foundation                          | Future             |

I would keep the role deliberately small and continue to implement website lifecycle management in the separate `steelcj.caddy_sites` role.

## **Before proceeding**

Since you retained the Incus container, we can perform additional manual inspection:

```
incus exec caddy-molecule-debian13 -- bash
caddy version
systemctl status caddy
cat /etc/caddy/Caddyfile
ls -la /etc/caddy/sites.d/
ss -lntup
systemd-analyze security caddy.service
```

The remaining limitations are that public HTTPS certificate issuance, reboot persistence, integration with the secure baseline, and other distributions have not yet been validated. Container destruction was also intentionally bypassed.

Nevertheless, we have reached our first meaningful milestone.



```bash
 incus exec caddy-molecule-debian13 -- bash
root@caddy-molecule-debian13:~# caddy version
systemctl status caddy
cat /etc/caddy/Caddyfile
ls -la /etc/caddy/sites.d/
ss -lntup
systemd-analyze security caddy.service
2.6.2
● caddy.service - Caddy
     Loaded: loaded (/usr/lib/systemd/system/caddy.service; enabled; preset: enabled)
    Drop-In: /run/systemd/system/service.d
             └─zzz-lxc-service.conf
     Active: active (running) since Tue 2026-12-01 23:33:19 UTC; 3min 30s ago
 Invocation: 87669a2a6b1240f58eaf2f859ea2e46e
       Docs: https://caddyserver.com/docs/
    Process: 3280 ExecReload=/usr/bin/caddy reload --config /etc/caddy/Caddyfile --force (code=exited, status=0/SUCCESS)
   Main PID: 1087 (caddy)
      Tasks: 13 (limit: 16584)
     Memory: 8.2M (peak: 17.1M)
        CPU: 82ms
     CGroup: /system.slice/caddy.service
             └─1087 /usr/bin/caddy run --environ --config /etc/caddy/Caddyfile

Dec 01 23:34:04 caddy-molecule-debian13 caddy[3280]: {"level":"warn","ts":1796168044.3536596,"msg":"Caddyfile input is not formatted; run the 'caddy fmt' command to fix inconsistencies","adapter":"caddyfile","file":"/etc/caddy/Caddyfile","line":3}
Dec 01 23:34:04 caddy-molecule-debian13 caddy[1087]: {"level":"info","ts":1796168044.3541985,"logger":"admin.api","msg":"received request","method":"POST","host":"localhost:2019","uri":"/load","remote_ip":"127.0.0.1","remote_port":"46298","headers":{"Accept-Encoding":["gzip"],"Cache-Control":["must-revalidate"],"Content-Length":["561"],"Content-Type":["application/json"],"Origin":["http://localhost:2019"],"User-Agent":["Go-http-client/1.1"]}}
Dec 01 23:34:04 caddy-molecule-debian13 caddy[1087]: {"level":"info","ts":1796168044.354511,"logger":"admin","msg":"admin endpoint started","address":"localhost:2019","enforce_origin":false,"origins":["//localhost:2019","//[::1]:2019","//127.0.0.1:2019"]}
Dec 01 23:34:04 caddy-molecule-debian13 caddy[1087]: {"level":"info","ts":1796168044.3546503,"logger":"http.log","msg":"server running","name":"srv0","protocols":["h1","h2","h3"]}
Dec 01 23:34:04 caddy-molecule-debian13 caddy[1087]: {"level":"info","ts":1796168044.3546612,"logger":"tls.cache.maintenance","msg":"started background certificate maintenance","cache":"0xc0004fd570"}
Dec 01 23:34:04 caddy-molecule-debian13 caddy[1087]: {"level":"info","ts":1796168044.354692,"logger":"tls.cache.maintenance","msg":"stopped background certificate maintenance","cache":"0xc000151110"}
Dec 01 23:34:04 caddy-molecule-debian13 caddy[1087]: {"level":"info","ts":1796168044.3547747,"msg":"autosaved config (load with --resume flag)","file":"/var/lib/caddy/.config/caddy/autosave.json"}
Dec 01 23:34:04 caddy-molecule-debian13 caddy[1087]: {"level":"info","ts":1796168044.3548002,"logger":"admin.api","msg":"load complete"}
Dec 01 23:34:04 caddy-molecule-debian13 systemd[1]: Reloaded caddy.service - Caddy.
Dec 01 23:34:04 caddy-molecule-debian13 caddy[1087]: {"level":"info","ts":1796168044.3558078,"logger":"admin","msg":"stopped previous server","address":"localhost:2019"}
# Managed by Ansible (steelcj.caddy). Site definitions belong in sites.d/.
{
    admin localhost:2019
    email admin@example.org
}

import /etc/caddy/sites.d/*.caddy
total 8
drwxr-x--- 1 root caddy 98 Dec  1 23:33 .
drwxr-x--- 1 root caddy 48 Dec  1 23:34 ..
-rw-r----- 1 root caddy 83 Dec  1 23:33 first.example.test.caddy
-rw-r----- 1 root caddy 85 Dec  1 23:33 second.example.test.caddy
Netid           State            Recv-Q           Send-Q                                        Local Address:Port                      Peer Address:Port           Process                                              
udp             UNCONN           0                0                                                   0.0.0.0:5355                           0.0.0.0:*               users:(("systemd-resolve",pid=153,fd=11))           
udp             UNCONN           0                0                                                127.0.0.54:53                             0.0.0.0:*               users:(("systemd-resolve",pid=153,fd=19))           
udp             UNCONN           0                0                                             127.0.0.53%lo:53                             0.0.0.0:*               users:(("systemd-resolve",pid=153,fd=17))           
udp             UNCONN           0                0                                       10.119.134.195%eth0:68                             0.0.0.0:*               users:(("systemd-network",pid=168,fd=20))           
udp             UNCONN           0                0                                                      [::]:5355                              [::]:*               users:(("systemd-resolve",pid=153,fd=13))           
udp             UNCONN           0                0                          [fe80::1266:6aff:fee2:ddc6]%eth0:546                               [::]:*               users:(("systemd-network",pid=168,fd=24))           
tcp             LISTEN           0                4096                                             127.0.0.54:53                             0.0.0.0:*               users:(("systemd-resolve",pid=153,fd=20))           
tcp             LISTEN           0                4096                                              127.0.0.1:2019                           0.0.0.0:*               users:(("caddy",pid=1087,fd=6))                     
tcp             LISTEN           0                4096                                          127.0.0.53%lo:53                             0.0.0.0:*               users:(("systemd-resolve",pid=153,fd=18))           
tcp             LISTEN           0                4096                                                0.0.0.0:5355                           0.0.0.0:*               users:(("systemd-resolve",pid=153,fd=12))           
tcp             LISTEN           0                4096                                              127.0.0.1:8080                           0.0.0.0:*               users:(("caddy",pid=1087,fd=8))                     
tcp             LISTEN           0                4096                                                   [::]:5355                              [::]:*               users:(("systemd-resolve",pid=153,fd=14))           
  NAME                                                        DESCRIPTION                                                             EXPOSURE
✗ RemoveIPC=                                                  Service user may leave SysV IPC objects around                               0.1
✗ RootDirectory=/RootImage=                                   Service runs within the host's root directory                                0.1
✓ User=/DynamicUser=                                          Service runs under a static non-root user identity                              
✗ CapabilityBoundingSet=~CAP_SYS_TIME                         Service processes may change the system clock                                0.2
✗ NoNewPrivileges=                                            Service processes may acquire new privileges                                 0.2
✗ AmbientCapabilities=                                        Service process receives ambient capabilities                                0.1
✗ PrivateDevices=                                             Service potentially has access to hardware devices                           0.2
✗ ProtectClock=                                               Service may write to the hardware clock or system clock                      0.2
✗ CapabilityBoundingSet=~CAP_SYS_PACCT                        Service may use acct()                                                       0.1
✗ CapabilityBoundingSet=~CAP_KILL                             Service may send UNIX signals to arbitrary processes                         0.1
✗ ProtectKernelLogs=                                          Service may read from or write to the kernel log ring buffer                 0.2
✗ CapabilityBoundingSet=~CAP_WAKE_ALARM                       Service may program timers that wake up the system                           0.1
✗ CapabilityBoundingSet=~CAP_(DAC_*|FOWNER|IPC_OWNER)         Service may override UNIX file/IPC permission checks                         0.2
✗ ProtectControlGroups=                                       Service may modify the control group file system                             0.2
✗ CapabilityBoundingSet=~CAP_LINUX_IMMUTABLE                  Service may mark files immutable                                             0.1
✗ CapabilityBoundingSet=~CAP_IPC_LOCK                         Service may lock memory into RAM                                             0.1
✗ ProtectKernelModules=                                       Service may load or read kernel modules                                      0.2
✗ CapabilityBoundingSet=~CAP_SYS_MODULE                       Service may load kernel modules                                              0.2
✗ CapabilityBoundingSet=~CAP_BPF                              Service may load BPF programs                                                0.1
✗ CapabilityBoundingSet=~CAP_SYS_TTY_CONFIG                   Service may issue vhangup()                                                  0.1
✗ CapabilityBoundingSet=~CAP_SYS_BOOT                         Service may issue reboot()                                                   0.1
✗ CapabilityBoundingSet=~CAP_SYS_CHROOT                       Service may issue chroot()                                                   0.1
✗ SystemCallArchitectures=                                    Service may execute system calls with all ABIs                               0.2
✗ CapabilityBoundingSet=~CAP_BLOCK_SUSPEND                    Service may establish wake locks                                             0.1
✗ MemoryDenyWriteExecute=                                     Service may create writable executable memory mappings                       0.1
✗ RestrictNamespaces=~user                                    Service may create user namespaces                                           0.3
✗ RestrictNamespaces=~pid                                     Service may create process namespaces                                        0.1
✗ RestrictNamespaces=~net                                     Service may create network namespaces                                        0.1
✗ RestrictNamespaces=~uts                                     Service may create hostname namespaces                                       0.1
✗ RestrictNamespaces=~mnt                                     Service may create file system namespaces                                    0.1
✗ CapabilityBoundingSet=~CAP_LEASE                            Service may create file leases                                               0.1
✗ CapabilityBoundingSet=~CAP_MKNOD                            Service may create device nodes                                              0.1
✗ RestrictNamespaces=~cgroup                                  Service may create cgroup namespaces                                         0.1
✗ RestrictSUIDSGID=                                           Service may create SUID/SGID files                                           0.2
✗ RestrictNamespaces=~ipc                                     Service may create IPC namespaces                                            0.1
✗ ProtectHostname=                                            Service may change system host/domainname                                    0.1
✗ CapabilityBoundingSet=~CAP_(CHOWN|FSETID|SETFCAP)           Service may change file ownership/access mode/capabilities unrestricted      0.2
✗ CapabilityBoundingSet=~CAP_SET(UID|GID|PCAP)                Service may change UID/GID identities/capabilities                           0.3
✗ LockPersonality=                                            Service may change ABI personality                                           0.1
✗ ProtectKernelTunables=                                      Service may alter kernel tunables                                            0.2
✗ RestrictAddressFamilies=~AF_PACKET                          Service may allocate packet sockets                                          0.2
✗ RestrictAddressFamilies=~AF_NETLINK                         Service may allocate netlink sockets                                         0.1
✗ RestrictAddressFamilies=~AF_UNIX                            Service may allocate local sockets                                           0.1
✗ RestrictAddressFamilies=~…                                  Service may allocate exotic sockets                                          0.3
✗ RestrictAddressFamilies=~AF_(INET|INET6)                    Service may allocate Internet sockets                                        0.3
✗ CapabilityBoundingSet=~CAP_MAC_*                            Service may adjust SMACK MAC                                                 0.1
✗ RestrictRealtime=                                           Service may acquire realtime scheduling                                      0.1
✗ ProtectSystem=                                              Service has very limited write access to the OS file hierarchy               0.1
✗ CapabilityBoundingSet=~CAP_SYS_RAWIO                        Service has raw I/O access                                                   0.2
✗ CapabilityBoundingSet=~CAP_SYS_PTRACE                       Service has ptrace() debugging abilities                                     0.3
✗ CapabilityBoundingSet=~CAP_SYS_(NICE|RESOURCE)              Service has privileges to change resource use parameters                     0.1
✓ SupplementaryGroups=                                        Service has no supplementary groups                                             
✗ DeviceAllow=                                                Service has no device ACL                                                    0.2
✓ PrivateTmp=                                                 Service has no access to other software's temporary files                       
✗ CapabilityBoundingSet=~CAP_NET_ADMIN                        Service has network configuration privileges                                 0.2
✗ ProtectProc=                                                Service has full access to process tree (/proc hidepid=)                     0.2
✗ ProcSubset=                                                 Service has full access to non-process /proc files (/proc subset=)           0.1
✗ ProtectHome=                                                Service has full access to home directories                                  0.2
✗ CapabilityBoundingSet=~CAP_NET_(BIND_SERVICE|BROADCAST|RAW) Service has elevated networking privileges                                   0.1
✗ CapabilityBoundingSet=~CAP_AUDIT_*                          Service has audit subsystem access                                           0.1
✗ CapabilityBoundingSet=~CAP_SYS_ADMIN                        Service has administrator privileges                                         0.3
✗ PrivateNetwork=                                             Service has access to the host's network                                     0.5
✗ PrivateUsers=                                               Service has access to other users                                            0.2
✗ CapabilityBoundingSet=~CAP_SYSLOG                           Service has access to kernel logging                                         0.1
✓ KeyringMode=                                                Service doesn't share key material with other services                          
✓ Delegate=                                                   Service does not maintain its own delegated control group subtree               
✗ SystemCallFilter=~@clock                                    Service does not filter system calls                                         0.2
✗ SystemCallFilter=~@cpu-emulation                            Service does not filter system calls                                         0.1
✗ SystemCallFilter=~@debug                                    Service does not filter system calls                                         0.2
✗ SystemCallFilter=~@module                                   Service does not filter system calls                                         0.2
✗ SystemCallFilter=~@mount                                    Service does not filter system calls                                         0.2
✗ SystemCallFilter=~@obsolete                                 Service does not filter system calls                                         0.1
✗ SystemCallFilter=~@privileged                               Service does not filter system calls                                         0.2
✗ SystemCallFilter=~@raw-io                                   Service does not filter system calls                                         0.2
✗ SystemCallFilter=~@reboot                                   Service does not filter system calls                                         0.2
✗ SystemCallFilter=~@resources                                Service does not filter system calls                                         0.2
✗ SystemCallFilter=~@swap                                     Service does not filter system calls                                         0.2
✗ IPAddressDeny=                                              Service does not define an IP address allow list                             0.2
✓ NotifyAccess=                                               Service child processes cannot alter service state                              
✓ PrivateMounts=                                              Service cannot install system mounts                                            
✗ UMask=                                                      Files created by service are world-readable by default                       0.1

→ Overall exposure level for caddy.service: 8.8 EXPOSED 🙁

```



## This is a very useful result. We have confirmed that the Caddy role works, but the manual inspection has also identified several areas that deserve attention before we consider it production-ready.

In particular, **the systemd exposure score of 8.8 and the installed Caddy version of 2.6.2 warrant further investigation.**

## **Functional assessment**

| Component                 | Status     | Finding                           |
| ------------------------- | ---------- | --------------------------------- |
| Caddy installation        | Pass       | Version 2.6.2 installed           |
| Service activation        | Pass       | Active and running                |
| Start at boot             | Configured | Enabled; reboot test still needed |
| Graceful reload           | Pass       | Exit status 0                     |
| Configuration separation  | Pass       | Two independent site definitions  |
| Configuration permissions | Pass       | Directories 0750, site files 0640 |
| Administration interface  | Pass       | 127.0.0.1:2019                    |
| Test website exposure     | Pass       | 127.0.0.1:8080                    |
| Resource consumption      | Low        | 8.2 MB current service memory     |
| Caddyfile formatting      | Improve    | Noncanonical formatting           |
| Package version           | Review     | Older upstream release            |
| Systemd service hardening | Review     | 8.8 EXPOSED                       |

The service is behaving as designed, and neither its administrative API nor the dummy websites are listening on the container's external network interface.

## **Understanding the systemd exposure score**

Current systemd exposure assessment

# **8.8 / 10**

EXPOSED

Lower is better. This measures systemd sandboxing, not the probability of a successful attack.

A score of 8.8 does not necessarily mean that Caddy is insecure or vulnerable. The systemd documentation explicitly distinguishes its exposure assessment from an actual vulnerability assessment. 

freedesktop.org+1



However, for our minimal secure hosting platform, we should investigate and reduce unnecessary service privileges.

### **The Incus complication**

I noticed something particularly important in your output:

```
Drop-In: /run/systemd/system/service.d
         └─zzz-lxc-service.conf
```

I checked the upstream LXC image-building source code. Its generator deliberately disables or relaxes several systemd security restrictions for container compatibility. These can include:

- `NoNewPrivileges`
- `ProtectControlGroups`
- `ProtectKernelTunables`
- `ProtectProc`
- `PrivateNetwork`

Additional restrictions may be relaxed in privileged containers. 

GitHub



Consequently, the security score inside an Incus container may differ significantly from the score on a conventional Debian server or virtual machine.

Let's inspect the actual effective configuration before modifying anything.

Inside the container:

```bash
systemctl cat caddy.service
```

Output example:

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

And

```bash
cat /run/systemd/system/service.d/zzz-lxc-service.conf
```

Output example:

```bash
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

We should also inspect the capabilities actually held by the running process:

```bash
grep -E '^(Uid|Gid|Cap|NoNewPrivs|Seccomp)' \
    /proc/$(systemctl show -p MainPID --value caddy)/status
```

Output example:

```bash
 grep -E '^(Uid|Gid|Cap|NoNewPrivs|Seccomp)' \
    /proc/$(systemctl show -p MainPID --value caddy)/status
Uid:	989	989	989	989
Gid:	989	989	989	989
CapInh:	0000000000000400
CapPrm:	0000000000000400
CapEff:	0000000000000400
CapBnd:	000001ffffffffff
CapAmb:	0000000000000400
NoNewPrivs:	0
Seccomp:	2
Seccomp_filters:	1
```

On your workstation, outside the container:

```
incus config show caddy-molecule-debian13 --expanded
```

Output example:

```bash
architecture: x86_64
config:
  image.architecture: amd64
  image.description: Debian trixie amd64 (20261201_05:24)
  image.os: Debian
  image.release: trixie
  image.serial: '20261201_05:24'
  image.type: squashfs
  image.variant: default
  user.molecule.role: steelcj.caddy
  volatile.base_image: ea9dbecb263d485838861e9864055f14878df3c0c04b8322f48ebf06e15903c8
  volatile.cloud-init.instance-id: 941708b3-ec02-4848-99f6-ab80d61c9912
  volatile.eth0.host_name: veth135b9fd3
  volatile.eth0.hwaddr: 10:66:6a:e2:dd:c6
  volatile.idmap.base: "0"
  volatile.idmap.current: '[{"Isuid":true,"Isgid":false,"Hostid":1000000,"Nsid":0,"Maprange":1000000000},{"Isuid":false,"Isgid":true,"Hostid":1000000,"Nsid":0,"Maprange":1000000000}]'
  volatile.idmap.next: '[{"Isuid":true,"Isgid":false,"Hostid":1000000,"Nsid":0,"Maprange":1000000000},{"Isuid":false,"Isgid":true,"Hostid":1000000,"Nsid":0,"Maprange":1000000000}]'
  volatile.last_state.idmap: '[]'
  volatile.last_state.power: RUNNING
  volatile.uuid: 9a1adeea-d9c8-450e-8485-b936efc357b7
  volatile.uuid.generation: 9a1adeea-d9c8-450e-8485-b936efc357b7
devices:
  eth0:
    name: eth0
    network: incusbr0
    type: nic
  root:
    path: /
    pool: default
    type: disk
ephemeral: false
profiles:
  - default
stateful: false
description: ""
```

I would not enable privileged containers or weaken Incus isolation merely to improve the systemd security score.

## **Proposed Caddy service hardening**

Rather than replacing the package-maintained systemd service, we could introduce an optional Ansible-managed drop-in file.

```
/etc/systemd/system/
└── caddy.service.d/
    └── 99-hardening.conf
```

This is consistent with Caddy's documented approach to customizing its systemd service. 

For a minimal static website hosting service, the following would be reasonable starting candidates.

| Directive                 | Proposed value             |
| ------------------------- | -------------------------- |
| `UMask`                   | `0027`                     |
| `NoNewPrivileges`         | `true`                     |
| `ProtectSystem`           | `strict`                   |
| `ProtectHome`             | `true`                     |
| `PrivateTmp`              | `true`                     |
| `PrivateDevices`          | `true`                     |
| `ProtectClock`            | `true`                     |
| `ProtectKernelTunables`   | `true`                     |
| `ProtectKernelModules`    | `true`                     |
| `ProtectKernelLogs`       | `true`                     |
| `ProtectControlGroups`    | `true`                     |
| `ProtectHostname`         | `true`                     |
| `RestrictSUIDSGID`        | `true`                     |
| `RestrictRealtime`        | `true`                     |
| `LockPersonality`         | `true`                     |
| `SystemCallArchitectures` | `native`                   |
| `CapabilityBoundingSet`   | `CAP_NET_BIND_SERVICE`     |
| `AmbientCapabilities`     | `CAP_NET_BIND_SERVICE`     |
| `RestrictAddressFamilies` | `AF_UNIX AF_INET AF_INET6` |
| `ReadWritePaths`          | `/var/lib/caddy`           |

These are **proposed settings, not yet a validated configuration**. We would need to test certificate acquisition, renewal, static file serving, configuration reloads and compatibility with Incus. Additional writable paths may be needed if file-based access logging is enabled.

In particular, `UMask=0027` would align Caddy's service-level file creation permissions with our existing system-wide umask policy.

## **Caddy package version**

There is some good news here.

Debian 13 currently provides:

| Repository          | Caddy package version |
| ------------------- | --------------------- |
| Debian 13 stable    | `2.6.2-12+deb13u1`    |
| Debian 13 backports | `2.11.2-1~bpo13+1`    |
| Debian testing      | `2.11.4-1`            |
| Debian unstable     | `2.11.4-2`            |

Debian Sources+1

Debian has backported security fixes into its older Caddy release, including those addressed by security advisory DSA-6429-1. 

The output from `caddy version` alone does not tell us whether those security patches are installed.

Run:

```bash
dpkg-query -W caddy
```

Output example:

```bash
caddy	2.6.2-12+deb13u1
```

Run

```
apt-cache policy caddy
```

Output:

```bash
caddy:
  Installed: 2.6.2-12+deb13u1
  Candidate: 2.6.2-12+deb13u1
  Version table:
 *** 2.6.2-12+deb13u1 500
        500 http://deb.debian.org/debian trixie/main amd64 Packages
        500 http://deb.debian.org/debian-security trixie-security/main amd64 Packages
        100 /var/lib/dpkg/status
```

And optionally:

```bash
zcat /usr/share/doc/caddy/changelog.Debian.gz | head -80
```

Output:

```bash
caddy (2.6.2-12+deb13u1) trixie-security; urgency=high

  * Non-maintainer upload by the Security Team.
  * Backport upstream fixes for multiple security issues:
    CVE-2026-27585, CVE-2026-27587, CVE-2026-27588, CVE-2026-27589,
    CVE-2026-27590, CVE-2026-45692, CVE-2026-52845, CVE-2026-52846
  * d/control: change Built-Using to Static-Built-Using (as in 2.11.2-1).

 -- Aron Xu <aron@debian.org>  Mon, 10 Aug 2026 12:00:02 +0800

caddy (2.6.2-12) unstable; urgency=medium

  [ Guillaume Pernot ]
  * Add caddy as an httpd virtual package. Closes: #1068511.

 -- Jérémy Lal <kapouer@melix.org>  Sat, 10 May 2025 09:19:59 +0200

caddy (2.6.2-11) unstable; urgency=medium

  * Team upload
  * Force rebuild against golang-github-smallstep-certificates-dev (>= 0.20.0-3)

 -- Jérémy Lal <kapouer@melix.org>  Wed, 09 Apr 2025 14:51:23 +0200

caddy (2.6.2-10) unstable; urgency=medium

  * Team upload
  * Bump golang-github-smallstep-certificates-dev to 0.20.0
    Closes: #1101555.
  * Depends passwd for postinst

 -- Jérémy Lal <kapouer@melix.org>  Sun, 06 Apr 2025 01:07:20 +0200

caddy (2.6.2-9) unstable; urgency=medium

  * Team upload
  * Bump golang-github-quic-go-quic-go-dev to 0.50.0

 -- Jérémy Lal <kapouer@melix.org>  Tue, 18 Mar 2025 15:08:14 +0100

caddy (2.6.2-8) unstable; urgency=medium

  * Team upload
  * Bump golang-github-quic-go-quic-go-dev to 0.46.0

 -- Shengjing Zhu <zhsj@debian.org>  Tue, 13 Aug 2024 21:19:42 +0800

caddy (2.6.2-7) unstable; urgency=medium

  * Team upload
  * d/control:
    - Update Standards-Version to 4.7.0 (no changes needed)
    - Unvendor protobuf and genproto libraries

 -- Mathias Gibbens <gibmat@debian.org>  Fri, 02 Aug 2024 02:02:10 +0000

caddy (2.6.2-6.1) unstable; urgency=medium

  * Non-maintainer upload.
  * Use systemd.pc to place systemd units. (Closes: #1058773)

 -- Chris Hofstaedtler <zeha@debian.org>  Mon, 22 Apr 2024 03:13:10 +0200

caddy (2.6.2-6) unstable; urgency=medium

  * Team upload
  * Bump golang-github-quic-go-quic-go-dev to 0.37.4

 -- Shengjing Zhu <zhsj@debian.org>  Wed, 23 Aug 2023 19:28:40 +0800

caddy (2.6.2-5) unstable; urgency=high

  * d/caddy.install: Fix location for systemd files (Closes: #1034221)

 -- Peymaneh <peymaneh@posteo.net>  Mon, 17 Apr 2023 15:11:12 +0200

caddy (2.6.2-4) unstable; urgency=medium

  * d/rules: enable CGO, use common hardening flags
  * d/patches: reproducible manpage time stamps
```

For now, I favour retaining the authenticated Debian package source rather than automatically introducing a third-party repository.

## **Caddyfile formatting warning**

This is minor:

```
Caddyfile input is not formatted;
run the 'caddy fmt' command to fix inconsistencies
```

Caddy prefers tab indentation rather than the spaces used in our Ansible template.

You can preview the canonical formatting without modifying the file:

```
caddy fmt /etc/caddy/Caddyfile
```

Output example:

```caddy
# Managed by Ansible (steelcj.caddy). Site definitions belong in sites.d/.
{
	admin localhost:2019
	email admin@example.org
}

import /etc/caddy/sites.d/*.caddy
```

We should correct the role's `templates/Caddyfile.j2` rather than manually modifying an Ansible-managed configuration file.

## **Recommended testing architecture**

I am increasingly inclined to use both Incus containers and Incus virtual machines for our roles.

~~~mermaid
flowchart TD
    accTitle: Caddy role testing architecture
    accDescr: The steelcj.caddy role is tested in parallel using an Incus container for fast development and functional verification, and an Incus virtual machine for system-level and production-oriented verification. Both testing paths contribute to a production promotion candidate.

    ROLE["steelcj.caddy"]
    CT["<b>Incus container</b><br/>Fast development<br/>Syntax and convergence<br/>Idempotence<br/>Configuration rejection<br/>Website routing"]
    VM["<b>Incus virtual machine</b><br/>Kernel-level isolation<br/>Systemd hardening<br/>Reboot persistence<br/>Firewall integration<br/>TLS and production tests"]
    READY["Production promotion candidate"]

    ROLE --> CT
    ROLE --> VM
    CT --> READY
    VM --> READY

    classDef role fill:#f1f5f9,stroke:#64748b,color:#0f172a,stroke-width:2px
    classDef container fill:#eff6ff,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef vm fill:#faf5ff,stroke:#9333ea,color:#3b0764,stroke-width:2px
    classDef ready fill:#f0fdf4,stroke:#16a34a,color:#14532d,stroke-width:2px

    class ROLE role
    class CT container
    class VM vm
    class READY ready
~~~

This could eventually become a reusable testing convention across our entire modular provisioning framework.

## **Revised roadmap**

| Version   | Objective                                                    |
| --------- | ------------------------------------------------------------ |
| **0.1.0** | Functionally validated                                       |
| 0.1.1     | Canonical Caddyfile formatting, clearer negative tests, HTML dummy websites and browser access |
| 0.2.0     | Configurable systemd service hardening                       |
| 0.2.1     | Incus VM testing scenario and reboot validation              |
| 0.3.0     | Secure baseline and Foomuuri integration                     |
| 0.4.0     | Additional distribution support                              |
| 1.0.0     | Production-validated service foundation                      |

I would preserve v0.1.0 as our successful functional milestone. The next immediate step is to inspect the effective systemd service configuration and the installed Debian package revision.

We now have a working foundation, and equally importantly, a testing methodology that is already helping us identify what needs improvement.