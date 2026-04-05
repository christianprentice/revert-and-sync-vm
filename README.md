# Revert and Sync VM
## Overview
Ansible playbook to revert rhel-based libvirt VMs to snapshots and setup time to sync correctly.

## Prerequisites
- Ansible with `community.libvirt` collection
- Access to VMs via virsh (libvirt)
- SSH key authentication to VMs

## Usage
### Revert only
```bash
ansible-playbook -i inventory.ini revert_and_sync_time.yml -e "@secrets.yml" --ask-vault-password
```
### Revert specific VM
```bash
ansible-playbook -i inventory.ini revert_and_sync_time.yml -e "revert_target=rhel10" -e "@secrets.yml" --ask-vault-password
```

## Options
`-e "revert_target=n"`
    Sets target vm to be reverted. default is all.
