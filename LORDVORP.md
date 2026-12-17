# lordvorp COSMIC mirror

Change list for the local COSMIC checkouts on 2026-12-17.

`master` on the compositor and cosmic-portal forks is stock pop-os. The working branch on each checkout is `local`. Compare `master...local` for the whole delta.

## Stock bases

| Repo | Stock tip | Working branch |
|------|-----------|----------------|
| cosmic-comp | pop-os `d7792657` `fix(shell): don't fullscreen the other windows of a stack (#3202)` | `local`, 6 commits ahead |
| xdg-desktop-portal-cosmic | pop-os `23c4aac` `fix: screenshot in clipboard lost when unplugging display (#416)` | `local`, 3 commits ahead |
| xdg-desktop-portal | flatpak `ee298d18`. lordvorp `main` stays the 1.21.1 debian delta `4c0548de` | installed binary is already 1.21.1 |
| cosmic-files | pop-os `6f249f9` `Preserve original filenames when moving files out of trash (#2157)` | `local`, 1 commit ahead |

InputCapture is not in pop-os `master`. Pop noble's compositor package candidate is `93efbab6`, which is inside this git `master` and a few commits behind the tip.

## cosmic-comp `local`

| Commit | What |
|--------|------|
| resize cursor, keep | Keep the resize cursor for the whole border drag, including corners |
| resize cursor, restore | Put the resize cursor back when the drag ends and the pointer is still on the border |
| InputCapture | EIS receiver, zones, barriers, enable/disable/release, and hide the cursor while capture is active |
| InputCapture tests | Session and barrier regressions |
| Xwayland selection | Clearing one Xwayland selection drops only that buffer's dirty flag |
| Touchpad companion | `DisableOnExternalMouse` covers the touchpad and the sibling relative "Mouse" node in the same libinput group |

The touchpad config on this machine is already `DisableOnExternalMouse`. Disable-while-typing stays on and is not this fix. The sibling node is what still moves the pointer while touch-typing.

One conflict was merged by hand: `src/dbus/mod.rs` keeps upstream Xwayland EI access (`ei_sender`, `xwayland_ei_access_dialog`) and adds the InputCapture sender, owner check, and signals beside it.

## xdg-desktop-portal-cosmic `local`

| Commit | What |
|--------|------|
| InputCapture + Clipboard | Portal InputCapture and Clipboard through ext-data-control. `cosmic.portal` advertises both interfaces |
| Tests | Clipboard gates and mime hardening |
| Access dialog | Denied dialogs still fill `always_allow: false`, which the confirmation result requires |

`Start` reports clipboard only when the session asked for it and the backend is up.

## xdg-desktop-portal frontend

Pop's package is still 1.18.4 and is apt-held. `/usr/libexec/xdg-desktop-portal` is the 2026-10-07 build of upstream 1.21.1, which is the release that offers Clipboard on InputCapture sessions. flatpak `main` has not moved since the last sync. This install leaves that binary in place.

## cosmic-files `local`

After a cut selection is fully moved, the cut clipboard is cleared so a later paste does not retry deleted paths. That behavior is not in pop-os `6f249f9`.

## Left off

PRIMARY / middle-click selection sharing stays closed. It was reverted on purpose and is not part of this install.

## Install

Built on cypher in `cypher-noble-build` (Ubuntu noble, glibc 2.39), copied back, and installed over the held packages. The running compositor keeps the previous inode until reboot.
