# What Yubix Changes

A precise, source-verified list of every file on disk that Yubix reads, writes, or creates — for anyone who'd rather check for themselves than trust a GUI. See [Safety Design](Safety-Design) for *why* it's structured this way, and [Architecture](Architecture) for the components behind it.

## The four PAM files

| Path | Edited or created | Derived from | What it authenticates |
|---|---|---|---|
| `/etc/pam.d/sudo` | **Edited in place** — Yubix inserts or removes one line | ships with the `sudo` package | Terminal `sudo` |
| `/etc/pam.d/polkit-1` | **Created** by Yubix | copy of `/usr/lib/pam.d/polkit-1` + one line | `pkexec`, `run0`, and graphical admin-authentication dialogs |
| `/etc/pam.d/kde` | **Created** by Yubix | copy of `/usr/lib/pam.d/kde` + one line | The Plasma lock screen |
| `/etc/pam.d/plasmalogin`, `/etc/pam.d/sddm` **or** `/etc/pam.d/lightdm` | **Either** — see below | either a copy of the matching `/usr/lib/pam.d/…` vendor file + one line, or your existing file + one line | The login screen — whichever of Plasma Login Manager, SDDM or LightDM is your active display manager |

That last row isn't three files Yubix maintains side by side — it's one file, and both its name and how it's written depend on your system. The name comes from the `/etc/systemd/system/display-manager.service` symlink, which Yubix reads to find the PAM service your display manager actually authenticates through. How it's written depends on where your distro ships that file: if it exists only as a `/usr/lib/pam.d/` vendor file, Yubix **creates** an override; if the package already ships it in `/etc/pam.d/`, Yubix **edits it in place**, exactly like `sudo`. [Distro Support](Distro-Support) covers that resolution in full, including what happens on a display manager Yubix doesn't know.

If you ever switch display managers, Yubix detects that the previously-used login file still carries a Yubix line and flags it in the Activity log; Restore Defaults always cleans up every login service it knows — `plasmalogin`, `sddm` and `lightdm` — not just whichever is currently active, so a switch can't strand a line behind.

Why the split: Linux-PAM's own rule is that a file in `/etc/pam.d/` with the same name as one in `/usr/lib/pam.d/` **fully shadows** it — there's no merging. Where a service's real definition lives only in `/usr/lib/pam.d/` (`polkit-1` and `kde` always; the login service on some distros), Yubix never edits anything that exists; it creates a same-named override in `/etc/pam.d/` (the vendor file's content plus one line). Turning that surface **Off** deletes the created file outright, which un-shadows the vendor file underneath it — exactly as if Yubix had never been there.

Where the package ships the file in `/etc/pam.d/` itself (`sudo` always; the login service on distros that put it there), there's nothing to shadow — so Yubix edits it in place instead, and turning **Off** only strips the single marked line back out, leaving the rest of the file untouched.

## The exact line

Both PAM lines Yubix ever writes are identical except for one word. Touch instead of password:

```
auth sufficient pam_u2f.so authfile=/etc/u2f_mappings origin=pam://linux-login appid=pam://linux-login cue nouserok nodetect # yubix
```

Password + touch (2FA):

```
auth required pam_u2f.so authfile=/etc/u2f_mappings origin=pam://linux-login appid=pam://linux-login cue nouserok nodetect # yubix
```

Every option, explained:

| Option | What it does |
|---|---|
| `authfile=/etc/u2f_mappings` | Points at the one central, root-owned mapping file for every user on the system — not a per-user dotfile, which would be user-writable and self-bypassable |
| `origin=pam://linux-login`<br>`appid=pam://linux-login` | Pinned to a fixed literal, not pam_u2f's hostname-derived default. A hostname change (DHCP rename, reinstall) can never invalidate an already-enrolled credential |
| `cue` | Prints the "touch the key" prompt, which is what the sudo/lock/login UI shows while it waits for you |
| `nouserok` | A user with no enrolled credential in the mapping file makes pam_u2f return `PAM_IGNORE` and fall through to the password module, instead of denying them outright. This is what makes turning a surface on safe for users who haven't enrolled a key |
| `nodetect` | Skips pam_u2f's pre-flight credential probe. Many YubiKey firmwares can't answer that probe silently, so without this option the key sits dark waiting for an unprompted "wake-up" touch before the real, blinking one — the classic double-touch complaint |
| `# yubix` | The marker every managed line ends with. Only a line matching the line's *entire* shape (`auth` + `sufficient`/`required` + `pam_u2f.so` + … + this trailing marker) counts as Yubix's own — a plain comment elsewhere in a file that happens to mention "yubix" is never matched, replaced, or stripped |

**`nouserok` is only safe on pam-u2f ≥ 1.3.1** (the release that fixed CVE-2025-23013 — before it, `nouserok` combined with a missing or foreign mapping file could short-circuit authentication instead of safely falling through to a password). Yubix doesn't just assume this: every apply checks the installed `pam-u2f` version first (`pacman -Q pam-u2f`) and refuses outright — no files touched at all — if it's older than 1.3.1.

**Insertion position matters.** Both modes insert their line **before** the service's `auth include`/`auth substack` line, never after. If the line came after the include, a `sufficient` entry somewhere inside the included stack could succeed on a password alone and short-circuit authentication before Yubix's own `required` line for 2FA ever got a chance to run. Inserting first means nothing downstream of it can bypass what it does, in either mode.

## Supporting files

**`/etc/u2f_mappings`** — the live, central mapping of enrolled credentials: one line per user, `user:cred1:cred2:...`, where each credential is pam_u2f's own `keyhandle,pubkey,type,options` format. Root-owned, mode `0644` (world-readable, not `0600`) — the Plasma lock-screen greeter runs as the session user and has to be able to read it to offer the touch prompt.

**`/etc/u2f_mappings.staged`** — transient. Enrolling a key writes *here* first, never to the live file above. It exists only between the moment you enroll and the moment the live self-test passes (see [Using Yubix](Using-Yubix)): a passing test moves it onto `/etc/u2f_mappings` and sets its final permissions; a failing test, or Restore Defaults, simply deletes it. If you ever find this file lingering with nothing pending in the app, it means an enrollment got interrupted before its self-test finished.

**`/var/lib/yubix/`** — root-only, mode `0700` end to end; nothing in here is meant to be read by anything but the helper:

| File | Purpose |
|---|---|
| `state.json` | The helper's persisted state: pinned origin, enrolled key metadata, the applied mode per surface, and the apply-time hash baselines the drift checks compare against after updates — see [Surviving OS Updates](Surviving-OS-Updates) |
| `backups/<timestamp>-<label>/` | One directory per apply, holding a copy of every file that existed before that change, plus a `manifest.txt` describing how to restore each one. This is exactly what `yubix-restore` replays |
| `pending-apply` | Transient — exists only from the moment a change is written until it's confirmed or reverted. The flag the boot failsafe and the helper's own startup recovery look for; see [Safety Design](Safety-Design) |
| `pamcheck.snapshot` | A tab-separated, shell-parseable twin of the confirmed surface state, written whenever a change is confirmed. What the pacman hook checks the live files against after an update, with no .NET runtime involved |
| `attention` | Findings the pacman hook leaves behind for the GUI to show the next time it opens, if anything looked wrong after an update |

## Never touched

- `/etc/pam.d/system-auth`
- `/etc/pam.d/login`, `su`, `su-l` — the TTY family; Ctrl+Alt+F3 always authenticates with your password
- Every vendor file under `/usr/lib/pam.d/` itself

No surface, in either mode, ever writes to any of these. TTY password login is the one thing every mode of Yubix leaves alone, unconditionally.

Everything Yubix *does* change is reversible: the backups described above, plus `yubix-restore --last` (undo the most recent change) or `yubix-restore --strip` (remove every Yubix line and override entirely). Full recovery story in [Safety Design](Safety-Design).

## Check it yourself

See exactly which files currently carry a Yubix-managed line, and which mode each is in:

```sh
grep -r "# yubix" /etc/pam.d/
```

Ask the running helper directly for its full status — enrolled keys, per-surface mode, drift/health findings — as JSON. This is a read-only call and needs no authentication:

```sh
busctl call io.github.codingncaffeine.yubix /io/github/codingncaffeine/yubix io.github.codingncaffeine.yubix.Manager1 GetStatus
```

## See also

- [Safety Design](Safety-Design) — why changes happen in this order, and how to undo them
- [Surviving OS Updates](Surviving-OS-Updates) — how these same files are checked after a pacman update
- [Architecture](Architecture) — the components that read and write everything on this page
- [Using Yubix](Using-Yubix) — what triggers each of these writes from the GUI
