# Testing ansible-role-caddy with Molecule and Incus

Version: 0.1.1

Date: 2026-12-01

Adapted from the supplied Foomuuri manual-testing guide. Run the commands on the controller where Incus is installed and initialized, not on a production Caddy server.

## Prepare the controller

Activate your existing Ansible development environment, or create a dedicated one. The existing Foomuuri workflow uses the current Ansible venv.

```sh
. ~/.venvs/ansible/current/bin/activate
python -m pip install molecule ansible-lint yamllint
ansible --version
molecule --version
incus list local:
incus image list images: debian/13 --format table
```

The Incus client must be permitted to operate the local server without sudo. No additional Molecule driver is needed. The scenario installs `community.general` 13.5.1 from Galaxy; use an ansible-core release compatible with it (the intended development environment is ansible-core 2.20). Internet access is needed to fetch the image, collection and Debian packages on the first run. Incus must have functioning storage and container networking.

## Run the scenario

From the root of your existing role checkout (after applying the feature patch), run:

```sh
molecule test
```

The sequence is dependency, destroy, syntax, create, prepare, converge, idempotence, verify, destroy. It uses `caddy-molecule-debian13` in the local default project; any existing container with this role's ownership marker is disposable. A container without the marker causes a refusal. Run only one instance of the scenario at a time.

## Browser access

For manual testing, retain the container:

~~~bash
molecule test --destroy=never
~~~

The `create` action adds the instance-specific Incus proxy `caddy-browser`. It listens on the controller's IPv4 loopback `127.0.0.1:8080` and connects to the container's IPv4 loopback on port 8080. TCP 2019 is not forwarded. The fixed controller port must be available; if another service is using it, inspect the conflict rather than stopping unrelated services. The scenario does not modify Incus profiles, DNS, firewall rules or the controller's `/etc/hosts`.

~~~mermaid
flowchart TD
    accTitle: Local browser access to Caddy test websites
    accDescr: Two reserved test hostnames resolve to workstation loopback. An instance-specific Incus TCP proxy forwards HTTP to container loopback, where Caddy selects independent document roots using the Host header. The admin API is not forwarded.
    B["Controller browser: port 8080"] --> H["127.0.0.1:8080"]
    H --> P["Incus proxy: caddy-browser"]
    P --> C["Container: 127.0.0.1:8080"]
    C --> A["first.example.test: /srv/www/first.example.test"]
    C --> D["second.example.test: /srv/www/second.example.test"]
    E["Admin API: container loopback 2019 only"]
    classDef local fill:#eff6ff,stroke:#2563eb,color:#172554
    classDef site fill:#f0fdf4,stroke:#16a34a,color:#14532d
    classDef admin fill:#fff7ed,stroke:#c2410c,color:#7c2d12
    class B,H,P,C local
    class A,D site
    class E admin
~~~

On the workstation, use `sudoedit /etc/hosts` to add the following line once. Check for existing conflicting mappings first.

~~~text
127.0.0.1 first.example.test second.example.test
~~~

Open [First test site](http://first.example.test:8080/) and [Second test site](http://second.example.test:8080/). Both pages include a link to the other site and a link to an independent static file. If the browser forces HTTPS or uses a proxy, allow local HTTP for these reserved test names and bypass the proxy.

### Test without editing the hosts file

~~~bash
curl --noproxy '*' --resolve first.example.test:8080:127.0.0.1 http://first.example.test:8080/
curl --noproxy '*' --resolve second.example.test:8080:127.0.0.1 http://second.example.test:8080/
curl --noproxy '*' --resolve first.example.test:8080:127.0.0.1 http://first.example.test:8080/fixture.txt
curl --noproxy '*' --resolve second.example.test:8080:127.0.0.1 http://second.example.test:8080/fixture.txt
~~~

The HTML titles/headings are different, and the asset responses are `first-site-asset` and `second-site-asset` respectively. Automated verification uses explicit Host headers, so no host file changes are needed for Molecule.

### Expected negative test

Look for the `NEGATIVE TEST` announcement followed by the candidate validation error mentioning `invalid-test.caddy` and `invalid_directive_for_molecule`. This is intentional, and the verification asserts the exact failure and continued service of both sites. Look for `Expected validation rejection confirmed` and the final `PASS` messages. An unexpected failure is not suppressed. The recap should contain `failed=0` and `rescued=1` for the test container.

### Cleanup

~~~bash
molecule destroy
incus list local:
~~~

Deleting the owned disposable container removes its proxy automatically. Remove only the test hosts entry you added using `sudoedit /etc/hosts`. No production site configuration is involved.

## Troubleshoot

```sh
molecule test --destroy=never
incus exec local:caddy-molecule-debian13 -- bash
systemctl status caddy --no-pager
journalctl -u caddy --no-pager -n 100
caddy version
runuser -u caddy -- env HOME=/var/lib/caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
ss -ltn
exit
molecule destroy
```

You can also run individual actions: `molecule dependency`, `molecule create`, `molecule prepare`, `molecule converge`, `molecule idempotence`, `molecule verify`, and `molecule destroy`. The test fragments only listen on container loopback, and use reserved `.test` names with explicit HTTP, so no public certificates or DNS records are needed.

## Record results

Record the controller's Ansible, Molecule, community.general and Incus versions, the actual Debian image fingerprint, installed Caddy package version, and the scenario recap. Idempotence should show no changes on the second converge, and all verification steps should pass (the intentionally rejected invalid configuration is rescued). Version 0.1.0 passed the user's local Molecule test on 2026-12-01 (exit code 0; idempotence and verification passed; destruction bypassed). Its installed Caddy package was `2.6.2-12+deb13u1`. The v0.1.1 changes have not yet been run in Incus; record fresh results before promotion.
