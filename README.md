guiand888.maintenance_borgmatic_backup
=======================================

# Purpose
Triggers a borgmatic backup inside every borgmatic container on a host — discovered automatically by name, or pinned by an explicit list — as its own gate-quality phase, separate from any change/update role.

Extracted from the `borgmatic create` calls in `ansible-gafr`'s `playbooks/maintenance/scopes/monthly_mailgafr.yml` and `playbooks/maintenance/scopes/monthly_cloudovh1.yml` — and fixes a real defect present in both: `community.docker.docker_container_exec` never fails on a non-zero exit code, so those playbooks report every backup as successful even when borgmatic itself failed inside the container. This role adds the explicit `rc` check that was missing. See "Why this role checks rc explicitly" below.

# Features
- Auto-discovers borgmatic containers by name substring, so a new container is backed up the moment it exists rather than waiting for someone to add it to a hardcoded list — the actual gap that left a third host's (`gafr-bigdocker2`) borgmatic container unbacked-up by either source playbook.
- Explicit `_containers` override for a host that needs a pinned, deterministic set instead — used as-is, no discovery at all.
- Asserts every container's exit code against an explicit allow-list — the actual fix for the silent-success defect described above.
- Fails loudly, by default, if discovery finds nothing to back up.
- Records a per-container `container`/`rc`/`stdout_tail` result fact for a calling playbook to assert a fleet-wide gate on.

# Instructions

## Required Variables
None. Every variable has a default suitable for a host running one or more borgmatic containers with "borgmatic" somewhere in their names. `tasks/assert.ansible.yml` still asserts the *shape* of the optional knobs (non-empty command, non-empty `_allowed_rcs`, `_containers` actually a list) — see that file's own comments for why.

## Optional Variables
| Variable | Default | |
|---|---|---|
| `maintenance_borgmatic_backup_enable` | `true` | Master switch. When `false`, the role does nothing at all, including the knob-shape assert. |
| `maintenance_borgmatic_backup_containers` | `[]` | Explicit container name list. Empty means auto-discover instead. |
| `maintenance_borgmatic_backup_discover_name_contains` | `borgmatic` | Substring matched against container names when `_containers` is empty. |
| `maintenance_borgmatic_backup_command` | `borgmatic create` | Command run inside each container. Overridable for testing without touching real config. |
| `maintenance_borgmatic_backup_allowed_rcs` | `[0]` | Exit codes treated as success. See "Why this role checks rc explicitly" below. |
| `maintenance_borgmatic_backup_fail_on_empty_discovery` | `true` | Fail if discovery resolves zero containers, instead of silently doing nothing. |

## Example Playbook
```yaml
- hosts: mail.guillaumea.fr
  tasks:
    - name: Back up borgmatic containers
      ansible.builtin.include_role:
        name: guiand888.maintenance_borgmatic_backup
      vars:
        maintenance_borgmatic_backup_discover_name_contains: "borgmatic-mailcow"
```

```yaml
# Pinning an explicit, deterministic set instead of discovery
- hosts: cloudovh1.forwardventures.tech
  tasks:
    - name: Back up borgmatic containers
      ansible.builtin.include_role:
        name: guiand888.maintenance_borgmatic_backup
      vars:
        maintenance_borgmatic_backup_containers:
          - nextcloud-borgmatic-1
          - borgmatic-borgmatic-1
```

## Why this role checks rc explicitly
`community.docker.docker_container_exec` was verified against its own module source (community.docker 5.2.1, the version installed while building this role): on a real run it always calls `exit_json(changed=true, stdout=..., stderr=..., rc=<exit code>)` and never calls `fail_json` for a non-zero exit code. That's by design — the module's job is to run a command and report what happened, not to decide what counts as failure for every possible use. But left unchecked at the call site (as both source playbooks are today), it means "the task succeeded" and "borgmatic actually took a backup" become two unrelated facts — a hung repository lock, a broken passphrase, or borgmatic exiting 2 on a genuine backup error all look identical to a clean run.

This role closes that gap with one explicit assertion (`tasks/backup.ansible.yml`) comparing every executed container's `rc` against `maintenance_borgmatic_backup_allowed_rcs`. The check itself is not optional — only the allow-list it checks against is. See "Compatibility" below for what "executed" means under `--check`.

## Deliberately not merged into docker_orchestration
Backup and change stay in separate roles on purpose. If this logic lived inside the change/update role instead, each host would be backed up immediately before its own update — which means there is never a point where the *whole fleet* has a verified restore point before *any* host starts changing. A fleet-wide backup phase that completes before the fleet-wide change phase starts is the entire point of a backup gate; folding backup into the per-host change role would quietly defeat that.

# Requirements
- `community.docker` (Ansible Galaxy collection), for `docker_host_info` and `docker_container_exec`. Not a role dependency (`meta/main.yml` `dependencies: []` is correct) — install with `ansible-galaxy collection install -r requirements.yml`.
- The Docker SDK for Python (or a Docker daemon reachable per the collection's own connection options) on whichever host actually runs the containers — this role targets that host directly, it does not delegate to a controller.

# Compatibility
Targets RHEL-family (EL 8/9, Fedora) and Debian-family (Debian bullseye/bookworm, Ubuntu focal/jammy/noble) hosts. Requires Ansible >= 2.12 and the `community.docker` collection (`requirements.yml`, pinned `>=3.0.0`; 5.2.1 was what this role was developed and verified against).

**Check-mode finding (verified against the installed module source, not assumed):** `community.docker.docker_container_exec`'s own `DOCUMENTATION` declares `attributes.check_mode.support: none`, and its `main()` builds its `AnsibleModule` wrapper without `supports_check_mode=True`. Ansible's `AnsibleModule.__init__` contains `if self.check_mode and not self.supports_check_mode: self.exit_json(skipped=True, ...)`, which fires *before* the module ever talks to Docker. So under `--check`, the backup command is never actually executed inside the container — the task is skipped outright, with no `rc` in the result. This is the opposite of "the module quietly runs it for real" — it is a hard, declared skip. `tasks/backup.ansible.yml`'s per-item assert is written around this precisely: it gates on `item.rc is defined`, so a genuinely skipped (check-mode) item is excused, but any container that *did* run — in check mode or not — always has an integer `rc` (0 included) and is never excused from the check. A real backup failure can never hide behind `--check`.

`community.docker.docker_host_info` (used for auto-discovery) is the opposite case: it declares `supports_check_mode: true` and performs no mutation, so it genuinely runs the real Docker API call under `--check` too — there's no simulated result to fall back on. `tasks/discover.ansible.yml` only excuses that call's failure under check mode when there is no Docker daemon to talk to at all (this repo's own dockerless test/dev host); a real host with real Docker behaves identically whether or not `--check` is passed.

This role does not set `become` on any task — `docker_container_exec` and `docker_host_info` talk to the local Docker socket as whichever user runs Ansible on the target host. If that user isn't in the host's `docker` group, set `become: true` at the call site (with a comment there, per this repo's convention, explaining why).

No test in this repo makes a real Docker API call — there is no Docker daemon or borgmatic container on the machine this role was built on. `tests/test.yml -e maintenance_borgmatic_backup_enable=false` is the verified path (dispatcher/lint gates only); see the role's commit for the exact lint/syntax output.

# License
- AGPLv3

# Maintainers
Guillaume A.
  - Contact: [mail@guillaumea.fr](mailto:mail@guillaumea.fr)
  - Blog: https://blog.guillaumea.fr
