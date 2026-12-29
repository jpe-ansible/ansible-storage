# ansible-storage

Deploys the object store and the backup server. This repository holds the playbooks, a thin inventory and our values. The roles come from collections.

## What it deploys

| App | Role | Tag |
| --- | --- | --- |
| Guest baseline | playbook `jacobpevans.platform.baseline` | `baseline` |
| Proxmox Backup Server | `jacobpevans.platform.proxmox_backup_server` | `pbs` |
| RustFS, the S3 object store: program, buckets, logins, lifecycle rules | `jacobpevans.platform.object_storage` | `object_storage` |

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

Semaphore runs this repository with the templates `storage-proxmox-backup-server` and `storage-object-storage`. For a dry
run, start a template with `--check --diff`.

A run reads the published inventory from OpenBao, so the store can be repaired from here while it does not answer. Only the
guests that other repositories publish in the store are missing from such a run.

A run reads these environment variables: `BAO_ADDR`, `BAO_CACERT`, `BAO_TOKEN`, `OBJECT_STORAGE_ROOT_USER`,
`OBJECT_STORAGE_ROOT_PASSWORD`, `PROXMOX_DOMAIN`, `PROXMOX_SSH_KEY_PATH`, `SECRET_STORE_ARRANGEMENT_ROLE_ID`,
`SECRET_STORE_ARRANGEMENT_SECRET_ID`, `TOFU_INVENTORY_PATH` and `TOFU_INVENTORY_S3_URI`.

## Change it

Open a pull request against `main`. A change to a role belongs in its collection, a change to a value belongs here.

## Validate

```sh
nix develop --command env PROXMOX_DOMAIN=example.test \
  TOFU_INVENTORY_PATH="$PWD/tests/fixtures/inventory.json" ansible-playbook tests/verify_inventory.yml
nix develop --command ansible-lint
nix develop --command pre-commit run --all-files
```
