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
mkdir -p $YUBIX_ROOT/etc/pam.d $YUBIX_ROOT/usr/lib/pam.d $YUBIX_ROOT/var/lib/yubix
cp /etc/pam.d/sudo $YUBIX_ROOT/etc/pam.d/
cp /usr/lib/pam.d/{polkit-1,kde,plasmalogin} $YUBIX_ROOT/usr/lib/pam.d/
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

## Next

- [Using Yubix](Using-Yubix) — walk through enrolling a key and turning on surfaces
- [Safety Design](Safety-Design) — what protects you if something goes wrong
- The test suite runs from the repo root with `dotnet test`
