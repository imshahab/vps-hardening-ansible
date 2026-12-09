# users

Creates a password-capable sudo administrator account and installs an SSH public
key for that account.

## Requirements

- Ubuntu or another Linux distribution with the `sudo` group
- `root` or Ansible `become` access
- An SSH public key on the Ansible control machine
- The `ansible.posix` collection

Install required collections from the repository root:

```sh
ansible-galaxy collection install -r requirements.yaml
```

## Role Variables

| Variable | Required | Description |
|---|---|---|
| `admin_user` | yes | Name of the sudo administrator account. |
| `admin_user_password_hash` | yes | Password hash for the account, typically stored in Ansible Vault. |
| `admin_ssh_public_key_path` | yes | Path on the control machine to the public key file. |

Example inventory values:

```yaml
admin_user: admin
admin_ssh_public_key_path: ~/.ssh/id_ed25519.pub
```

Keep `admin_user_password_hash` in an encrypted vault variable, for example:

```sh
ansible-vault edit inventory/group_vars/all/vault.yaml
```

Use a valid shadow password hash rather than a plaintext password. The public
key lookup expands paths relative to the control machine.

## What This Role Does

- Creates or updates `admin_user` with `/bin/bash` and membership in `sudo`.
- Sets the account password from `admin_user_password_hash`.
- Adds the configured public key to the account's `authorized_keys`.

## Example Playbook

```yaml
- hosts: all
  become: true
  roles:
    - role: users
```

## Dependencies

None.
