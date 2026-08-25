# Yubix

Use your YubiKey — or any FIDO2 security key — for login and sudo on Linux, without ever hand-editing a config file.

Setting up a security key for Linux authentication normally means editing PAM files in `/etc/pam.d/`, where one wrong keyword can lock you out of your own machine. Yubix replaces that with a native desktop app (dark graphite + teal) and a safety pipeline built so that a lockout shouldn't be possible even if the app crashes, the machine reboots mid-change, or you just walk away.

## What it does

- **Enroll by touch.** No `pamu2fcfg`, no config files — two touches: one to enroll the key, one on a live self-test that has to pass before it becomes usable.
- **Pick where the key works.** Sudo & admin prompts, the Plasma lock screen, the login screen (Plasma Login Manager, SDDM or LightDM — whichever you run) — each turned on independently, each as either *touch instead of password* or *password + touch (2FA)*.
- **Never lock you out.** Every apply runs on a countdown that auto-reverts unless you confirm it, a boot-time failsafe reverts unconfirmed changes if the machine reboots mid-change, and Ctrl+Alt+F3 (TTY login) is never touched — your password always works there. Full pipeline in [Safety Design](Safety-Design).

## Status

Yubix is **v0.0.6** and in **early development**. The core pipeline — enroll, live self-test, transactional apply, countdown auto-revert, boot failsafe — is implemented and under active testing, but the project isn't packaged for general distribution yet.

- **Demo mode is the recommended way to explore Yubix right now.** It's the same app and the same helper, pointed at a sandbox instead of your real system, so nothing you do in it can affect how you actually log in. See [Getting Started](Getting-Started).
- **Real-mode install** (`makepkg -si`) exists and is functional, but it's the newest and least field-tested path in the project. If you try it, read [Safety Design](Safety-Design) first so you know what the countdown does and how to recover from a TTY if you ever need to.

## Pages

- **[Getting Started](Getting-Started)** — prerequisites, running the demo, installing for real
- **[Distro Support](Distro-Support)** — which distros work, and how Yubix figures out your system's layout without ever checking its name
- **[Using Yubix](Using-Yubix)** — the GUI walkthrough: enrolling a key, choosing surfaces and modes, applying changes
- **[Safety Design](Safety-Design)** — the lockout-proof pipeline, step by step, and emergency recovery
- **[Surviving OS Updates](Surviving-OS-Updates)** — how Yubix protects its setup against pacman/Plasma updates
- **[Architecture](Architecture)** — components, the PAM strategy, D-Bus/polkit design

## License

[GPL-3.0-or-later](https://github.com/codingncaffeine/yubix/blob/main/LICENSE).
