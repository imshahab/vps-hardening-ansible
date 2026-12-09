# VPS Hardening

An Ansible playbook for hardening a freshly provisioned Ubuntu VPS, created as part of my DevOps learning journey. It updates the package cache and optionally upgrades the system, enables unattended security updates, creates a sudo admin user, installs and configures Fail2ban, configures SSH, and enables UFW. These are the steps I used to perform manually as the first thing I did on every server I provisioned.

## Requirements

- Ansible on the control machine
- A reachable VPS with SSH access and Python 3
- Ansible Vault password for the encrypted variables

Install the required Ansible collections:

```sh
ansible-galaxy collection install -r requirements.yaml
```

## Configure

Set the VPS address, initial SSH user, and current SSH port in
`inventory/hosts.yaml`. If creating a new inventory, use
`inventory/hosts.yaml.example` as a starting point.

Review `inventory/group_vars/all/vars.yaml` for the admin username, local SSH
public-key path, desired SSH port, extra UFW ports, and system-upgrade setting.
Ensure `admin_user_password_hash` is set in the encrypted
`inventory/group_vars/all/vault.yaml`; edit it with `ansible-vault edit`.

Before applying, make sure the desired SSH port is reachable through any
provider firewall and that the configured public key is available. The playbook
disables root and password SSH login and denies other incoming traffic unless
you list ports in `ufw_extra_ports`.

## Run

```sh
ansible all -m ping --ask-vault-pass
ansible-playbook harden.yaml --ask-vault-pass
```

After hardening, connect with the configured admin user and SSH port. Update
`inventory/hosts.yaml` to use these for subsequent Ansible runs.
