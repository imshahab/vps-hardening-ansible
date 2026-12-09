# fail2ban

Installs and configures Fail2ban to protect the SSH service using the systemd
backend.

## Requirements

- Ubuntu or another distribution using APT and systemd
- `root` or Ansible `become` access
- An OpenSSH service

## Role Variables

| Variable | Required | Description |
|---|---|---|
| `ssh_port` | yes | SSH port monitored by the `[sshd]` jail. |

Example inventory value:

```yaml
ssh_port: 2222
```

The generated `/etc/fail2ban/jail.local` uses these fixed jail values:

| Setting | Value |
|---|---|
| `enabled` | `true` |
| `backend` | `systemd` |
| `maxretry` | `5` |
| `bantime` | `1h` |
| `findtime` | `10m` |

## What This Role Does

- Installs Fail2ban.
- Writes `/etc/fail2ban/jail.local`.
- Restarts Fail2ban when configuration changes.
- Enables and starts the Fail2ban systemd service.

## Example Playbook

```yaml
- hosts: all
  become: true
  roles:
    - role: fail2ban
```

## Dependencies

None.
