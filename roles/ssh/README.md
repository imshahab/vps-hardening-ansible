# ssh

Applies a minimal hardened OpenSSH server configuration and restarts or reloads
SSH after validated configuration changes.

## Requirements

- Ubuntu OpenSSH server
- `root` or Ansible `become` access
- The SSH public key must already be authorized for the target account
- The configured SSH port must be reachable before this role is applied

The role validates the resulting configuration with `sshd -t` before installing
it.

## Role Variables

| Variable | Required | Description |
|---|---|---|
| `ssh_port` | yes | Port on which the SSH daemon listens. |

Example inventory value:

```yaml
ssh_port: 2222
```

## What This Role Does

- Creates `/run/sshd` with `0755` permissions.
- Writes `/etc/ssh/sshd_config.d/01-hardening.conf` with:
  - The configured `Port`
  - `PermitRootLogin no`
  - `PasswordAuthentication no`
  - `KbdInteractiveAuthentication no`
  - `PubkeyAuthentication yes`
- Restarts `ssh.socket` on Ubuntu 22.10 and later, and restarts the `ssh`
  service.

> **Warning:** Confirm that key-based access works on `ssh_port` before closing
> the existing SSH session. The role disables password and root login.

## Example Playbook

```yaml
- hosts: all
  become: true
  roles:
    - role: ssh
```

## Dependencies

None.
