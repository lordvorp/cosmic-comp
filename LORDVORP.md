# lordvorp COSMIC mirror

This file is the change list for the local COSMIC checkouts on 2026-12-13.

`master` on each fork is stock upstream. Local changes sit on named branches, so a compare against `master` is the whole delta.

## Stock bases

| Repo | Stock remote | Stock branch tip | lordvorp default |
|------|--------------|------------------|------------------|
| cosmic-comp | https://github.com/pop-os/cosmic-comp | `5035d8af` `fix: include cosmic-comp-ipc in Nix crane src` | `master` |
| xdg-desktop-portal-cosmic | https://github.com/pop-os/xdg-desktop-portal-cosmic | `23c4aac` `fix: screenshot in clipboard lost when unplugging display (#416)` | `master` |
| xdg-desktop-portal | https://github.com/flatpak/xdg-desktop-portal | local `main` is `ee298d18` `doc: Fix missing and ambiguous member references` | `main` stays the packaging delta |

Pop noble's packaged compositor candidate at this sync is `aef7e8ba`, 17 commits behind pop-os `master`. This checkout follows git `master`, which is the newer source.

The previous lordvorp default branches were the October integration stacks, not stock:

- cosmic-comp `lordvorp/master` was `db60792d`
- xdg-desktop-portal-cosmic `lordvorp/master` was `0d04533`
- xdg-desktop-portal `lordvorp/main` is `4c0548de` (the unofficial 1.21.1 debian delta)

The compositor and cosmic-portal default branches now match pop-os `master`. The old tips stay reachable as `archive/lordvorp-master-db60792` and `archive/lordvorp-master-0d04533`.

`lordvorp/xdg-desktop-portal` is not a source mirror. It is only the `debian/` delta for the Deskflow 1.21.1 test package. A push of flatpak `main` was rejected because that remote does not contain the upstream history. `main` there is unchanged at `4c0548de`, and the same commit is also tagged on `archive/lordvorp-main-4c0548de`. The local checkout's `main` is flatpak upstream `ee298d18`. Pop's installed package remains 1.18.4.

## What this working tree adds

Branch: `disable-touchpad-on-mouse`

Base: pop-os cosmic-comp `5035d8af`

One behavior change, reapplied from the 2026-10-15 patch:

**Fix.** Built-in Dell/Synaptics clickpads expose two kernel nodes in one libinput group: the touchpad itself, and a sibling relative "Mouse" node. `disable-while-typing` mutes the touchpad node. The sibling node keeps moving and clicking while touch-typing. Stock `TouchpadOverride` only has `None` and `ForceDisable`, and `ForceDisable` only covers devices with a tap-finger count. The sibling node is outside that check.

This branch adds `TouchpadOverride::DisableOnExternalMouse` and applies it to the touchpad and every other node in that touchpad's libinput group.

- If the node supports libinput `DISABLED_ON_EXTERNAL_MOUSE`, use that mode.
- If it does not, disable the node outright while an external pointer is present, and enable it again when that pointer is gone.
- Pointers outside the touchpad group, including the USB mouse, stay untouched.
- Plugging or unplugging a mouse reapplies every device, so the sibling node follows the mouse.

Sheila's config already selects this mode:

`~/.config/cosmic/com.system76.CosmicComp/v1/input_touchpad_override` = `DisableOnExternalMouse`

`disable-while-typing` stays on in `input_touchpad`. It is not the fix. The sibling node is.

Files:

| File | Change |
|------|--------|
| `cosmic-comp-config/src/input.rs` | Add `DisableOnExternalMouse` |
| `src/config/touchpad_policy.rs` | Decide the send-events state for touchpad, companion, and unrelated devices |
| `src/config/mod.rs` | Apply that state, and recompute it for every device |
| `src/backend/kms/mod.rs` | Reapply input after a device is added or removed |

xdg-desktop-portal-cosmic and xdg-desktop-portal have no local behavior patch on this install. Their working trees are the stock tips above.

## Deferred local patches

These were asked for earlier. They stay on their old branches and are not in this install.

| Patch | Where it still lives | Why it is off this install |
|-------|----------------------|----------------------------|
| InputCapture D-Bus, cursor hide while captured, InputCapture tests | cosmic-comp `inputcapture-clipboard`, `inputcapture-on-41497b42`, `hide-cursor-during-input-capture`, `pr-2853` | Deskflow is parked |
| Portal InputCapture and Clipboard via ext-data-control | xdg-desktop-portal-cosmic `inputcapture-clipboard`, `inputcapture-on-4902f57`, `pr-369` | Deskflow is parked |
| Xwayland selection dirty-flag fix | cosmic-comp `inputcapture-clipboard` (`e18e668c`) and the old integration branch | Part of the Deskflow clipboard stack |
| Resize-cursor border drag, including corner handling | cosmic-comp `resize-cursor` (`db2db0b8`, `10ebfd13`) | Usable without it for now |
| PRIMARY / middle-click selection work | cosmic-comp and portal `primary-selection-closed` branches | Closed earlier; not requested now |
| xdg-desktop-portal frontend 1.21.1, Clipboard version bump | local `packaging-1.21.1-lordvorp`; installed binary is the 2026-10-07 overwrite of `/usr/libexec/xdg-desktop-portal` | Needed for Deskflow InputCapture clipboard, not for the touchpad fix. Pop's package is still 1.18.4 |
| cosmic-files clear cut clipboard after a completed move | cosmic-files `fix/clear-cut-clipboard-after-move` `60c619d` | Known cut/paste-and-move bug. Left as-is. pop-os cosmic-files `master` has since moved `f120c0c` → `6f249f9` |

## Install shape

The compositor binary is this branch, built on cypher in the noble/glibc 2.39 container, then copied back to sheila.

The COSMIC portal binary is stock `23c4aac`, built the same way.

`cosmic-comp` takes effect after reboot. The running compositor keeps the old inode until then.
