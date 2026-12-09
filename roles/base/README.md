# base

Prepares an Ubuntu VPS for hardening by refreshing the APT package cache,
optionally applying a safe system upgrade, and enabling unattended security
updates.

## Requirements

- Ubuntu
- `root` or Ansible `become` access
- Python 3 and APT

The role uses only modules included with Ansible Core.

## Role Variables

This role reads the following host or group variable:

| Variable | Default | Description |
|---|---|---|
| `run_system_upgrade` | required from inventory | Set to `true` to run a safe APT upgrade, or `false` to skip it. |

Example inventory value:

```yaml
run_system_upgrade: true
```

## What This Role Does

- Updates the APT package cache.
- Runs `apt upgrade` in safe mode, removes unused packages, and cleans the APT
  cache when `run_system_upgrade` is enabled.
- Installs `unattended-upgrades` and `apt-listchanges`.
- Copies `20auto-upgrades` to `/etc/apt/apt.conf.d/20auto-upgrades`.

## Example Playbook

```yaml
- hosts: all
  become: true
  roles:
    - role: base
```

## Dependencies

None.
