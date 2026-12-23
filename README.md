# ansible-storage

Deploys the object store and the backup server. This repository holds the playbooks, a thin inventory and our values. The roles come from collections.

## What it deploys

| App | Role | Tag |
| --- | --- | --- |
| Guest baseline | playbook `jacobpevans.platform.baseline` | `baseline` |
| Proxmox Backup Server | `jacobpevans.platform.proxmox_backup_server` | `pbs` |

## Layout

- `playbooks/site.yml`: every play of the group. One app: `--tags <tag>`.
- `inventory/`: which groups of guests belong here, and our values in `group_vars/`. The loader comes from `homelab-contracts`.
- `requirements.yml`: the collections and their versions.

## Installation

Install the pinned collections in the Nix development shell:

```sh
nix develop --command ansible-galaxy collection install -r requirements.yml -p .ansible/collections
```

## Usage

Semaphore runs this repository with the template `storage-proxmox-backup-server`. For a dry run, start the template with `--check --diff`.

A run reads these environment variables: `BAO_ADDR`, `BAO_CACERT`, `BAO_TOKEN`, `PROXMOX_SSH_KEY_PATH`,
`TOFU_INVENTORY_PATH` and `TOFU_INVENTORY_S3_URI`.

## Change it

Open a pull request against `main`. A change to a role belongs in its collection, a change to a value belongs here.

## Validate

```sh
nix develop --command env TOFU_INVENTORY_PATH="$PWD/tests/fixtures/inventory.json" ansible-playbook tests/verify_inventory.yml
nix develop --command pre-commit run --all-files
```
