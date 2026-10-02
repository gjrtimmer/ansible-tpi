# Vault Backup

Daily Vault raft snapshot to NFS. Installed on **every** host in the `vault`
group, but a snapshot is only taken on the **active node**: the script checks
`/v1/sys/health` first and exits 0 on standby nodes. Taking a snapshot from a
follower fails with `incomplete snapshot, unable to read SHA256SUMS.sealed file`,
so a fixed node would break whenever leadership moves.

This role is standalone: it does not depend on, or re-run, the `vault` role.

## What it does

- Uses the existing autofs mount (`/mnt/nfs/nld/backup`, from the `nfs` role); mounts nothing itself
- Installs `/usr/local/sbin/vault-backup`, `/etc/vault-backup.env` (0600),
  `vault-backup.service` and `vault-backup.timer`
- Writes `vault-<UTC timestamp>.snap` to `/mnt/nfs/nld/backup/nld/vault/`,
  verified complete before it is renamed into place
- Deletes snapshots older than `retention_days` (30) after a successful run
- Renews the backup token on each run
- Optionally pings a Healthchecks URL (`<url>/fail` on failure)

`/etc/vault.d` is deliberately **not** copied: it holds the unseal shares and
the TLS private key, which should not land on the NAS. The `vault.hcl` is
reproducible from the `vault` role.

## Token (one time, needs an admin token)

```bash
vault policy write vault-backup - <<'POLICY'
path "sys/storage/raft/snapshot" {
  capabilities = ["read"]
}
POLICY

vault token create -policy=vault-backup -orphan -period=768h \
  -display-name=vault-backup
```

Store the resulting token with ansible-vault as `vault_backup_token` in
`~/.tpi/group_vars/vault.yml` (the `vault` inventory group; `group_vars` is a
symlink to that directory in the dev container):

```bash
printf %s '<token>' | ansible-vault encrypt_string \
  --vault-password-file ~/.ansible_vault_pass --stdin-name vault_backup_token
```

The token is periodic (32 days) and is renewed
by every successful run; if backups stop for longer than that it expires and
must be recreated.

## Run

```bash
ansible-playbook playbooks/vault-backup.yml --check --diff   # dry run
ansible-playbook playbooks/vault-backup.yml
```

## Verify

```bash
systemctl list-timers vault-backup.timer      # on every node
sudo systemctl start vault-backup.service     # on any node: standby skips, active snapshots
journalctl -u vault-backup.service -n 20
ls -lat /mnt/nfs/nld/backup/nld/vault | head
```

## Restore

`vault operator raft snapshot restore <file>` on the active node. The unseal
keys of the cluster that took the snapshot are required.
