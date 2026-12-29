# Trimmed Thaw: plan for this fork

This fork cuts Thaw down to a smaller menu bar manager for personal use. No features have been removed yet. This plan was written against `development` at `4c7567a1`.

Punkto, the minimal app in this repository, was tried first. It does hiding and ordering well, but its bar shows app icons. Thaw's bar shows pictures of the real menu bar icons, and that feature is why this fork starts from Thaw.

## What stays

- Hiding and ordering menu bar items
- Pictures of the real icons (`Thaw/Items/Capture`, `packages/ThawCapture`, `targets/MenuBarCaptureService`)
- The Thaw Bar and its per-display settings

## What goes

Lines exclude tests. "Tied to" counts other files that mention a type from the feature. It is a name match, so treat it as a rough guide.

| | Feature | Lines | Tied to | Status |
|---|---|---|---|---|
| a | Scripts, triggers and widgets | 5,200 | 18 files | Proposed cut |
| b | Menu bar styling | 8,300 | 23 | Proposed cut |
| c | Profiles and per-Space settings | 6,900 | 48 | Proposed cut |
| f | Stand-ins for Apple's own icons | 5,100 | 22 | Proposed cut |
| g | Punkto and PunktoEngine | 10,000 | Not linked by the Thaw app | Proposed cut |
| h | ThawCtl, Control Center controls, fuzzing | 1,000 | 8 | Proposed cut |
| i | Recording alerts and Zen Mode | 800 | 14 | Proposed cut |
| d | Search and keyboard shortcuts | 4,200 | up to 50 | Undecided, suggest keeping |
| e | `thaw://` links | 3,500 | 32 | Undecided, suggest cutting |
| j | Item groups | 3,500 | 36 | Undecided, suggest cutting |
| k | Spacers | 1,700 | 27 | Undecided, suggest cutting |
| l | Notch panel, swap bar, leading bar, layout dashboard | 5,300 | 15 | Undecided, suggest cutting |

The owner has not confirmed any of these. Confirm the list before removing code.

## Order of work

1. **Prove an unmodified build works.** Upstream has confirmed that builds signed outside its team compile, but not how they behave when running. Set the signing team, build, and check hiding, ordering and icon pictures in the running app. Stop here if any of them fails.
2. **Give the fork its own identity.** Change the app name and bundle IDs, including the app group, the capture service and the helper apps. Turn off Sparkle, or an official update will replace this build. The feed is set in `Thaw/Resources/Info.plist` and `Thaw/System/Updates.swift`.
3. **Remove one feature per pull request**, starting with g because the app doesn't link it. Build, run the tests, and check hiding and pictures after each one.

## Things to know

- `scripts/devrun.sh` quits a running Thaw Debug, replaces `/Applications/Thaw Debug.app`, and changes the real menu bar. Ask before running it. Quit Thaw and Punkto first, because only one app can manage the menu bar.
- Run the app from `/Applications`. macOS 27 can drop its icon if it runs from a build folder.
- Deleting Punkto also means updating the CI, release and test scripts that mention it.
- PlatformRuntimeKit, the closed component that hides items, allows modified builds for personal use. Sharing one needs the Thaw developers' written permission until that version's one-year open date. The rest of Thaw is GPL-3.0.
- `gh` picks the upstream repository by default in a fresh clone. Run `gh repo set-default lubelski/Thaw` first, so pull requests don't go to upstream.
