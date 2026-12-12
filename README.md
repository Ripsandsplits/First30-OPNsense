# First30 for OPNsense 1.1.0

Use **30** to disable or re-enable local accounts and **31** to manage individual SSH keys. Both menus show numbered rows, preview the whole selection and wait for confirmation. All 29 earlier menu choices keep their original numbers.

## Start on a practice VM

Keep the recovery console open. Take a VM snapshot, export the current configuration and check a second administrator login. Copy only `first30-opnsense.sh` to `/root` on the VM. The shell script includes its PHP adapter and uses the PHP installation supplied with OPNsense.

```sh
cd /root
chmod 700 first30-opnsense.sh
sh -n first30-opnsense.sh
sh first30-opnsense.sh preflight
sh first30-opnsense.sh
```

If preflight reports an error, stop before making changes. For a read-only inventory of saved access settings, run `sh first30-opnsense.sh users` or `sh first30-opnsense.sh keys`. Operations require a root shell on OPNsense.

## Select entries

1. Open **30** for users or **31** for keys.
2. Choose **1** to disable, **2** to re-enable, **3** to list, or **0** to go back.
3. Enter row numbers such as `2,4`. Press Enter or type `0` to cancel.
4. Check the names and fingerprints in the preview. For disabling, confirm that your recovery console and alternate login work. Type the full word `yes` to apply.
5. Refresh the list and test a fresh login. Keep your existing recovery connection open.

**Option 29 has broader effects.** Its account actions can stop processes, remove all keys and cron jobs, or delete a user. Options 30 and 31 leave existing sessions and cron jobs alone. Root and current-login accounts are protected from disablement, but individual keys on them can be selected. Check for duplicate entries and another way back in before disabling a key.

The default backup and evidence directory is `/root/bk-opnsense`. Access changes create a private configuration backup and a matching JSONL log. A failure after the save may require manual recovery. See [the access guide](first30-opnsense-usage.md#select-local-users-and-ssh-keys) for scope, safeguards and recovery.

Only the four new access-change commands preview by default. Other commands retain their original behavior. In particular, `block` and `unblock` change policy immediately. The `all` command inventories the firewall and makes a backup.

## Package contents

| File | Purpose |
| --- | --- |
| `first30-opnsense.sh` | Self-contained script for the firewall |
| [Usage guide](first30-opnsense-usage.md) | Setup, menu reference, access controls and recovery |
| [Validation guide](VALIDATION.md) | Test boundaries and a practice VM checklist |
| [Test results](TEST-RESULTS.txt) | Output from 322 workstation checks |
| [Sources and notices](UPSTREAM-NOTICES.md) | OPNsense references and fixture provenance |
| `manifest.json` and `SHA256SUMS` | Release information and file checksums |
| `tests/` | Workstation-only tests and upstream fixtures |

The checks exercised PHP and OPNsense XML and account routines in an isolated environment. Live FreeBSD operations and sign-ins still need testing on your installed OPNsense release.
