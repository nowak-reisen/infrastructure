# Caterbill Prod Migration Runbook

## Purpose

Move `caterbill-prod` on `neon` from the retired per-user systemd service to a `uhlig-it.simple_systemd_service` system unit, so that `ansible-playbook playbooks/services/caterbill.yml -e stage=prod` runs unattended. The deployed application version must not change: prod keeps the binary it is running today.

This document covers what must be true, decided and recorded **before** the first mutating command. Execution phases, rollback and open decisions follow the pre-flight checklist.

## Hard Constraints

**The `user` task cannot pass while the account is in use.** `Linger=yes` for `caterbill` keeps a `systemd --user` manager alive no matter which units are stopped, and `usermod` rejects the update with `user caterbill is currently used by process <pid>`. Stopping or deleting the old unit does not help; linger must be off and the user manager must have exited.

**The deployed prod artifact cannot be rebuilt from source.** `/home/caterbill/bin/caterbill-prod` carries no `vcs.revision` build stamp and its startup log has aged out of the journal, so the commit behind it is unknown. Only the file itself identifies the version, so it must be carried over byte for byte.

**Demo shares the runtime account.** `caterbill-demo` is already a system unit on `:8080` and runs as the same `caterbill` user. Terminating the user manager does not affect it, because it is supervised by pid 1, but the account's shell and home are shared with prod.

## State At Time Of Writing

Rows come from the 2026-11-16 deploy, a read-only re-check on 2026-12-04, and the vault. Treat it as orientation only and re-run the pre-flight checks rather than trusting the table.

| Item | Value |
| --- | --- |
| Host | `neon`, reached as root via the `servers` group |
| Prod unit (old) | `/home/caterbill/.config/systemd/user/caterbill-prod.service`, `WantedBy=network-online.target` |
| Prod binary (old) | `/home/caterbill/bin/caterbill-prod`, 22,749,346 bytes, sha256 `5a04ac3f…bb2d01`, mtime 2026-08-18 21:43 |
| Prod environment (old) | `/home/caterbill/.config/systemd/user/caterbill-prod.conf` |
| Prod state (old) | `/home/caterbill/.local/state/caterbill-prod`, DB 99,655,680 bytes plus WAL, `spool/`, one dated subdirectory, one 149 MB `.broken-20` file |
| Prod listen address | `127.0.0.1:8081`, domain `rechnungen.speisehof.de` |
| Prod uptime before migration | active since 2026-08-19 08:26 CEST |
| Demo unit (new) | `/etc/systemd/system/caterbill-demo.service`, active, `:8080`, version `edc55db` |
| Runtime account | `caterbill`, UID 14502, `Linger=yes`, shell `/bin/zsh`, home `/home/caterbill` |
| Blocking process | `systemd --user`, appears as `<pid> caterbill /lib/systemd/systemd --user` |
| Relevant fix | `db55289` — `DB_URL` must use a `file:` DSN, not `sqlite:` |
| Playbook | `playbooks/services/caterbill.yml`, role `uhlig-it.simple_systemd_service` |
| Role migration guide | `~/.ansible/roles/uhlig-it.simple_systemd_service/MIGRATION.markdown` |
| Backup verifier | `sqlite-vault-verify` nightly per-user timers under `caterbill` on `opus`, feeding two Kuma push monitors; not yet migrated (#2) |

## Pre-Flight Checklist

Every box is a gate. Do not start the migration window until all of them are closed.

### 1. Code Readiness

- [ ] The `file:` DSN fix is committed and pushed, and CI's syntax-check job is green on `main`.
- [ ] The infrastructure checkout is otherwise clean: `git --no-optional-locks status --short --branch`.
- [ ] The app checkout is clean and its `HEAD` is recorded, because `make release` will later be re-run from it to restore the demo artifact: `git -C ~/git/github.com/speisehof/caterbill rev-parse HEAD` (expected `edc55db`).
- [ ] The playbook parses with the current roles and collections: `ansible-playbook playbooks/services/caterbill.yml --syntax-check`.

### 2. Access And Secrets Readiness

- [ ] `ANSIBLE_VAULT_PASSWORD_FILE` points at a readable file, and the vault decrypts with both stages present:

  ```sh
  ansible-vault view inventory/group_vars/all/secrets.yml | grep -E '^caterbill:|^  (demo|prod):|^    hostname:'
  ```

  Expected: one `caterbill:` block carrying `demo:` → `demo.speisehof.de` and `prod:` → `rechnungen.speisehof.de`. This prints no secrets.

- [ ] Ansible itself renders the prod map, not just the vault CLI:

  ```sh
  ansible neon -m ansible.builtin.debug -a "var=caterbill.prod.hostname" -o
  ```

  Use `var=`, not `msg={{ … }}`. This Ansible (ansible 15, ansible-core 2.19) rejects Jinja inside free-form `-a` arguments with `Task args must resolve to a 'dict' not 'str'`.

- [ ] The build source resolves to the intended checkout:

  ```sh
  ansible neon -m ansible.builtin.debug -a "var=caterbill_source" -o
  ```

  The rendered string keeps `..` segments (`…/infrastructure/inventory/../../../speisehof/caterbill`) and must still resolve to the `speisehof/caterbill` checkout.

- [ ] `ansible neon -m ansible.builtin.ping` succeeds.
- [ ] Collections and roles from `requirements.yml` are installed in `~/.ansible/collections` and `~/.ansible/roles`.

### 3. Backup Readiness

- [ ] The backup monitors are green and have verified recently. They are Uptime Kuma push monitors (`demo` and `prod Speisehof Backup Monitor`, 25h interval) fed by `sqlite-vault-verify`, which runs nightly at 05:00 UTC as a per-user timer under `caterbill` on `opus`.

  Read the same data Kuma stores rather than eyeballing the status page:

  ```sh
  sudo sqlite3 -readonly /var/lib/docker/volumes/uptime-kuma/_data/kuma.db \
    "SELECT m.name, datetime(h.time), h.status, h.msg
       FROM heartbeat h JOIN monitor m ON m.id = h.monitor_id
      WHERE m.name LIKE '%Speisehof Backup Monitor%' AND m.active = 1
      ORDER BY h.time DESC LIMIT 4;"
  ```

  Expect two fresh rows per monitor with `status = 1` and `msg = verify-ok`, stamped around 05:00 UTC (06:00 CET). The interval is 25h against a `max_age` of 26h, so one missed night turns a monitor red; a stale or failed row here is a stop condition.

  `sqlite-vault-verify` still runs the retired way on `opus`: a per-user service under `caterbill`, with linger enabled. `playbooks/services/sqlite-vault-verify.yml` therefore cannot be applied there as-is, because the role's `user` task fails for exactly the reason it failed on demo. Migrating it is tracked in #2.

- [ ] The app's own backups agree with the monitors. Read its log rather than trusting a claim:

  ```sh
  sudo journalctl _SYSTEMD_USER_UNIT=caterbill-prod.service --since "25 hours ago" --no-pager -o cat | grep 'Backup succeeded' | tail -3
  ```

  Expect entries carrying an `objectName` and a `digest`. On 2026-12-04 this returned 25 entries for the preceding 25 hours. None means prod has not backed up for a day, which is a stop condition. The `_SYSTEMD_USER_UNIT` selector is for the pre-migration user unit; once prod runs as a system unit the same check is `journalctl -u caterbill-prod`.


- [ ] Somebody in the window knows where the backup passphrase lives, so an S3 restore is actually possible and not just theoretically possible.
- [ ] The deployed artifact is preserved on the host, outside every path the migration moves:

  ```sh
  sudo cp /home/caterbill/bin/caterbill-prod /root/caterbill-prod-5a04ac3f
  sudo sha256sum /root/caterbill-prod-5a04ac3f   # must equal 5a04ac3f…bb2d01
  ```

- [ ] A coarse snapshot of the account exists (not a transactional DB copy; the S3 backup above is the real safety net):

  ```sh
  sudo tar -C /home -czf /root/backup-caterbill-<timestamp>.tgz caterbill
  ```

### 4. Host Inventory And Drift Check

- [ ] The paths the playbook keys on are still in the expected state. The migration block is stat-guarded and silently skips if these disagree, so a mismatch must be resolved before the run rather than during it:

  ```sh
  sudo stat -c '%n exists=%F' \
    /home/caterbill/.local/state/caterbill-prod \
    /home/caterbill/.local/share/caterbill-prod \
    /home/caterbill/.config/systemd/user/caterbill-prod.service \
    /etc/systemd/system/caterbill-prod.service \
    /var/lib/caterbill-prod
  ```

  Expected: the old state directory and the old unit exist; the old share directory, `/var/lib/caterbill-prod` and the system unit do not. A present share directory is fine but changes what the migration moves — it becomes `{{ data_dir }}/fixtures` — so note it in the window log.

- [ ] Every process running as the account is accounted for. `loginctl terminate-user` kills **all** of them, not just the service, so anything unexplained must be moved or stopped first:

  ```sh
  sudo ps -u caterbill -o pid,ppid,etimes,args
  ```

  Besides the `systemd --user` manager with its `sd-pam` helper, the prod user-service process and the demo system-service process, this account as observed on 2026-12-04 also carries interactive leftovers: four `-zsh` sessions, two `journalctl --user … --follow` watchers, and a detached `tmux` session named `gotosocial` holding a single idle zsh pane. None of those is a service; `gotosocial` itself runs as the separate `gotosocial` user from `/opt/gotosocial`, so terminating this account does not touch it. Confirm that rather than assume it, and expect the stray sessions to disappear with the user manager.

- [ ] Nothing else on the host depends on `/home/caterbill`:

  ```sh
  sudo grep -rl '/home/caterbill' /etc/systemd/system /etc/default /etc/cron.d /etc/crontab
  sudo crontab -u caterbill -l
  ```

  The old prod unit and its `.conf` are expected hits; they are retired by this migration. Any other hit is a blocker.

- [ ] `mv` will be a rename, not a copy across filesystems:

  ```sh
  sudo stat -c '%d %n' /home /var/lib
  sudo df -h /home /var/lib
  sudo du -sh /home/caterbill/.local/state/caterbill-prod
  ```

  Equal device numbers mean an instant rename. Different numbers mean copy-plus-delete of roughly 250 MB, which needs that much free space on `/var/lib` and lengthens the downtime window.

- [ ] Ports are owned as expected: `sudo ss -ltnp | grep -E ':808[01]'` shows `:8080` for `caterbill-demo` and `:8081` for `caterbill-prod`.
- [ ] Caddy's vhost for `rechnungen.speisehof.de` points at `127.0.0.1:8081`. The migration keeps the port, so no proxy change is expected: `sudo grep -rn 'rechnungen.speisehof.de' /etc/caddy/`.

### 5. Artifact Pinning Readiness

The playbook builds from `caterbill_source` unless the `build` tag is skipped. Skipping it makes the role copy whatever sits at the computed output path, which is how the current prod binary is carried over unchanged.

- [ ] The output path is known: `cd ~/git/github.com/speisehof/caterbill && make output-path GOOS=linux GOARCH=amd64` (expected `dist/caterbill_linux_amd64/caterbill`).
- [ ] The deployed binary is fetched to the controller and its hash verified:

  ```sh
  ansible neon -m ansible.builtin.fetch -a "src=/home/caterbill/bin/caterbill-prod dest=/tmp/caterbill-prod-5a04ac3f flat=yes"
  shasum -a 256 /tmp/caterbill-prod-5a04ac3f   # must equal 5a04ac3f…bb2d01
  ```

- [ ] The artifact is staged into the output path, and the staged copy re-verified:

  ```sh
  cp /tmp/caterbill-prod-5a04ac3f ~/git/github.com/speisehof/caterbill/dist/caterbill_linux_amd64/caterbill
  shasum -a 256 ~/git/github.com/speisehof/caterbill/dist/caterbill_linux_amd64/caterbill
  ```

- [ ] `dist/caterbill_linux_amd64/caterbill` is shared between both stages, so it now holds the old prod build rather than `edc55db`. Any demo deploy until the artifact is refreshed must therefore NOT skip `build`. Refresh it at the end of the window with `make release GOOS=linux GOARCH=amd64` from the app checkout.
- [ ] The temporary protection against an accidental version bump is decided (see Open Decisions): either everyone in the window remembers `--skip-tags build`, or a guard is added to the playbook first.

### 6. Baseline Capture

Record these before touching prod, so post-migration checks can prove equivalence rather than merely "it answers".

- [ ] Row counts:

  ```sh
  sudo -u caterbill sqlite3 -readonly /home/caterbill/.local/state/caterbill-prod/caterbill-prod.db \
    'SELECT (SELECT count(*) FROM accounts), (SELECT count(*) FROM guests), (SELECT count(*) FROM invoices);'
  ```

- [ ] Binary hash, size and mtime of the running artifact: `sudo sha256sum /home/caterbill/bin/caterbill-prod` plus `ls -l`.
- [ ] Service start time and listen state: `sudo -u caterbill env XDG_RUNTIME_DIR=/run/user/14502 systemctl --user show caterbill-prod.service -p ActiveEnterTimestamp`, and `curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8081/`.
- [ ] Public behaviour: `curl -s -o /dev/null -w '%{http_code}\n' https://rechnungen.speisehof.de/` returns `401` while Caddy basic auth is in place. That is expected and is not a health signal.
- [ ] Demo health, because it must be untouched by this work: `systemctl is-active caterbill-demo` and `curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/`.

### 7. Rollback Readiness

Rollback is only clean before the reboot test and before the old unit directory is deleted. It needs no preparation beyond the preserved artifact and the untouched old unit, but it must be written down and understood first:

```sh
sudo systemctl disable --now caterbill-prod
sudo mv /var/lib/caterbill-prod /home/caterbill/.local/state/caterbill-prod
sudo chown -R caterbill:caterbill /home/caterbill/.local/state/caterbill-prod
sudo usermod -s /bin/zsh -d /home/caterbill caterbill      # only if Phase 2 already ran
sudo loginctl enable-linger caterbill
sudo systemctl start user@14502.service                    # bring the user manager back
sudo -u caterbill env XDG_RUNTIME_DIR=/run/user/14502 systemctl --user start caterbill-prod
```

The data move is a rename, so the database is not modified by a rollback. Caddy keeps pointing at `:8081` throughout, so no proxy change is needed in either direction.

- [ ] The rollback above has been dry-read by someone who did not write it.

### 8. Scheduling

- [ ] One contiguous window covers Phase 1 and Phase 2, with no reboot in between. Between the phases the old unit is stopped but still enabled, and linger is still on, so a reboot would start the legacy user unit and race the new system unit for `:8081` exactly as happened with demo.
- [ ] The window includes the 250 MB snapshot in step 3 and a verification pass, roughly 15–20 minutes, plus the reboot test in a later window.
- [ ] Nobody else is deploying `caterbill` or `sqlite-vault-verify` during the window. CI only syntax-checks this repo, so nothing schedules itself.
- [ ] Whoever is on call knows prod is intentionally down for the seconds between the old unit stopping and the new one starting, and knows the rollback path.

## Go / No-Go Gate

Proceed only if all of the following hold:

| Gate | Condition |
| --- | --- |
| Version safety | The deployed artifact is preserved on the host and staged locally, both hashing to `5a04ac3f…` |
| Recovery | Prod backup verified fresh, and the backup passphrase is reachable |
| Drift | The stat preconditions in section 4 match the playbook's assumptions |
| Account | Every `caterbill` process is explained, and nothing outside this migration needs `/home/caterbill` |
| Rollback | The rollback commands are agreed and someone else has read them |
| Window | Phase 1 and Phase 2 fit in one window with no reboot between them |

Any unmet gate means rescheduling, not improvising.

## Pre-Flight Result (2026-12-04)

The read-only checks were run on 2026-12-04 while writing this: the vault decrypts and both stages are present; the old state directory and old user unit exist while the share directory, the system unit and `/var/lib/caterbill-prod` do not, which matches the playbook's assumptions; `/home` and `/var/lib` report the same device number, so the data move is a rename; and the account carries the stray sessions listed in section 4.

Demo has run as a system unit since 2026-11-16 with hourly S3 backups succeeding throughout, which is direct evidence that the target mode works for this app, including the backup path that prod will inherit.

The backup monitors were green as of 2026-12-05, with `verify-ok` pushes at 05:00 UTC for both stages. Still outstanding before a window: preserve the artifact on the host and capture the baseline.

## After The Gate

The execution itself is a two-pass run, because the account cannot be reshaped in the same pass that retires the user manager:

1. **Pass 1** migrates the unit and keeps the binary: `ansible-playbook playbooks/services/caterbill.yml -e stage=prod --skip-tags "build,user"`. It stops the old user unit, moves the state directory to `/var/lib/caterbill-prod`, writes `/etc/caterbill-prod.conf`, installs and starts the system unit, and registers Caddy.
2. **Retire the per-user path**: stop and disable the old prod user unit, `loginctl disable-linger caterbill`, `loginctl terminate-user caterbill`, and confirm the `systemd --user` process is gone.
3. **Pass 2** reshapes the account, now unattended: `ansible-playbook playbooks/services/caterbill.yml -e stage=prod --skip-tags "build"`. The `user` task finally succeeds and the account becomes `nologin` with home `/var/lib/caterbill-prod`.
4. **Restore the demo artifact**: `make release GOOS=linux GOARCH=amd64` in the app checkout.
5. **Reboot test**, then decommission the old files in `/home/caterbill`. Keep the account itself: demo shares it.

Each pass ends with the same verification: service active, `/usr/local/bin/caterbill-prod` hashing to `5a04ac3f…`, row counts equal to the baseline, `curl localhost:8081` returning `200`, and `caterbill-demo` still active on `:8080`.

## Simplified Path: Version Bump With A Window

Applies when the goal changes to deploying the latest code to demo and then prod, with planned downtime. It supersedes section 5 and the two-pass order above.

- Nothing needs pinning. Drop section 5 entirely: no artifact fetch, no staging, no `--skip-tags build`, no restoring the demo artifact afterwards. Build once and ship the same binary to both stages.
- One pass per stage. On the host, stop and disable the old prod user unit, `loginctl disable-linger caterbill`, `loginctl terminate-user caterbill`, and remove the retired unit plus its `.conf` from `/home/caterbill/.config/systemd/user/`. Removing the unit matters: leaving it in place makes the playbook's migration block try to stop it through a user manager that no longer exists, and abort before moving the data.
- Then run `ansible-playbook playbooks/services/caterbill.yml -e stage=prod` with no tag skips. The state directory moves as before and the `user` task succeeds because nothing is running as the account anymore.
- Demo first, as a rehearsal. It is already a system unit, so it needs no migration at all: `-e stage=demo` and a restart.
- `usermod` is blocked only by the lingering user manager and interactive sessions, not by a service running as the account. Verified on 2026-12-05 with a scratch user plus a `systemd-run` process, where the update succeeded. Demo therefore does not have to stop for prod's account reshape, and the stray `caterbill` shells die with `terminate-user`.
- Keep `/root/caterbill-prod-5a04ac3f` as the rollback artifact before starting, since the running version's commit is still unknown.
- Downtime is seconds per stage: the state move is a rename and the switch is a restart.

## Open Decisions

- **Version-bump guard.** Until prod gets a deliberate version bump, every prod run must pass `--skip-tags build` with the staged artifact in place. A forgotten flag silently deploys `edc55db` to prod. The alternative is a small playbook change that asserts a declared sha256 for `stage=prod` before copying; that turns the flag into a structural guarantee.
- **When prod gets a new version.** Explicitly out of scope for this migration. Once the account is reshaped and unattended runs work, dropping `--skip-tags build` is the entire version bump.
- **Account home churn.** Prod sets the account home to `/var/lib/caterbill-prod`, and a later demo run would set it to `/var/lib/caterbill-demo`. Both units set `WorkingDirectory` explicitly and never use `%h`, so this is cosmetic, but it is worth knowing before someone reads a `getent passwd` and panics.
- **Whether to persist this runbook.** It currently lives beside the other runbooks; folding the durable parts into the role's `MIGRATION.markdown` or the repo `README.md` would be the alternative.
