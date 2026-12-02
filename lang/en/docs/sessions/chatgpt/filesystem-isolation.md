**Excellent. The filesystem isolation profile is working as intended.** More importantly, the results demonstrate actual filesystem isolation within the running Caddy process, rather than simply confirming that systemd accepted our configuration.

## **Security progression**

Systemd service exposure score · Lower is better

**v0.2.1**

## **8.8**

Functional foundation

**v0.2.2**

## **6.4**

Initial service hardening

**Unreleased**

## **6.2**

Filesystem isolation

Cumulative score reduction

# **29.5%**

Total improvement

# **2.6 points**

Although the latest improvement is only 0.2 points, the actual security benefit is significant. We have reduced Caddy's ability to modify the filesystem independently of ordinary Unix file permissions.

## **Filesystem isolation results**

| Security control | v0.2.2             | Current          | Result |
| ---------------- | ------------------ | ---------------- | ------ |
| `ProtectSystem`  | `full`             | `strict`         | Passed |
| `ProtectHome`    | `no`               | `yes`            | Passed |
| `ReadWritePaths` | Not explicitly set | `/var/lib/caddy` | Passed |

The live process mount inspection is particularly valuable:

**Caddy service mount namespace**

```
/etc/caddy
```

Service configuration

Read-only

```
/srv/www
```

Published website content

Read-only

```
/var/lib/caddy
```

Persistent service state and certificate storage

Read-write

All three mount permission results match our intended policy. 

2026-12-01--21-27-09-ansible-role-caddy-filesystem-and-process-isolation-plan-and-kickoff(1).md



This is particularly appropriate for our secure static website hosting architecture. Caddy serves published content but cannot modify that content through its read-only mount namespace. The deployment mechanism remains responsible for publishing website files outside that namespace.

## **Phase one acceptance status**

| Acceptance check                          | Status                |
| ----------------------------------------- | --------------------- |
| Backward-compatible initial profile       | Static check passed   |
| Effective filesystem isolation properties | Confirmed             |
| Read-only configuration mount             | Confirmed             |
| Read-only website content mount           | Confirmed             |
| Read-write persistent state mount         | Confirmed             |
| Systemd security assessment               | 6.2 MEDIUM            |
| Full Molecule regression suite            | Awaiting recap        |
| Clean container destruction lifecycle     | Awaiting confirmation |

Your uploaded document contains the manual security assessment results, but not the latest Molecule execution recap. I would like to record that before declaring phase one fully validated.

## **Phase one report**

I have prepared our first formal phase report using your session naming convention and Markdown preferences.

**Download the phase-one** **report****⁠**

Web-ready Markdown · v0.1.0 · Provisional

The report includes the measured results, acceptance gates, accessible unrendered Mermaid navigation, references and remaining limitations. Its timestamp uses my execution environment's clock converted to Toronto time rather than your workstation clock.

## **Phase two preview**

Once phase one is accepted, I propose evaluating these additional process restrictions.

| Systemd directive         | Proposed value | Purpose                                  |
| ------------------------- | -------------- | ---------------------------------------- |
| `RestrictSUIDSGID`        | `true`         | Restrict creation of setuid/setgid files |
| `RestrictRealtime`        | `true`         | Prevent realtime scheduling              |
| `LockPersonality`         | `true`         | Prevent changes to execution personality |
| `SystemCallArchitectures` | `native`       | Restrict system calls to the native ABI  |

We will retain the existing filesystem restrictions and verify compatibility with Incus.

## **Updated development flowchart**

~~~mermaid
flowchart TD
    accTitle: Caddy incremental service hardening
    accDescr: Initial hardening and filesystem checks have passed. Full regression acceptance precedes further process restrictions.

    A["v0.2.1: 8.8 EXPOSED"]
    B["v0.2.2: 6.4 MEDIUM"]
    C["Filesystem isolation: 6.2 MEDIUM"]
    D{"Full regression acceptance?"}
    E["Process isolation"]
    F["Kernel and device protection"]
    G["Incus VM and reboot validation"]
    H["Secure baseline integration"]
    I["Production validation"]
    J["Investigate and remediate"]

    A --> B --> C --> D
    D -->|Yes| E --> F --> G --> H --> I
    D -->|No| J --> C

    classDef complete fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef current fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef proposed fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef remediate fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

    class A,B complete
    class C,D current
    class E,F,G,H,I proposed
    class J remediate
~~~

## **What I need next**

If the full Molecule test succeeded, simply provide its final recap. There is no need to repeat a successful test unnecessarily.

We can then consider publishing this increment and proceeding to phase two, with the next release number remaining your decision.