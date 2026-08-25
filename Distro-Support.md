# Distro Support

Yubix never asks which distribution it's running on.

There is no `/etc/os-release` read anywhere in the codebase, and no `if (distro == …)` branch. Distro names appear in exactly two places in the source — code comments and test fixture labels — and neither one changes what the program does. Every layout decision is made from what's actually on the machine at the moment it looks.

That's a deliberate design rule, not an accident of how it grew, and it's the reason a distro nobody tested can still work correctly.

## Confirmed working

| Distro | Desktop | Login screen |
|---|---|---|
| CachyOS | KDE Plasma | Plasma Login Manager (`plasmalogin`) |
| EndeavourOS | KDE Plasma | SDDM (`sddm`) |

Both are covered by unit tests built from PAM files captured off real installs, asserting that the two layouts produce structurally identical results. LightDM (`lightdm`) — the login manager on EndeavourOS's Xfce4, i3, Budgie, Cinnamon and MATE editions — is supported and tested against the stock Arch file, but hasn't yet been run on a live LightDM desktop.

Arch-family distros generally lay PAM out one of the two ways described below, so they have a good chance of working untouched. The honest answer for anything not in that table is: try it in the [demo](Getting-Started), which seeds a sandbox from your real PAM files and can't change anything.

## The three things Yubix actually reads

### 1. Which login screen you run — the `display-manager.service` symlink

`/etc/systemd/system/display-manager.service` is a symlink that systemd itself uses to start your login screen. Yubix reads the link target's filename and maps it to the PAM service that display manager authenticates through:

| Symlink points at | PAM service Yubix manages |
|---|---|
| `plasmalogin.service` | `plasmalogin` |
| `sddm.service` | `sddm` |
| `lightdm.service` | `lightdm` |

You can see the same thing it sees:

```sh
readlink /etc/systemd/system/display-manager.service
```

If the symlink points at a display manager Yubix doesn't know (GDM, LY, greetd…), the login-screen surface reports as **unavailable** and the Activity log names the display manager it found. Nothing is guessed and nothing is written — the other three surfaces (sudo, admin prompts, lock screen) are unaffected, since only the login surface depends on which display manager you run.

If there's no symlink at all — a container, a fresh chroot, the demo sandbox — Yubix falls back to probing the services it knows, in order, and takes the first one that exists on disk.

### 2. Where each service's PAM file actually lives

A PAM service can be defined in either of two directories, and Linux-PAM's own rule is that `/etc/pam.d/<name>` **fully shadows** `/usr/lib/pam.d/<name>` — there is no merging. Which directory holds the file therefore decides which technique is safe, and Yubix picks per service, on your machine, by looking:

| What's on disk | What Yubix does | What turning it **Off** does |
|---|---|---|
| Only `/usr/lib/pam.d/<name>` (a vendor file, no `/etc` copy) | **Creates** `/etc/pam.d/<name>`: the vendor file's exact content plus one marked line | Deletes the file it created, un-shadowing the vendor file — as if Yubix had never been there |
| `/etc/pam.d/<name>` already exists (the package ships it there) | **Inserts** one marked line into the existing file, in place | Strips that one line back out; the rest of the file is byte-for-byte what it was |

This is per-service, not per-distro. `sudo` ships its PAM file in `/etc/pam.d/` everywhere, so it has always taken the in-place route. The login screen is where distros differ: some ship it as a `/usr/lib` vendor file that gets shadowed, others ship it directly in `/etc/pam.d/` and it gets the in-place line. Same code path either way, and either way the resulting file differs from the original by exactly one line.

Before v0.0.6 Yubix assumed the login file was always a vendor file to shadow. On a distro that ships it in `/etc/pam.d/` there was no vendor file to copy, so the login surface simply reported as unavailable. That assumption is gone — the file's actual location decides.

### 3. What the last update left behind

Two sibling files next to a PAM file tell Yubix what pacman did, and both are checked live and by the pacman hook:

- **`<file>.pacnew`** — the package shipped a new version of a file you'd modified. Merge it, or an eventual overwrite drops the Yubix line.
- **`<file>.pacsave`** — the package stopped owning that path entirely. That's almost always an `/etc` → `/usr/lib` migration, so the surface is now served by a vendor file and your line is parked in the `.pacsave`. Re-applying rebuilds from the new base.

See [Surviving OS Updates](Surviving-OS-Updates) for the full set of update hazards these belong to.

## Why not just detect the distro

A distro name is a guess about a layout. The layout is the thing that matters, and it's readable directly — so reading it is both simpler and more correct.

It's also not stable. Within the last two years polkit moved its own PAM file from `/etc` to `/usr/lib`, and CachyOS renamed its login manager's PAM service from `sddm` to `plasmalogin`. Under a name check, each of those is a new branch to write, ship, and get right; under Yubix's approach they're just different answers to questions it was already asking every time it ran. The same applies to anything a *user* changes — installing a different display manager, or switching desktops — which no distro check could ever see.

The practical result: Yubix behaves correctly on machines its author has never seen, and adding support for a new login manager is one line in a lookup table, not a distro port.

## Where this lives in the source

| Thing | Where |
|---|---|
| Display-manager mapping, probe order, login-service resolution | `Surfaces.LoginServiceForDm`, `Surfaces.KnownLoginServices`, `Surfaces.ResolveLoginService` — `src/Yubix.Core/Models.cs` |
| Every filesystem path, all re-rootable for the demo | `YubixPaths` — `src/Yubix.Core/YubixPaths.cs` |
| The only code that changes a file's content | `PamGenerator.Render` — `src/Yubix.Core/PamGenerator.cs` |
| Cross-layout parity, from captured real PAM files | `CoreTests` — `src/Yubix.Tests/CoreTests.cs` |

## See also

- [What Yubix Changes](What-Yubix-Changes) — the file-by-file inventory, including which technique applies to your login screen
- [Getting Started](Getting-Started) — the demo, and what to expect on an unsupported display manager
- [Architecture](Architecture) — the PAM strategy these rules implement
- [Surviving OS Updates](Surviving-OS-Updates) — `.pacnew`, `.pacsave`, renames, and the pacman hook
