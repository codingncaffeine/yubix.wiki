# Surviving OS Updates

Yubix's PAM configuration lives alongside files that packages also own — `pambase`, `plasma-login-manager`, `kscreenlocker`, `polkit`, and `pam-u2f` all update independently of Yubix. This page explains how an update could quietly break your key setup, and what Yubix does about each case.

## The threats, and what Yubix does about them

**Vendor drift.** The override files Yubix creates for the lock screen, login screen, and polkit prompts start as copies of the vendor's own PAM file plus one line. If a later package update changes the vendor file — Plasma's login manager was updated twice in one month during 2026 — your override quietly falls behind and stops reflecting what the vendor intends.
*What Yubix does:* at apply time, it records a hash of the vendor file each override was derived from, and compares the current vendor file's hash against that baseline every time it checks status.
*What a warning means:* "vendor file changed in an update — the Yubix copy is stale" means the surface still works, but on an outdated copy of the vendor's stack. Re-apply that surface in Yubix to regenerate the override from the current vendor file.

**A `.pacnew` on `/etc/pam.d/sudo`.** Unlike the override files, `/etc/pam.d/sudo` is a file Yubix edits in place with a single marked line, and it's in `sudo`'s own pacman backup array — so pacman never silently overwrites it; it writes `sudo.pacnew` alongside it instead. The real danger isn't pacman, it's `pacdiff`: choosing "overwrite" there replaces `sudo` outright and silently drops the Yubix line, entirely outside any transaction a hook could observe.
*What Yubix does:* flags a present `.pacnew` file so you see it before you (or a script) run `pacdiff`.
*What a warning means:* "a `.pacnew` file is waiting — merge it, do NOT overwrite" is exactly that — use `pacdiff`'s merge option (or diff it by hand) to keep the Yubix line, never the blind overwrite. In 2FA mode, an accidental overwrite is a silent security downgrade back to password-only: you won't be locked out, but the second factor you turned on stops being enforced without telling you, until Yubix's next check catches it.

**The polkit sandbox detaching pam_u2f.** Modern polkit hard-sandboxes its authentication helper (`PrivateDevices=yes` by default), which blocks the `/dev/hidraw` access pam_u2f needs — pam-u2f ships a systemd drop-in on `polkit-agent-helper@.service` specifically to punch that hole back open. An update that detaches or replaces that drop-in breaks key auth on admin prompts with zero PAM file changes involved, which is exactly what happened upstream once already.
*What Yubix does:* checks that the drop-in is still in effect (`systemctl cat polkit-agent-helper@.service` still shows `PrivateDevices=no`).
*What a warning means:* "polkit's auth helper sandbox lost the pam-u2f drop-in" means sudo, the lock screen, and login can still work, but pkexec/run0/System Settings prompts will silently fail key auth. Reinstalling `pam-u2f` restores the drop-in.

**pam_u2f being removed.** `pacman -Rs yubix` (or removing `pam-u2f` directly) can cascade the module away while marked PAM lines that reference `pam_u2f.so` are still in place. An unknown PAM module is a hard deny, so this would turn every protected surface into a lockout — TTY excepted.
*What Yubix does:* this is the one case Yubix self-heals automatically, without asking. If the pacman hook (below) finds Yubix-marked lines but no `pam_u2f.so` on disk, it runs `yubix-restore --strip` right there, so password login keeps working.
*What a warning means:* "pam_u2f was removed: Yubix stripped its PAM lines" is a completed action, not a request — key auth is off on every surface until you reinstall `pam-u2f` and re-apply in Yubix.

**Renames and migrations.** PAM files move: polkit relocated its own file from `/etc` to `/usr/lib` in 2024, and CachyOS itself renamed its login manager from `sddm` to `plasmalogin`. An override keyed to an old path becomes a silent no-op, or a fresh vendor file can reappear at the old path and get shadowed by an override that no longer matches it.
*What Yubix does:* live checks report both "vendor file disappeared" (the surface may have moved) and "a package now ships this file again" (your override may now be shadowing something new it shouldn't be). A migration usually leaves a `.pacsave` behind — pacman's way of saying it no longer owns that path — and both the app and the pacman hook read that as a move rather than a deletion, and tell you to re-apply so the surface is rebuilt from the new vendor base.
*What a warning means:* either way, go check that surface in Yubix — it may need to be re-applied against a new vendor path, which doesn't happen automatically.

**Plasma 6.8's native `kde-u2f`.** Plasma 6.8 adds a first-class multi-authenticator lock screen with its own `kde-u2f` PAM service slot and a `kscreenlockerrc` toggle — a real alternative to the `kde`-override approach Yubix uses today. The upstream change ships no PAM file of its own; that's left to distro packaging.
*What Yubix does:* detects when it's running on a Plasma with this native support and logs an informational note. It does not migrate you automatically.
*What a warning means:* this one isn't a problem — it's a heads-up that a future Yubix version will likely move the lock-screen surface onto the native mechanism once CachyOS's packaging of it settles.

## The pacman hook

Everything above about live checks only runs while Yubix's window is open. To catch updates that happen while it's closed, Yubix installs a libalpm hook that fires after any pacman transaction touching `/etc/pam.d/*`, `/usr/lib/pam.d/*`, the `pam_u2f.so` module, `pam_u2f.conf`, or the polkit agent-helper unit. It runs a small POSIX-sh script with no .NET dependency — so it keeps working even mid-upgrade of the .NET runtime itself — which performs the same checks described above against a snapshot recorded the last time you confirmed a change.

Findings are written to a file the GUI reads on next launch, logged to the system journal and to pacman's own output/log, and pushed as a desktop notification to every logged-in session — the same pattern CachyOS uses for its "reboot required" hook. The hook always exits successfully; a warning must never fail your pacman transaction, and it stays silent and fast when everything checks out clean.

## What Yubix deliberately doesn't do

Yubix doesn't run a pre-transaction guard that blocks removing `pam-u2f`. Pacman's own dependency resolution already stops a plain `pacman -R pam-u2f` while Yubix depends on it, and a hook can't reliably distinguish "someone is removing pam-u2f out from under Yubix" from "someone is uninstalling Yubix itself" — a hook that got that wrong would end up blocking Yubix's own uninstall.

Outside of the pam_u2f self-heal above, Yubix's checks are deliberately **warn-only**, not auto-repairing. Automatically rewriting your authentication configuration from a background pacman hook is exactly the kind of silent change Yubix exists to prevent — so drift gets surfaced to you, in the GUI and as a notification, and you decide what to do about it.

## Uninstalling

Removing the `yubix` package runs `yubix-restore --strip` before the boot-failsafe unit is disabled, so no Yubix PAM line is left behind — including on surfaces that would otherwise dangle if `pam-u2f` cascades away with it. Your enrolled key data is left in place in case you reinstall later.

## See also

- [Safety Design](Safety-Design) — the apply-time pipeline these checks build on top of
- [Using Yubix](Using-Yubix) — where these warnings show up in the Activity log
