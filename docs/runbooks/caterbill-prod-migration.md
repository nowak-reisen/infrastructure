# Caterbill Prod Migration Runbook

## What This Does

Moves `caterbill-prod` on `neon` from the retired per-user systemd service to a hardened system unit, while deploying the current code to demo first and prod second. It is a single pass per stage with a short planned outage, and nothing is pinned to an older version.

Read it once before starting. Every command states where it runs: **controller** (your machine, in the `infrastructure` repo), **neon** (the server), or **opus** (the Uptime Kuma and backup-verification host).

## Target State

| Item | Value |
| --- | --- |
| Unit | `/etc/systemd/system/caterbill-prod.service`, `User=caterbill`, `WantedBy=multi-user.target` |
| Binary | `/usr/local/bin/caterbill-prod` |
| Environment | `/etc/caterbill-prod.conf`, mode `0640 root:caterbill` |
| Data | `/var/lib/caterbill-prod`, mode `0750 caterbill:caterbill` |
| Listen | `127.0.0.1:8081`, published as `rechnungen.speisehof.de` by Caddy |
| Account | `caterbill`, shared with `caterbill-demo` (`:8080`), `nologin`, home `/var/lib/caterbill-prod` |
| Boot | pid 1 starts it; no linger, no user manager |

> Current state before you start: the unit is `/home/caterbill/.config/systemd/user/caterbill-prod.service`, launched from `/home/caterbill/bin/caterbill-prod`, with state in `/home/caterbill/.local/state/caterbill-prod`. `caterbill` has `Linger=yes`, so a `systemd --user` manager runs for it.

## Before You Start

Run these first and stop if any fails.

- [ ] Approval for the window is in hand, and nobody else is deploying `caterbill` during it.
- [ ] The app checkout is clean and at the commit you intend to ship. Record it, because it is your version reference for the rest of the run:

  ```sh
  # controller
  git -C ~/git/github.com/speisehof/caterbill status --short --branch
  git -C ~/git/github.com/speisehof/caterbill rev-parse HEAD
  ```

- [ ] CI is green on that commit, and the playbook parses:

  ```sh
  # controller
  ansible-playbook playbooks/services/caterbill.yml --syntax-check
  ```

- [ ] Vault access works and both hosts answer:

  ```sh
  # controller
  ansible-vault view inventory/group_vars/all/secrets.yml | grep -E '^  (demo|prod):|^    hostname:'
  ansible neon -m ansible.builtin.ping
  ansible opus -m ansible.builtin.ping
  ```

  Expected hostnames: `demo.speisehof.de` and `rechnungen.speisehof.de`.

- [ ] The backup monitors are green. These are Uptime Kuma push monitors fed nightly by `sqlite-vault-verify`; read Kuma's own data rather than the web UI:

  ```sh
  # opus
  sudo sqlite3 -readonly /var/lib/docker/volumes/uptime-kuma/_data/kuma.db \
    "SELECT m.name, datetime(h.time), h.status, h.msg
       FROM heartbeat h JOIN monitor m ON m.id = h.monitor_id
      WHERE m.name LIKE '%Speisehof Backup Monitor%' AND m.active = 1
      ORDER BY h.time DESC LIMIT 4;"
  ```

  Expect two fresh rows per monitor with `status = 1` and `msg = verify-ok`, stamped 05:00 UTC. The monitor interval is 25h against a `max_age` of 26h, so one missed night turns it red. A stale or failed row means stop.

- [ ] The pre-migration prod database still opens and its counts are recorded. You will compare against these afterwards:

  ```sh
  # neon
  sudo -u caterbill sqlite3 -readonly /home/caterbill/.local/state/caterbill-prod/caterbill-prod.db \
    'SELECT (SELECT count(*) FROM accounts),
            (SELECT count(*) FROM guests),
            (SELECT count(*) FROM invoices);'
  ```

- [ ] The binary being replaced is preserved for rollback. Its source commit is unknown, so keep the file itself:

  ```sh
  # neon
  sudo sha256sum /home/caterbill/bin/caterbill-prod
  sudo cp /home/caterbill/bin/caterbill-prod /root/caterbill-prod.pre-migration
  sudo sha256sum /root/caterbill-prod.pre-migration
  ```

- [ ] The paths the playbook inspects match its assumptions. The migration block is stat-guarded and silently skips when they disagree:

  ```sh
  # neon
  sudo stat -c '%n %F' \
    /home/caterbill/.local/state/caterbill-prod \
    /home/caterbill/.local/share/caterbill-prod \
    /home/caterbill/.config/systemd/user/caterbill-prod.service \
    /etc/systemd/system/caterbill-prod.service \
    /var/lib/caterbill-prod
  ```

  Expected: the old state directory and the old unit exist; the share directory, the system unit and `/var/lib/caterbill-prod` do not.

- [ ] The state move will be a rename rather than a copy:

  ```sh
  # neon
  sudo stat -c '%d %n' /home /var/lib
  ```

  Equal device numbers mean the `mv` is instant.

- [ ] Every process running as `caterbill` is accounted for. `terminate-user` in step 2 kills all of them:

  ```sh
  # neon
  sudo ps -u caterbill -o pid,ppid,etimes,args
  ```

  Expect the user manager, the prod user service, and the demo system service. Older shells, `journalctl --follow` watchers and a `tmux` session named `gotosocial` may also appear; they are stray interactive sessions owned by the account, and the real `gotosocial` runs as its own user from `/opt/gotosocial`, so none of them matters. Anything else must be explained first.

## Step 1 — Deploy To Demo

Demo is already a system unit, so this is an ordinary deploy and doubles as the rehearsal.

```sh
# controller
ansible-playbook playbooks/services/caterbill.yml -e stage=demo --skip-tags fixtures
```

`fixtures` matters: without it the playbook wipes the demo database and reloads the fixtures. Add the flag to keep demo's current data.

Verify:

```sh
# neon
sudo systemctl is-active caterbill-demo
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/
sudo journalctl -u caterbill-demo -n 20 -o cat | grep caterbill.ready
```

Expected: `active`, `200`, and a `caterbill.ready` line carrying the commit you recorded above and `"stage":"demo"`.

## Step 2 — Retire The Prod Per-User Service

Prod is down from here until step 3's playbook starts the new unit, a matter of seconds.

```sh
# neon
sudo -u caterbill env XDG_RUNTIME_DIR=/run/user/14502 systemctl --user disable --now caterbill-prod.service
sudo loginctl disable-linger caterbill
sudo loginctl terminate-user caterbill
sudo mv /home/caterbill/.config/systemd/user/caterbill-prod.service /root/caterbill-prod.service.retired
sudo mv /home/caterbill/.config/systemd/user/caterbill-prod.conf /root/caterbill-prod.conf.retired
```

Moving the unit files rather than deleting them keeps rollback possible. It is also required: if `caterbill-prod.service` is still in place, the playbook's migration block tries to stop it through a user manager that `terminate-user` has just removed, and aborts before moving the data.

Confirm the account is idle and demo survived:

```sh
# neon
sudo pgrep -a -u caterbill systemd || echo 'no user manager'
sudo systemctl is-active caterbill-demo
```

## Step 3 — Deploy Prod As A System Unit

```sh
# controller
ansible-playbook playbooks/services/caterbill.yml -e stage=prod
```

One pass, no tag skips. The playbook moves `/home/caterbill/.local/state/caterbill-prod` to `/var/lib/caterbill-prod`, writes `/etc/caterbill-prod.conf`, installs and enables the system unit, starts it, reshapes the account to `nologin`, and registers the Caddy vhost. No tag skip on `user` is needed any more, because nothing is running as `caterbill`.

## Step 4 — Verify Prod

```sh
# neon
sudo systemctl is-active caterbill-prod
sudo systemctl is-enabled caterbill-prod
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8081/
sudo journalctl -u caterbill-prod -n 20 -o cat | grep caterbill.ready
sudo -u caterbill sqlite3 -readonly /var/lib/caterbill-prod/caterbill-prod.db \
  'SELECT (SELECT count(*) FROM accounts),
          (SELECT count(*) FROM guests),
          (SELECT count(*) FROM invoices);'
```

Expected: `active`, `enabled`, `200`, a `caterbill.ready` line with the recorded commit and `"stage":"prod"`, and row counts equal to the pre-flight baseline.

Also confirm the public path and that demo is untouched:

```sh
# controller
curl -s -o /dev/null -w '%{http_code}\n' https://rechnungen.speisehof.de/
```

`401` is correct: Caddy basic auth answers before the upstream. It proves TLS and the vhost, not the application, which is why the checks above go to `localhost`.

## Step 5 — Reboot Test

Mandatory: it proves the service comes up under pid 1 without linger.

```sh
# neon
sudo reboot
```

After it is back:

```sh
# neon
sudo systemctl is-active caterbill-prod caterbill-demo
sudo ss -ltnp | grep -E ':808[01]'
```

Both must be `active` and both ports must be owned by the expected binaries.

## Step 6 — Decommission

Only after the reboot test passes.

```sh
# neon
sudo rm -rf /home/caterbill/.config/systemd/user
sudo rm -f /home/caterbill/bin/caterbill-prod
```

This removes the retired prod unit, the long-disabled demo unit, a dead `caterbill.service` symlink, and the old binary. Keep `/home/caterbill` itself and keep the account: demo shares it. Keep `/root/caterbill-prod.pre-migration` until you no longer want a rollback.

## Rollback

Valid until the new version has migrated the database schema, and until step 6 removes the pieces. Restore the old shape:

```sh
# neon
sudo systemctl disable --now caterbill-prod
sudo mv /var/lib/caterbill-prod /home/caterbill/.local/state/caterbill-prod
sudo chown -R caterbill:caterbill /home/caterbill/.local/state/caterbill-prod
sudo cp /root/caterbill-prod.pre-migration /home/caterbill/bin/caterbill-prod
sudo mv /root/caterbill-prod.service.retired /home/caterbill/.config/systemd/user/caterbill-prod.service
sudo mv /root/caterbill-prod.conf.retired /home/caterbill/.config/systemd/user/caterbill-prod.conf
sudo usermod -s /bin/zsh -d /home/caterbill caterbill
sudo loginctl enable-linger caterbill
sudo systemctl start user@14502.service
sudo -u caterbill env XDG_RUNTIME_DIR=/run/user/14502 systemctl --user start caterbill-prod
```

The state move is a rename in both directions, so the database itself is never modified by this. Once the new binary has run, it has applied any new migrations, and an older binary may not understand the schema; if that has happened, restore the database from the backup bucket instead of rolling back the software.

## Notes

- **Version check.** Verify by the `caterbill.ready` log line, which carries `version` and `commit`, not by hashing the binary.
- **Database DSN.** The environment file must use `file:/var/lib/caterbill-prod/caterbill-prod.db?...`. The app passes it straight to `modernc.org/sqlite`, which rejects a `sqlite:` scheme with `unable to open database file (14)`. The playbook is correct; do not reintroduce the scheme.
- **`usermod` blocking.** It refuses while the account has a user manager or interactive sessions, but a service running as the account does not block it. Verified on 2026-12-05 with a scratch user and a `systemd-run` process. That is why demo does not have to stop for prod's account reshape.
- **Shared account.** Prod sets the home to `/var/lib/caterbill-prod`; a later demo run sets it to `/var/lib/caterbill-demo`. Both units set `WorkingDirectory` explicitly and never use `%h`, so this flip is cosmetic.
- **Backup verification.** `sqlite-vault-verify` runs on `opus` as hardened system timer units `sqlite-vault-verify-demo.service`/`.timer` and `sqlite-vault-verify-prod.service`/`.timer` under the `nologin` `caterbill` account, with environment in `/etc/sqlite-vault-verify-<stage>.conf` and no lingering per-user manager. It reads from the backup bucket and does not care where the app lives. The old per-user units and the stale `dev` timer were retired; the old `/home/caterbill` contents are archived at `/root/caterbill-home-2026-12-18.tar.gz` on `opus`.
- **Timing.** Expect roughly half an hour including the reboot test. Application downtime is seconds per stage: a rename plus a restart.
