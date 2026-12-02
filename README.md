# Ansible role caddy

Released baseline: 0.2.3. See `VERSION` for the repository version and `CHANGELOG.md` for unreleased changes.

Role: `steelcj.caddy`

Establish the Caddy service foundation of MCSPF on Debian 13 (trixie). The role is deliberately independent of website publishing, site definitions and firewall policy. It uses Debian's authenticated APT sources and preserves the package's systemd unit and dedicated service account.

## Example playbook

```yaml
---
- name: Establish the Caddy service foundation
  hosts: caddy_servers
  become: true
  gather_facts: true
  roles:
    - role: steelcj.caddy
      caddy_email: admin@example.org
```

Use a real email address for production ACME notifications. The default is empty and automatic HTTPS remains enabled for any subsequently configured sites. No public site, DNS change, certificate request for a public hostname or firewall opening is introduced by the foundation alone.

To use the role in an ordinary playbook, install or link the extracted directory under the name `steelcj.caddy` in your Ansible roles path. For example, from the extracted repository:

```sh
mkdir -p ~/.ansible/roles
ln -s "$PWD" ~/.ansible/roles/steelcj.caddy
```

The Molecule scenario uses the checkout directly and does not need that link. The production prerequisites are `foundation_ssh` and `baseline_secure`; they are not role dependencies automatically executed by this role.

## Role variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `caddy_email` | `""` | Optional global ACME account email. |
| `caddy_package_version` | `""` | Exact APT package version if supplied; otherwise install the trusted candidate if absent. |
| `caddy_apt_cache_valid_time` | `3600` | Maximum age of APT metadata in seconds. |
| `caddy_hardening_state` | `unmanaged` | `present` applies the selected policy, `absent` removes its managed drop-in, `unmanaged` leaves it alone. |
| `caddy_hardening_profile` | `initial` | `initial` preserves v0.2.2; `filesystem` adds read-only filesystem isolation and protects home directories; `process` adds process restrictions to `filesystem`. |

No external package repository is added. APT is expected to have trustworthy sources and keyrings already configured; the role does not audit source trust overrides. The package is not automatically upgraded on every run. Exact version selection is not an APT hold or a snapshot pin; an existing newer version is not deliberately downgraded. Review `apt-cache policy caddy` and the distribution's security maintenance before promotion. The package in Debian trixie is not necessarily the newest upstream Caddy.

## Configuration architecture

```text
/etc/caddy/                 root:caddy 0750
├── Caddyfile               root:caddy 0640
├── snippets/               root:caddy 0750
└── sites.d/                root:caddy 0750
/var/lib/caddy/             caddy:caddy 0700
```

The default global configuration is:

```caddyfile
{
	admin localhost:2019
}

import /etc/caddy/sites.d/*.caddy
```

An empty site directory is intentional. Snippets are available for explicit import by site fragments, not imported indiscriminately. Caddy manages its certificate and configuration storage under its package-provided home. Do not grant publishing accounts membership in the service group or write access to configuration or state. The local TCP admin endpoint is not an authentication boundary against local users; trusted local accounts are a prerequisite. Unix-socket administration is a future hardening decision.

The role stages a changed global file in `/etc/caddy`, validates the complete configuration with the Caddy service identity and normal Debian HOME, atomically copies it into place, then reloads an active service or starts an inactive one. A failed validation leaves the previous file untouched. If activation fails, the role attempts to restore the previous file and runtime configuration and fails the play; a failed rollback needs manual intervention. Temporary staging files are removed. There is no persistent backup of the prior global file; retain the authoritative configuration in version control and back up existing installations before adoption.

An existing global Caddyfile is replaced by the role. Migrate inline sites into `sites.d` first. Site files are not created, purged, chmodded or updated by the role. Ensure fragments are readable by Caddy and writable only by trusted administrators. Reapplying the role with unchanged global content does not reload Caddy; external site changes need their own validation and reload. The role does not serialize competing external configuration writers: run provisioning serially. Custom service units, custom environment files, custom admin endpoints and other Caddy installation layouts have not been supported or validated. Check mode covers assertions and APT only, not configuration or runtime validation.

## Optional service hardening

Set `caddy_hardening_state: present` to opt in to the initial service policy. It sets `UMask=0027` and restricts the capability bounding and ambient sets to `CAP_NET_BIND_SERVICE`. The role preserves the package unit and all unrelated drop-ins. The role checks the running process's umask and capability masks, not just the declared unit settings.

Changing the policy requires a **service restart**, unlike a Caddyfile reload. The role verifies the unit and local admin API and attempts recovery on activation failure. On a new installation, the foundation currently starts the service before applying the optional policy; maintain the inherited closed ingress boundary until validation. Use a maintenance window for existing services. `absent` explicitly removes the role-owned drop-in and restarts if needed; `unmanaged` does not undo an already applied policy. Do not edit the managed drop-in directly. Check mode does not simulate policy activation.

The initial policy intentionally leaves Incus-generated compatibility overrides alone. To opt in to the new filesystem profile, set both variables:

~~~yaml
caddy_hardening_state: present
caddy_hardening_profile: filesystem
~~~

This adds `ProtectSystem=strict`, `ProtectHome=true` and `ReadWritePaths=/var/lib/caddy`. The package's private temporary directories remain writable, and API filesystems have separate protection requirements. Site content must be outside protected home directories, and file-based logging or custom state paths outside `/var/lib/caddy` are not supported by this profile. Do not add broad writable paths as a workaround. The role requires the effective settings and checks actual mount flags using `findmnt` (Debian's util-linux). The default profile is unchanged; select `initial` to revert the additional filesystem settings. The existing activation transaction attempts rollback on failure. The default Molecule scenario now explicitly selects `process`. Kernel and device isolation, low-port binding, public TLS and VM validation remain future gates. See [service hardening design](lang/en/docs/design/caddy-systemd-hardening-v0.1.0.md).

To opt in to the proposed cumulative process profile:

~~~yaml
caddy_hardening_state: present
caddy_hardening_profile: process
~~~

This retains the filesystem policy and adds `RestrictSUIDSGID=true`, `RestrictRealtime=true`, `LockPersonality=true` and a reset followed by `SystemCallArchitectures=native`. The role checks loaded settings, native ABI representation and live non-root/seccomp evidence. Loaded settings and filter counts do not prove individual denial behaviour; the scenario reports transient-unit startup compatibility for each directive and compares live evidence across profile transitions. `NoNewPrivileges` is not explicitly changed, and its effective process value is recorded separately. No Incus overrides are changed. See [systemd.exec](https://www.freedesktop.org/software/systemd/man/257/systemd.exec.html). Individual denial probes, hardening activation failure recovery, and VM validation remain outstanding. Select `filesystem` to revert the additional process policy.

## Testing

The scenario follows `ansible-role-foomuuri`: Molecule's built-in default driver runs local Incus commands, and `community.general.incus` supplies Ansible connectivity without SSH. It creates an unprivileged Debian 13 system container using `images:debian/13`, bootstraps Python and sudo, converges twice, verifies, and destroys. No privileged mode or Docker is required. The fixed test container name `caddy-molecule-debian13` is reserved for this scenario; a marker guards against accidental deletion of unrelated instances. Do not run two scenarios concurrently under the same name. The local Incus project is `default`.

Activate Python venv if you are using one

```bash
source ~/.venvs/ansible/current/bin/activate
```

Setup and run you molecule tests

```sh
incus list local:
incus image list images: debian/13 --format table
molecule test
```

See [the Incus testing guide](lang/en/docs/guides/manual-testing/molecule-incus-testing-v0.1.1.md) for setup and debugging. The scenario tests two loopback-only static HTML virtual hosts, distinct file contents, missing-file responses, service identity, permissions, local admin binding, idempotence, candidate rejection and graceful reload. It also verifies HTTP requests from the controller through an Incus proxy. It does not issue a public ACME certificate or test the complete MCSPF baseline/firewall.

### Browser testing

Run `molecule test --destroy=never` to retain the container and its proxy. The scenario automatically creates `caddy-browser`, which forwards controller `127.0.0.1:8080` to container `127.0.0.1:8080`. Port 8080 must be free on the controller. No LAN or public listener is added, and the Caddy administration API on port 2019 is not forwarded. The scenario does not edit the controller's hosts file.

On the controller, add this line manually using `sudoedit /etc/hosts` (avoid duplicate or conflicting entries):

```text
127.0.0.1 first.example.test second.example.test
```

Open [First test site](http://first.example.test:8080/) or [Second test site](http://second.example.test:8080/). Each has a separate document root under `/srv/www/`, an HTML page and a distinct `fixture.txt` asset. For a command-line test without modifying `/etc/hosts`, use `curl --noproxy '*' --resolve first.example.test:8080:127.0.0.1 http://first.example.test:8080/`.

The intentional negative test still displays an Ansible failure; the preceding announcement and subsequent success message identify the expected rejection. The final recap should have `failed=0`, `rescued=1` for the test container, and a successful scenario. `molecule destroy` deletes the owned container and its instance-specific proxy; remove the hosts entry manually when no longer required.

| Platform | Role | Result |
| --- | --- | --- |
| Debian 13 Incus | 0.1.0 | Passed on the user's local controller, 2026-12-01 (Molecule exit 0; idempotence and verify successful; destruction bypassed). |
| Debian 13 Incus | 0.1.1 | Pending local integration testing. |

## Role selection and license

See [role selection findings](lang/en/docs/design/role-selection-v0.1.0.md). The code and adapted Molecule harness use Apache-2.0, matching the supplied Foomuuri role. See [LICENSE](LICENSE). This is a development draft, not a production-validated release.
