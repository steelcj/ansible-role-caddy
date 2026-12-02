# filesystem-and-process-isolation-deliverables-testing

**Download the plan-and-kickoff Markdown** **document****⁠**

Document v0.1.0 · Accessible Mermaid navigation · Canadian English

**Download the v0.2.2 filesystem isolation** **patch****⁠**

11 files changed · 333 insertions · 4 deletions · No version bump

The patch also installs the plan-and-kickoff document under `lang/en/docs/sessions/chatgpt/`, so you do not need to copy it there separately.

## **Markdown conventions**

The session document includes:

- Timestamped filename and session-specific YAML front matter.
- Independent document versioning.
- Colourful, accessible Mermaid flowcharts.
- Triple-tilde code fences.
- Navigable charts with reciprocal return links.
- Accessible text alternatives.
- APA 7 references with reciprocal citation anchors.
- Resources, License and Changelog sections.
- No numbered headings, em dashes or unnecessary horizontal rules.
- No rendered SVG or CSS in place of Mermaid source.

## **Phase one: filesystem isolation**

I have introduced an optional hardening profile while preserving the existing v0.2.2 behaviour.

| Variable                  | Default     |
| ------------------------- | ----------- |
| `caddy_hardening_state`   | `unmanaged` |
| `caddy_hardening_profile` | `initial`   |

The new profile is explicitly enabled using:

~~~yaml
caddy_hardening_state: present
caddy_hardening_profile: filesystem
~~~

It introduces three additional systemd directives:

~~~ini
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/caddy
~~~

These restrict filesystem writes while retaining access to Caddy's persistent state directory. Private temporary directories and API filesystems remain subject to separate systemd controls. 



## **Development workflow**

Here is the unrendered Mermaid source for the proposed development sequence.

~~~mermaid
flowchart TD
    accTitle: Incremental Caddy filesystem and process isolation
    accDescr: Progress from the published v0.2.2 baseline through independently validated security improvements.

    A["v0.2.2 published"]
    B["Exposure: 6.4 MEDIUM"]
    C["Phase one: filesystem isolation"]
    D["Molecule regression tests"]
    E{"Effective restrictions verified?"}
    F["Investigate and remediate"]
    G["Phase two: process isolation"]
    H["Phase three: kernel and device protection"]
    I["Phase four: Incus VM validation"]

    A --> B --> C --> D --> E
    E -->|No| F --> C
    E -->|Yes| G --> H --> I

    classDef complete fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef current fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef decision fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef remediation fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef proposed fill:#f3e8ff,stroke:#9333ea,color:#581c87

    class A,B complete
    class C,D current
    class E decision
    class F remediation
    class G,H,I proposed
~~~

## **Apply the patch**

From your repository root:

```
git apply --check ansible-role-caddy-v0.2.2-filesystem-isolation.patch
git apply ansible-role-caddy-v0.2.2-filesystem-isolation.patch
```

Then run:

```bash
molecule destroy
molecule test --destroy=never
```

The Molecule scenario automatically selects the new filesystem profile.

## **Validation performed**

| Check                                      | Status    |
| ------------------------------------------ | --------- |
| Authoritative repository version 0.2.2     | Confirmed |
| Git patch applicability                    | Passed    |
| Patch application on clean copy            | Passed    |
| YAML parsing and duplicate-key detection   | Passed    |
| Conditional expression types, 132 entries  | Passed    |
| Initial policy byte-for-byte compatibility | Passed    |
| New filesystem policy template rendering   | Passed    |
| Git whitespace validation                  | Passed    |
| Markdown front matter and navigation       | Passed    |
| Actual Molecule integration                | Pending   |
| Mermaid rendering in Typora                | Pending   |

## **Implementation decisions and limitations**

The initial profile remains the default. The new profile verifies both effective systemd properties and actual mount permissions in the running Caddy process's mount namespace.

Custom writable directories and file-based logging outside `/var/lib/caddy` are deferred. No Incus compatibility overrides, package units, release-management scripts or version files have been modified.

The session document timestamp was generated using my execution environment's clock converted to America/Toronto, rather than your workstation's clock, which I cannot access directly.

For this increment, we are concentrating exclusively on filesystem isolation. Additional process restrictions will follow once this patch passes your local Molecule tests.