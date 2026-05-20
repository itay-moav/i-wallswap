# Future state: per-monitor and per-Space wallpapers

`wallswap` (the current bash tool) can only set one image system-wide, because
the MDM enforces a single file path and we swap that file's bytes. That's a
hard ceiling on the current approach.

This document describes a sibling project — provisionally `wallswap-overlay` —
that breaks that ceiling by abandoning the wallpaper system entirely and
painting pixels into per-display windows positioned just above the wallpaper
layer.

## Goal

- Different image on each connected display.
- Optionally different image on each Space (virtual desktop).
- Independent rotation timers per display.
- Survives display hot-plug, sleep/wake, Space switches, lid open/close.
- Starts on login, runs invisibly, no Dock or menu-bar presence required.
- Works on any Mac (MDM-managed or not) — does not depend on the file-swap
  trick `wallswap` uses, so the prerequisites are different.

## Why this works where `setDesktopImageURL` doesn't

The wallpaper *system* is owned by `WallpaperAgent`, which an MDM profile can
control. But `WallpaperAgent` only renders into a specific `CGWindowLevel`
("desktop"). Any application can place its own `NSWindow` at the same level,
or one tick above it. From a stacking perspective those windows sit between
the wallpaper and the desktop icons (if you want), or just above the icons
(if you don't care about icons being visible). MDM can't block that — those
are just regular windows owned by your user process.

Übersicht and Plash both use this exact mechanism.

## Architecture

A single Swift app, daemonized via a per-user LaunchAgent. No XPC, no
helpers, no entitlements.

```
wallswap-overlay (one process)
├── DisplayController (one per CGDirectDisplayID)
│   ├── owns one borderless NSWindow positioned at display.frame
│   ├── window.level = .init(Int(CGWindowLevelForKey(.desktopWindow)))
│   ├── collectionBehavior = [.canJoinAllSpaces, .stationary, .ignoresCycle]
│   ├── window.isMovable = false
│   ├── contentView = ImageView (NSImageView or custom CALayer)
│   └── owns its own RotationTimer (per-display interval, per-display gallery)
├── DisplayWatcher
│   ├── observes NSApplication.didChangeScreenParametersNotification
│   └── reconciles DisplayControllers on hot-plug / resolution change
├── ConfigStore
│   ├── reads/writes ~/Library/Application Support/wallswap-overlay/config.json
│   └── schema below
└── CLI surface
    ├── wallswap-overlay start   (registers LaunchAgent, runs in foreground if invoked manually)
    ├── wallswap-overlay stop    (unloads LaunchAgent, exits running instance)
    ├── wallswap-overlay status  (lists displays, current image, next rotation)
    ├── wallswap-overlay set <display-id> <image-path>
    ├── wallswap-overlay gallery <display-id> <dir>
    ├── wallswap-overlay rotate <display-id> <interval>
    └── wallswap-overlay reload  (re-read config without restarting)
```

`DisplayController.window.collectionBehavior` is the load-bearing detail. The
window must opt into all Spaces (`.canJoinAllSpaces`) and not migrate when
the user switches Spaces (`.stationary`). Without this, you'll see the image
flicker or follow the user across desktops.

### Key APIs

| Need                          | API                                                              |
| ----------------------------- | ---------------------------------------------------------------- |
| Enumerate displays            | `NSScreen.screens` and `CGGetActiveDisplayList`                  |
| Stable display identifier     | `NSScreen.deviceDescription[NSScreenNumber]` → `CGDirectDisplayID` |
| Hardware-stable across reboot | `CGDisplayCreateUUIDFromDisplayID` / `CGDisplayGetDisplayIDFromUUID` |
| Place at desktop level        | `window.level = NSWindow.Level(rawValue: Int(CGWindowLevelForKey(.desktopWindow)))` |
| Span all Spaces               | `window.collectionBehavior = [.canJoinAllSpaces, .stationary, .ignoresCycle]` |
| Track Space changes           | `NSWorkspace.shared.notificationCenter` `activeSpaceDidChangeNotification` |
| Track display hot-plug        | `NSApplication.didChangeScreenParametersNotification`            |
| Display sleep/wake            | `NSWorkspace.shared.notificationCenter` `screensDidWakeNotification` |
| Smooth image fade             | `CABasicAnimation` on `CALayer.contents`                         |

Use the *UUID*, not the `CGDirectDisplayID`, for persistent config keys.
Display IDs are reassigned on reboot; UUIDs are stable per physical display.

### Per-Space wallpapers (the harder feature)

macOS doesn't expose a public API for "list all Spaces" or "switch to Space
N." The private `CGSCopyManagedDisplaySpaces` / `CGSGetActiveSpace` API in
`SkyLight.framework` does, but using it locks you out of the Mac App Store
and is fragile across macOS versions.

A workable, public-API-only design:

1. Stop trying to render *into* each Space. Instead, listen for
   `NSWorkspace.activeSpaceDidChangeNotification`.
2. Maintain a per-display, per-Space mapping in config: `[displayUUID:
   spaceCounter: imagePath]`. We don't know the Space's identity, but we
   know "the user just switched to a new active Space" and we can assign a
   monotonic counter.
3. On every active-Space change, swap the image displayed in each
   `DisplayController.window` to the one configured for the new Space.

This loses persistence across reboots (Space identities reset), but
everything else works. Document this limitation; offer per-Space as a
"best-effort" feature.

A future variant could opt into the private SkyLight APIs behind a build
flag for users who want stable Space identities and don't care about App
Store distribution.

## Config schema

`~/Library/Application Support/wallswap-overlay/config.json`:

```json
{
  "version": 1,
  "displays": {
    "37D8832A-2D66-02CA-B9F7-8F30A301B230": {
      "name_hint": "Built-in Retina Display",
      "gallery": "~/Pictures/wallswap-overlay/builtin",
      "rotate_seconds": 3600,
      "fit": "fill",
      "background_color": "#000000",
      "current_image": "~/Pictures/wallswap-overlay/builtin/forest.jpg",
      "spaces": {
        "1": "~/Pictures/wallswap-overlay/builtin/forest.jpg",
        "2": "~/Pictures/wallswap-overlay/builtin/ocean.jpg"
      }
    },
    "06F7CC6E-2360-4729-A1C5-0482877E32C6": {
      "name_hint": "DELL U2725QE (landscape)",
      "gallery": "~/Pictures/wallswap-overlay/landscape",
      "rotate_seconds": 7200,
      "fit": "fit",
      "background_color": "#101010"
    }
  }
}
```

`name_hint` is human-readable, derived from `NSScreen.localizedName`. It's
not used for matching — UUIDs are — but helps users edit the file by hand.

`fit` values: `fit` (letterbox), `fill` (crop), `center` (native size),
`stretch` (axis-independent scale).

## CLI ergonomics

`wallswap-overlay status` should print something like:

```
wallswap-overlay: running (pid 12345)
displays:
  [0] Built-in Retina Display (UUID 37D8832A...)
       gallery:  ~/Pictures/wallswap-overlay/builtin (12 images)
       rotate:   every 1h (next at 14:32)
       current:  forest.jpg (fill)
  [1] DELL U2725QE landscape (UUID 06F7CC6E...)
       gallery:  ~/Pictures/wallswap-overlay/landscape (47 images)
       rotate:   every 2h (next at 15:08)
       current:  golden-gate.jpg (fit)
```

Display indices in CLI output match `NSScreen.screens` order so users can
script against them. UUIDs are shown for the config file.

`wallswap-overlay set 0 ~/Pictures/foo.png` accepts either an index or a
UUID.

## LaunchAgent

`~/Library/LaunchAgents/com.wallswap.overlay.plist`:

```xml
<plist version="1.0">
<dict>
    <key>Label</key><string>com.wallswap.overlay</string>
    <key>ProgramArguments</key><array>
        <string>/usr/local/bin/wallswap-overlay</string>
        <string>start</string>
        <string>--daemon</string>
    </array>
    <key>RunAtLoad</key><true/>
    <key>KeepAlive</key><true/>
    <key>StandardOutPath</key><string>~/Library/Logs/wallswap-overlay/out.log</string>
    <key>StandardErrorPath</key><string>~/Library/Logs/wallswap-overlay/err.log</string>
    <key>ProcessType</key><string>Background</string>
</dict>
</plist>
```

`KeepAlive` so it auto-restarts on crash. `ProcessType: Background` so it
doesn't appear in the user's Dock or get aggressive App Nap treatment.

`wallswap-overlay start` (no `--daemon`) runs in the foreground for testing.
`wallswap-overlay start` (with `--daemon`) writes the LaunchAgent plist and
loads it. We never run two instances concurrently — the daemon mode locks a
file at `~/Library/Application Support/wallswap-overlay/wallswap-overlay.pid`
and exits with an error if a healthy instance is already running.

## Lifecycle edge cases — known to work, must test explicitly

| Event                       | Expected behavior                                            |
| --------------------------- | ------------------------------------------------------------ |
| Display hot-plug (connect)  | New `DisplayController` created from default config; renders within ~500ms |
| Display hot-plug (disconnect) | Controller torn down; rotation timer cancelled; config preserved |
| Display resolution change   | Window reframes to new `screen.frame`; image re-rendered     |
| Lid close (clamshell)       | Built-in display's controller pauses rotation                |
| Lid open                    | Rotation resumes; immediate refresh                          |
| System sleep                | Rotation timers paused; resumed on wake (no missed rotations replay) |
| Space switch                | Each window's image swaps to the per-Space mapping if configured |
| Mission Control             | Windows visible at desktop level; no flicker                 |
| Stage Manager               | Behavior TBD — Stage Manager interacts oddly with `.canJoinAllSpaces`; needs testing |
| App Nap / low-power         | Disable App Nap via `NSProcessInfo.beginActivity(.userInitiated)` while rotation is active |

## Implementation order

Three phases. Each one is independently shippable.

**Phase 1 — single image per display, no rotation, no Spaces.**

- Skeleton Swift package with the AppKit app target.
- `DisplayController` + window setup at desktop level.
- `DisplayWatcher` for hot-plug.
- Hard-coded "image path per display UUID" in JSON.
- CLI: `start` (foreground only), `status`, `set <display> <image>`.
- LaunchAgent template (manual install, no `--daemon` flag yet).
- Manual test pass: connect/disconnect display, switch Space, sleep/wake.

This is the minimum that's already useful — covers the user's actual ask
("different image on each monitor").

**Phase 2 — gallery + rotation.**

- `RotationTimer` per display, fed from `gallery` directory.
- CLI: `gallery`, `rotate`, `reload`.
- `--daemon` mode + `start`/`stop` LaunchAgent management.
- Same image-de-dupe semantics as `wallswap` (allow same-image twice in a
  row, weight against it slightly).

**Phase 3 — per-Space.**

- Listen for `activeSpaceDidChangeNotification`.
- Best-effort Space mapping by monotonic counter.
- CLI: `space-bind <display> <image>` (assigns current Space → image).
- Document the "Space identity resets at reboot" caveat prominently.

## Open questions to settle before Phase 1

1. **Single binary or two?** A monolithic `wallswap-overlay` (CLI + daemon
   in one Swift binary) is simpler but slightly larger. A split design
   (`wallswap-overlayd` daemon + `wallswap-overlay` CLI) follows Unix idiom
   but means two install steps. Recommend monolithic.
2. **Window opacity.** Do we want to support transparent overlays (e.g.
   show the MDM wallpaper through a partial-opacity image)? Trivial to add,
   may surprise users. Default to opaque, allow `"opacity": 0.85` in
   config.
3. **Multi-monitor extends vs. mirroring.** When mirroring, `NSScreen` may
   report multiple entries for the same physical display, or a single
   merged one (varies by macOS version). Need to test and document.
4. **HDR / wide-gamut.** Built-in XDR display can render P3 / HDR; external
   displays vary. Default to sRGB and let users opt into wider gamut per
   display.
5. **Distribution.** Binary release on GitHub releases, Homebrew tap, or
   both? Homebrew tap is the friendlier UX but requires a `Cask` formula
   and a hosted release artifact. Recommend GitHub release + Homebrew tap
   in a follow-up.

## What this project does *not* try to do

- It is not a wallpaper *engine* replacement. It paints static images (or
  static GIFs, optionally) into windows. No videos, no shaders, no live
  data. Übersicht is the right tool for those.
- It does not interact with the macOS wallpaper system at all. The MDM
  wallpaper continues to render underneath; if our overlay crashes, the
  user's screen falls back to the corporate default (graceful degradation).
- It does not bypass any security boundaries. Everything it does is
  available to any unprivileged user-space process via public AppKit APIs.

## Estimated effort

Phase 1: 1–2 days for a careful implementation with manual hot-plug testing.
Phase 2: 0.5 day on top of Phase 1.
Phase 3: 1 day, mostly because edge cases around Space identity require
patient testing.
Polish, docs, packaging: another 0.5–1 day.

Total: 3–5 focused days for a v1.0 ready to share.
