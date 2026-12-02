# Changelog

All notable changes to this repository are recorded here, in the format of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The repository follows [Semantic Versioning](https://semver.org/).

Write entries in the Unreleased section below as work happens. `scripts/cut-release.py` turns that section into a dated version section when a release is cut.

## [Unreleased]

## [0.2.3] - 2026-12-02

### Added

- Optional `filesystem` hardening profile with strict read-only filesystem mounts, protected homes and a writable Caddy state directory; the default `initial` profile is unchanged.
- Verify effective systemd filesystem settings and live mount permissions; run the existing Molecule regression tests with the filesystem profile and verify both document roots and persisted runtime configuration.

Runtime validation of the filesystem profile is pending.

## [0.2.2] - 2026-12-01

### Added - Initial configurable systemd service hardening

- Opt-in Caddy-specific systemd drop-in for service umask and Linux capability restriction, with explicit removal and attempted rollback on failure.
- Runtime process assertions, Molecule removal/reapplication and static site regression checks, plus an informational systemd exposure assessment.
- Document role consultation and the division of responsibility between secure baseline and application-specific security.

Runtime validation of this hardening change is pending.

## [0.2.1] - 2026-12-01

### added files listed below to repo

;-)

## [0.2.0] - 2026-12-01

### added HTML test sites

* YAML parsing                          Passed
* Jinja2 rendering for both sites       Passed
* Actual tab character verification     Passed
* Git whitespace validation             Passed
* Molecule integration test             Pending

### Misc Boilerplate

* added release cut and publish scripts and files
* moved en/docs into lang/en/docs
* added en/docs into lang/en/docs/sessions/chatgpt

- Announce the intentional negative test and confirm its exact validation failure, preserving genuine failures.
- Replace plain-text responses with two independent static HTML sites and assets under `/srv/www/` in Molecule only.
- Add an instance-specific, loopback-only Incus proxy on TCP 8080 and verify both virtual hosts from the controller.
- Verify HTML content type, distinct assets, missing-file 404 responses, static content permissions and loopback web binding.
- Use canonical tab indentation in the global Caddyfile template.
- Document browser testing and cleanup; retain v0.1.0 test evidence. Runtime validation of v0.1.1 remains pending.

## [0.1.0] - 2026-11-25

* Created repository
* Created version 0.1.0

## 0.1.0 - 2026-11-25

- Initial Debian 13 service foundation, authenticated APT installation and package-managed systemd service.
- Global Caddyfile, independent site and snippet directories, restrictive state permissions, staged validation and graceful activation with attempted rollback.
- Local Incus Molecule scenario adapted from the supplied Foomuuri role.
- Role selection findings and manual testing guide. Runtime validation pending.
