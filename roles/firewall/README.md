# firewall

Installs UFW, allows SSH and explicitly configured TCP ports, applies default
network policies, and enables the firewall.

## Requirements

- Ubuntu or another distribution that supports UFW
- `root` or Ansible `become` access
- The `community.general` collection

Install required collections from the repository root:

```sh
ansible-galaxy collection install -r requirements.yaml
```

## Role Variables

| Variable | Required | Description |
|---|---|---|
| `ssh_port` | yes | TCP port opened for SSH. |
| `ufw_extra_ports` | yes | Host-specific TCP ports to allow. |

Example inventory values:

```yaml
ssh_port: 2222
ufw_extra_ports:
  - 80
  - 443
```

## What This Role Does

- Installs UFW.
- Allows inbound TCP connections on `ssh_port`.
- Allows each TCP port in `ufw_extra_ports`.
- Sets the default incoming policy to deny.
- Sets the default outgoing policy to allow.
- Enables UFW.

Because the incoming policy is deny, only SSH and ports listed in
`ufw_extra_ports` are allowed by this role.

> **Warning:** Ensure `ssh_port` and any required provider-firewall rule are
> reachable before enabling UFW.

## Example Playbook

```yaml
- hosts: all
  become: true
  roles:
    - role: firewall
```

## Dependencies

None.
