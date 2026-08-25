# Getting Started

Yubix is one app with two modes: a sandboxed demo that touches nothing real, and a real install that changes how you actually log in. Start with the demo — see [Home](Home) for why.

## Prerequisites

```sh
sudo pacman -S --needed dotnet-sdk pam-u2f libfido2 pam_wrapper
```

- `dotnet-sdk` — builds and runs the app for the demo/dev path (a real package install pulls in `dotnet-runtime` instead, automatically)
- `pam-u2f`, `libfido2` — the FIDO2/U2F PAM module and key tooling Yubix drives
- `pam_wrapper` — lets the demo authenticate your real key through real PAM without touching real files

## Run the demo (nothing real is changed)

```sh
git clone https://github.com/codingncaffeine/yubix
cd yubix
scripts/yubix-demo
```

This builds the app if it isn't already built, creates a **fresh sandbox** at `~/yubix-fakeroot` (seeded with copies of your real PAM files), starts the helper on your session's D-Bus bus, and launches the GUI against it. Closing the window cleans up the helper; running the script again always starts from a fresh sandbox, so the demo is safe to repeat.

### What the demo actually does

Yubix is not two different programs — the demo is the same GUI, the same `yubix-helper`, and the same `Yubix.Core` engine as a real install, just pointed at a different `/etc`. Setting the `YUBIX_ROOT` environment variable re-roots every path Yubix touches into that sandbox directory, moves the helper onto the **session** D-Bus bus instead of the system one, and skips polkit entirely. If a security key is plugged in, the demo enrolls it and live-verifies it against **your real key through real PAM** (via `pam_wrapper`) — only the resulting file changes land inside the sandbox, never in `/etc`.

| | Demo (fake root) | Real |
|---|---|---|
| PAM files written | `~/yubix-fakeroot/etc/pam.d/…` | `/etc/pam.d/…` |
| Helper runs on | session bus, as your user | system bus, as root |
| polkit authentication | skipped | required for every change |
| Security key | real key if present, simulated otherwise | real key |
| Can it affect your login? | never | yes — guarded by countdown + boot failsafe (see [Safety Design](Safety-Design)) |

If no key is plugged in, the demo simulates one instantly with no touch steps, so you can still see the full flow. Plug a real key in and hit Refresh in the app to switch to the real hardware flow.

### Running the demo by hand

If you'd rather drive the pieces yourself instead of using the launcher script:

```sh
export YUBIX_ROOT=$HOME/yubix-fakeroot
mkdir -p $YUBIX_ROOT/etc/pam.d $YUBIX_ROOT/usr/lib/pam.d $YUBIX_ROOT/var/lib/yubix \
         $YUBIX_ROOT/etc/systemd/system
# copy each service from whichever directory your distro really keeps it in
for f in sudo polkit-1 kde plasmalogin sddm lightdm; do
    cp "/etc/pam.d/$f"     "$YUBIX_ROOT/etc/pam.d/"     2>/dev/null
    cp "/usr/lib/pam.d/$f" "$YUBIX_ROOT/usr/lib/pam.d/" 2>/dev/null
done
# the login surface follows the display-manager alias
ln -s "$(readlink /etc/systemd/system/display-manager.service)" \
      "$YUBIX_ROOT/etc/systemd/system/display-manager.service"
dotnet run --project src/Yubix.Helper &   # helper on the session bus
dotnet run --project src/Yubix.App        # the app, talking to it
```

## Installing for real

> Real mode is functional but is the newest, least field-tested path in Yubix today. It changes files that control how you actually log in. Read [Safety Design](Safety-Design) before relying on it, and keep a TTY (Ctrl+Alt+F3) or a root shell handy the first time you apply a change, just in case.

Real mode has no special flag — it's simply what happens when `YUBIX_ROOT` is **not** set. But it only works once installed, because the helper has to run as root on the *system* D-Bus bus, which needs the D-Bus service/policy files, the polkit action, and the boot-failsafe systemd unit already in place. You can't `dotnet run` your way into real mode.

```sh
cd yubix/packaging
makepkg -si
```

This builds both the app and the helper and installs everything real mode needs: the `yubix` binary, `yubix-helper` (D-Bus-activated on demand as `io.github.codingncaffeine.yubix`), the polkit policy, the `yubix-failsafe.service` boot unit (enabled automatically on install — see [Safety Design](Safety-Design)), the `yubix-restore` emergency script, and the pacman hook described in [Surviving OS Updates](Surviving-OS-Updates).

Then launch **Yubix** from your application menu. Read-only status checks need no authentication; any actual change (enrolling a key, applying a surface) prompts through polkit.

### Login screen support: Plasma Login Manager, SDDM or LightDM

The "Login screen" surface doesn't assume one display manager — Yubix reads the `/etc/systemd/system/display-manager.service` symlink (the same mechanism systemd itself uses to start your display manager) and targets whichever one is actually active:

- **Plasma Login Manager** (`plasmalogin.service`) — CachyOS's default.
- **SDDM** (`sddm.service`) — the default on plain Arch + KDE, EndeavourOS's KDE edition, and several other distros.
- **LightDM** (`lightdm.service`) — the default on EndeavourOS's Xfce4, i3, Budgie, Cinnamon and MATE editions.

So Yubix works on all three without any configuration on your part — and without ever checking which distro you're on, which is explained in [Distro Support](Distro-Support). If your display manager is something else, the login-screen surface shows as unavailable and the Activity log says so explicitly, rather than silently doing nothing — sudo/admin prompts and the lock screen are unaffected either way, since only the login-screen surface depends on which display manager you run.

If you switch display managers later (say, SDDM to Plasma Login Manager) after having turned the login surface on, Yubix notices the old one's PAM file still carries a Yubix line that's no longer in use and flags it in the Activity log. **Restore Defaults** always cleans up every login-screen service it knows about, not just the currently active one, so a display-manager switch can never strand a stale line behind — see [What Yubix Changes](What-Yubix-Changes) for exactly which file that means in your case.

## Next

- [Distro Support](Distro-Support) — how Yubix works out your system's PAM layout, and which distros are confirmed
- [Using Yubix](Using-Yubix) — walk through enrolling a key and turning on surfaces
- [Safety Design](Safety-Design) — what protects you if something goes wrong
- The test suite runs from the repo root with `dotnet test`
