# Architecture

## Components

| Component | What it is |
|---|---|
| `yubix` | The Avalonia UI (.NET) desktop app — dark graphite + teal. Runs unprivileged as your user; the only file it ever writes directly is your own `kscreenlockerrc`. Talks to the helper over D-Bus. |
| `yubix-helper` | A root D-Bus service, `io.github.codingncaffeine.yubix`, D-Bus-activated on demand (`yubix-helper.service`). Owns every `/etc` write, key enrollment, PAM self-tests, backups, and the countdown/revert deadline. Every state-changing method is gated by a single polkit action, `io.github.codingncaffeine.yubix.manage` (`auth_admin`, cached while the session stays active). |
| `Yubix.Core` | The shared library behind the helper: the PAM line generator/parser, the transaction/backup engine, mapping-file handling, and drift detection. Fully unit-tested independent of root or a real system. |
| `yubix-restore` | A dependency-free POSIX `sh` script that replays backup manifests or strips Yubix's PAM lines — usable from a TTY or emergency shell. See [Safety Design](Safety-Design). |
| pacman hook (`yubix-pamcheck`) | Runs after any transaction touching PAM, `pam_u2f`, or the polkit agent-helper unit and checks the applied setup survived. See [Surviving OS Updates](Surviving-OS-Updates). |

## PAM strategy

Yubix uses two different techniques, chosen per service by where that service's PAM file actually lives on your machine — never by which distro it is. Neither one touches `system-auth`. See [Distro Support](Distro-Support) for how that resolution works.

**Override files** — when the service is defined only in `/usr/lib/pam.d/`. `polkit-1`, `kde` (or `kde-u2f` on Plasma ≥6.8), and on some distros the login service ship their real definitions there. Linux-PAM's own rule is that a file of the same name in `/etc/pam.d/` fully shadows the vendor file — no merging. So Yubix never edits anything that exists; it *creates* an override file in `/etc/pam.d/` (a copy of the vendor file plus one line), and reverting is just deleting it. `systemd-run0` and `pkexec` both authenticate through `polkit-1`, so covering polkit covers them for free.

**An in-place marked line** — when the package ships the file in `/etc/pam.d/` itself, so there is nothing to shadow. `sudo` is always in this category; the login service is too on distros that ship it there (`sddm` and `lightdm` typically are, `plasmalogin` typically isn't). Yubix inserts a single tagged line rather than replacing the file — the same idiom CachyOS's own `chwd` uses for its fingerprint-sudo feature — and reverting strips just that line, leaving the rest byte-identical. `su` and `login` (TTY) ship this way too and are deliberately never touched by any surface or mode, which is what keeps Ctrl+Alt+F3 a guaranteed way back in.

**The line itself.** Every line Yubix writes ends in the literal marker `# yubix`, which is how it finds, replaces, and cleanly strips its own lines idempotently — without ever matching a user's own comment that happens to mention the same words:

```
auth sufficient pam_u2f.so authfile=/etc/u2f_mappings origin=pam://linux-login appid=pam://linux-login cue nouserok nodetect # yubix
```

`sufficient` for *touch instead of password*, `required` for *password + touch (2FA)*. Both modes insert the line **before** the service's `auth include`/`auth substack` line, not after — a `sufficient` entry inside the included stack could otherwise let a plain password short-circuit past a `required` second factor if the Yubix line came after the include. Inserting first means nothing downstream of it can bypass what Yubix just added, in either mode.

For the full file-by-file inventory — every path Yubix reads or writes, and an explanation of every option on this line — see [What Yubix Changes](What-Yubix-Changes).

Two options are always set regardless of mode: `nouserok` (a user with no enrolled key falls through to password-only rather than being denied outright, which is what makes per-user rollout safe) and `nodetect` (skips pam_u2f's pre-flight credential probe, which many YubiKey firmwares can't answer silently — without it, the key sits dark waiting for an unprompted "wake-up" touch before the real, blinking one).

The origin/appid is pinned to a fixed literal (`pam://linux-login`) rather than left at pam_u2f's hostname-derived default, because that default is recomputed at every authentication — a hostname change would otherwise silently break every enrolled credential.

## Enrollment and self-test

Enrollment stages its result rather than writing the live mapping file directly. Verifying it runs a real `pam_authenticate()` — via a killable child process that talks to libpam directly — against a throwaway PAM service that exists only for the duration of the test and can't affect anything else (it doesn't touch `faillock`, and no real service points at it). Only a passing self-test promotes the staged credential into `/etc/u2f_mappings`, which is kept root-owned and world-readable (`0644`, not `0600`) because the KDE lock-screen greeter runs as the session user and has to be able to read it.

## Fake-root dev mode

Setting `YUBIX_ROOT=<dir>` re-roots every path the app and helper touch into that directory, moves the helper onto the session D-Bus bus instead of the system one, and skips polkit — the entire pipeline becomes runnable end to end without root. This is what `scripts/yubix-demo` uses (see [Getting Started](Getting-Started)), and it's also the project's test/CI story: if a real security key is present, `pam_wrapper` lets the self-test authenticate against it for real, with only the resulting file writes redirected into the sandbox.

## License

[GPL-3.0-or-later](https://github.com/codingncaffeine/yubix/blob/main/LICENSE).

## See also

- [Safety Design](Safety-Design) — the transactional apply pipeline built on top of `Yubix.Core`
- [What Yubix Changes](What-Yubix-Changes) — the exact file-by-file inventory of every read and write
- [Surviving OS Updates](Surviving-OS-Updates) — how the pacman hook and drift checks fit in
- [Using Yubix](Using-Yubix) — what all of this looks like from the GUI
- [Distro Support](Distro-Support) — how the layout above is resolved at runtime, with no distro check
