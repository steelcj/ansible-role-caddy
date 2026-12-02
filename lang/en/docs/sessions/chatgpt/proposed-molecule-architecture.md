# Proposed Molecule architecture

**Yes. I would like to add an Incus VM testing scenario to Molecule**, while retaining our existing container scenario.

Containers and virtual machines provide complementary validation. In particular, Incus containers impose compatibility restrictions that prevent us from fully evaluating certain systemd hardening directives.

## Proposed Molecule architecture

```
molecule/
├── default/          # Existing Debian 13 Incus container
└── debian13-vm/      # Proposed Debian 13 Incus VM
```

| Validation                        | Container | VM      |
| --------------------------------- | --------- | ------- |
| Installation and configuration    | Yes       | Yes     |
| Idempotence                       | Yes       | Yes     |
| Static website regression         | Yes       | Yes     |
| Configuration recovery            | Yes       | Yes     |
| Filesystem isolation              | Yes       | Yes     |
| Process restrictions              | Yes       | Yes     |
| Full systemd sandboxing           | Limited   | Yes     |
| Kernel protection                 | Limited   | Yes     |
| Device isolation                  | Limited   | Yes     |
| Independent kernel                | No        | Yes     |
| System reboot validation          | Limited   | Yes     |
| HTTPS and certificate persistence | Possible  | Planned |
| Foomuuri integration              | Limited   | Planned |

## **Revised development sequence**

I recommend moving VM testing forward in our roadmap, immediately after process isolation and **before kernel and device hardening**.

~~~mermaid
flowchart TD
    accTitle: Caddy hardening and virtual machine validation
    accDescr: Complement container testing with virtual machine testing before introducing advanced hardening controls.

    A["v0.2.3 validated and published"]
    B["Phase two: process isolation"]
    C["Container regression testing"]
    D["Phase three: Incus VM scenario"]
    E["VM baseline and reboot validation"]
    F["Phase four: kernel and device protection"]
    G["Container regression testing"]
    H["VM security validation"]
    I{"Both environments pass?"}
    J["Investigate and remediate"]
    K["Secure baseline and Foomuuri integration"]
    L["Production validation"]

    A --> B --> C --> D --> E --> F
    F --> G --> I
    F --> H --> I
    I -->|No| J --> F
    I -->|Yes| K --> L

    classDef complete fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef current fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef vm fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef future fill:#f1f5f9,stroke:#475569,color:#1e293b
    classDef failure fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

    class A complete
    class B current
    class C,G container
    class D,E,H vm
    class F,I,K,L future
    class J failure
~~~

## **Running the tests**

Once implemented, the proposed workflow would be:

**Fast development cycle:**

```
molecule test -s default
```

**Virtual machine validation:**

```
molecule test -s debian13-vm
```

**Complete pre-release validation:**

```
molecule test --all
```

## **Architectural principles**

- Reuse common Molecule test playbooks wherever practical.
- Keep platform-specific provisioning separate.
- Avoid duplicating regression tests.
- Use distinct instance names and browser proxy ports.
- Never weaken container isolation to make hardening tests pass.
- Record effective runtime restrictions independently for each environment.
- Keep VM testing optional for developers without hardware virtualization.

## **What we gain**

The VM scenario will provide a much more representative environment for validating an internet-facing Debian server, particularly when we introduce `NoNewPrivileges`, kernel protection, device isolation, firewall configuration and reboot persistence.

It will not replace testing on an actual production-like server, but it will substantially improve our confidence before deployment.

**My recommendation is to keep the current phase-two patch focused on process isolation, then introduce the VM scenario as its own development increment.** That separates application changes from testing infrastructure changes and makes failures easier to diagnose.

This is a proposed adjustment to our roadmap and kickoff. VM provisioning and compatibility have not yet been implemented or tested.