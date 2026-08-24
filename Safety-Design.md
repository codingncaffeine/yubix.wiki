# Safety Design

Locking yourself out is the one failure Yubix is designed around. This page describes the pipeline that makes it — as far as the design can guarantee — not possible, and how to recover by hand if you ever need to.

> Yubix is early-development software, and the real-mode apply path is the newest, least field-tested part of it. The pipeline below is implemented and unit-tested, but treat "lockout-proof" as the goal the architecture is built for, not a guarantee backed by wide real-world mileage yet.

## The pipeline, in order

**1. Staged enrollment.**
Enrolling a key never writes to the real mapping file directly. The new credential is staged to a `.staged` copy and format-validated first; the live mapping is untouched until step 2 passes. See [Using Yubix](Using-Yubix).

**2. Live self-test on a throwaway PAM service.**
Before a staged credential can be used anywhere, Yubix writes a scratch PAM service that exists only for this one test and runs a real `pam_authenticate()` against it — as a killable child process, with a real touch required. Only on success is the staged mapping promoted to the real, root-owned mapping file.

**3. Transactional apply.**
Turning on a surface changes real PAM files, and it does so in a strict order so that a crash at *any* point during it leaves the system in one of exactly two safe states:

1. Every original file about to be touched is backed up to a timestamped directory, and a plain-text manifest describing how to restore them is written and `fsync`ed to disk. **Nothing real has changed yet.**
2. The boot-failsafe flag (`pending-apply`, recording which manifest to replay) is armed.
3. Only now are the new PAM files actually written — atomically, via temp file + rename, and `fsync`ed.

A crash before step 2 leaves the real files completely untouched. A crash after step 2 leaves an armed failsafe that step 6 below will find and replay. There's no window where a half-written change can go unaccounted for.

(For exactly which files this means, per surface, see [What Yubix Changes](What-Yubix-Changes).)

**4. Countdown auto-revert.**
The instant an apply completes, the app shows a "Keep these settings?" dialog with a **90-second countdown** and no default confirmation — you have to actively click Keep. This is your chance to test the change for real before committing to it. If the countdown reaches zero with nothing confirmed, the helper reverts everything on its own.

**5. A helper restart reverts unconfirmed changes immediately — it doesn't wait for a reboot.**
The countdown timer only ever lives in the running helper process's memory. If the helper itself restarts while a change is still unconfirmed — a crash, a manual restart, or D-Bus idle-activation cycling it — it does not try to resume the countdown where it left off. On startup, it checks for the on-disk pending-apply flag, and if one is found, it immediately replays the backup manifest before doing anything else. You don't need the whole machine to reboot for an abandoned change to get undone; just the helper coming back up is enough.

**6. Boot failsafe.**
If the *machine* reboots or crashes mid-change before you confirmed, `yubix-failsafe.service` — a systemd unit enabled from the moment the package is installed, conditioned on the `pending-apply` flag existing — runs `yubix-restore --failsafe` before `display-manager.service` starts. You get back to a working password login screen without lifting a finger, even if the crash happened between steps 2 and 3 above.

**7. TTY is never touched.**
Ctrl+Alt+F3 (or any virtual console) authenticates through `/etc/pam.d/login`, which Yubix never edits, under any surface or mode. Your password works there regardless of anything else Yubix has done.

## What "Touch instead of password" vs "2FA" changes about this

*Touch instead of password* mode is lockout-proof beyond the pipeline above, structurally: the password path stays valid on that surface, so even a fully-applied, confirmed change leaves a fallback. *Password + touch (2FA)* mode removes that fallback on purpose — that's what makes it 2FA — which is why the app requires an explicit acknowledgment (and strongly recommends a second enrolled key) before applying it with only one key enrolled. See [Using Yubix](Using-Yubix) for that flow.

## Emergency recovery

`yubix-restore` is a dependency-free POSIX `sh` script (coreutils only) that can undo Yubix's changes from a TTY or an emergency shell, even if the desktop, D-Bus, or the .NET runtime itself is broken:

```sh
yubix-restore --failsafe        # replay whatever the boot failsafe would have replayed
yubix-restore --last            # revert the most recently applied change
yubix-restore --strip           # remove every Yubix PAM line/override entirely (what uninstall runs)
yubix-restore <manifest.txt>    # replay one specific backup manifest by path
```

`--last`, `--failsafe`, and a specific manifest path all replay a backup manifest exactly: restore or delete each file it lists. `--strip` is different — it deletes every override file Yubix created and removes just the marker-tagged line from files it edited in place, using a recorded snapshot when one exists or scanning `/etc/pam.d` for the marker when it doesn't. Backup manifests live under `/var/lib/yubix/backups/<timestamp>/`, so they're also there to inspect by hand if you ever want to.

`--failsafe` is safe to run even when nothing is pending — it's a no-op if there's no armed flag, so if you're ever unsure what state you're in, it's a reasonable first thing to try.

## See also

- [What Yubix Changes](What-Yubix-Changes) — the exact files backed up, created, edited, and left alone
- [Surviving OS Updates](Surviving-OS-Updates) — the same philosophy applied to pacman/Plasma updates, a different kind of hazard than an apply gone wrong
- [Architecture](Architecture) — the PAM strategy and components these steps run inside of
