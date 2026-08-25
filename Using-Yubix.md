# Using Yubix

This page walks through the Yubix window itself — the same window whether you're in demo mode or running for real (see [Getting Started](Getting-Started)). It has five parts: your security key, your enrolled keys, the surfaces you protect, the safety net, and an activity log.

## Enrolling a key

Plug in your key and click **Enroll this key…**. Yubix asks for a nickname (e.g. "Blue 5C — desk") and, only if your key has one set, its FIDO2 PIN — leave that field empty for touch-only keys.

Enrollment happens in two touches:

1. **Enroll.** The key blinks; you touch it, and Yubix stages a new credential. Nothing real has changed yet.
2. **Verify.** Yubix immediately live-tests the staged credential by running a real PAM authentication against it, on a **throwaway PAM service** that exists only for this one test. The key blinks again; you touch it again.

Only if that second touch succeeds is the credential promoted into the real mapping file and made usable anywhere. If the self-test fails, nothing is activated — you can just try again. This is deliberate: Yubix would rather make you touch the key twice than let a bad enrollment go live.

> **FIDO2 PIN note:** the PIN field exists for keys that have a PIN set, but the PIN-required flow is still being verified — if your key requires a PIN, treat that path as less proven right now than plain touch-only enrollment.

In demo mode with no real key plugged in, enrollment and verification are simulated instantly with no touch steps, so you can see the flow end to end. Plug in a real key and refresh to exercise the real flow instead — your real key against real PAM, with only the resulting files kept inside the sandbox.

## Removing a key

Each enrolled key has its own **Remove…** button next to its nickname in the Enrolled keys card. Clicking it asks for confirmation first, since the key stops working immediately, everywhere, for that user once you confirm.

Removal goes through the same backed-up transaction engine as everything else — `/etc/u2f_mappings` is rewritten to drop that one credential (see [What Yubix Changes](What-Yubix-Changes)) — so it's undoable from a terminal with `sudo yubix-restore --last`, the same as reverting an apply.

- Any other enrolled keys, yours or another user's, keep working untouched.
- If it's the **last** key enrolled for that user, every surface simply falls back to password for them — the same `nouserok` behavior that makes rollout safe in the first place also means removal can never lock anyone out, even on a surface set to Password + touch (2FA).
- If a key is mid-enrollment (staged, not yet self-tested), Yubix won't let you remove anything until that enrollment is finished or discarded via Restore Defaults — see [Safety Design](Safety-Design) for why enrollment stays staged until it passes.

## Choosing surfaces and modes

Three surfaces, each with its own dropdown and status badge:

| Surface | Covers |
|---|---|
| **Sudo & admin prompts** | Terminal `sudo`, `pkexec`/`run0`, and System Settings authorization dialogs (all authenticate through polkit) |
| **Lock screen** | Unlocking your Plasma session |
| **Login screen** | Your login screen — Plasma Login Manager, SDDM or LightDM, whichever is active (see [Distro Support](Distro-Support)) — select your user, press Enter on the empty password box, then touch your key |

Each surface offers up to two ways to turn it on:

- **Touch instead of password.** A touch signs you in. Your password keeps working as a fallback on that same surface — this mode alone can never lock you out.
- **Password + touch (2FA).** Both are required. A password by itself is no longer enough on that surface. Because this removes the password-only fallback, Yubix expects you to enroll a backup key first — and if you try to apply 2FA with only one key enrolled, the app stops and makes you explicitly acknowledge the risk (*"Password + touch means a password alone will NO LONGER work… losing or breaking it locks them until you recover"*) before it will continue.

The **login screen only offers Touch instead of password** — 2FA there is intentionally not exposed yet in this version. (Passwordless login there also means KWallet stays locked until you type a password elsewhere, since it needs a typed password to auto-unlock — worth knowing if you rely on it.)

## Applying changes

Change any dropdown and the footer prompts you to click **Apply changes**. Applying:

1. Backs up every file it's about to touch and writes a manifest, durably, before anything else.
2. Arms the boot failsafe.
3. Writes the new PAM configuration.
4. Immediately starts a **90-second countdown** in a "Keep these settings?" dialog.

While the countdown runs, go test the change for real — open a new terminal and try `sudo`, for instance. Click **Keep settings** to confirm, or **Revert now** to undo immediately. If you do nothing and the countdown reaches zero, Yubix reverts everything automatically — no confirmation needed to fail safe.

The full reasoning behind this order — and what happens if the app or the machine itself dies partway through — is in [Safety Design](Safety-Design).

## Revert last change

The **Revert last change** button in the Safety net card undoes the most recently applied change on demand, without waiting for a countdown — useful if you already confirmed something and changed your mind.

## Restore defaults

**Restore defaults** in the footer removes every Yubix change from PAM in one step: password-only authentication everywhere, as if Yubix had never touched the system. Your enrolled key data is kept, so turning a surface back on later doesn't mean re-enrolling.

## Activity log

The Activity card at the bottom logs every status refresh, enrollment, apply, and revert, plus any warnings Yubix's update watchdog surfaces — a stale vendor file, a `.pacnew` waiting to be merged, a missing `pam_u2f.so`, and so on. See [Surviving OS Updates](Surviving-OS-Updates) for what each of those means and what to do about it.

## See also

- [Safety Design](Safety-Design) — the full pipeline behind Apply, and how to recover from outside the GUI if something goes wrong
- [What Yubix Changes](What-Yubix-Changes) — exactly which files enrolling, applying, and removing a key touch
- [Architecture](Architecture) — what's actually happening under the hood
