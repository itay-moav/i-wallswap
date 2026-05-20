# wallswap

Set a custom desktop wallpaper on macOS when your MDM profile enforces one for you.

## What this is

If your Mac is managed by an MDM (Jamf, Workspace ONE/AirWatch, Kandji, Mosyle, etc.) and your employer has pushed a config profile that locks your wallpaper, you've probably noticed that:

- System Settings → Wallpaper silently rejects changes.
- `osascript -e 'tell application "System Events" to tell every desktop to set picture to …'` returns success but does nothing.
- `NSWorkspace.shared.setDesktopImageURL(...)` also returns success and does nothing.
- Editing `~/Library/Application Support/com.apple.wallpaper/Store/Index.plist` by hand gets overridden on the next `WallpaperAgent` tick.

`wallswap` takes a different approach. It does **not** fight the policy or modify MDM state. It exploits the common MDM packaging mistake where the enforced wallpaper file is world-writable — so your user account can swap the *bytes* of the file the policy points at. The system keeps enforcing "the file at that path," and that file now happens to contain your image.

Result: your image appears on every display and in every Space, immediately.

## Does this work on my machine?

```
./bin/wallswap --check
```

This runs a non-destructive diagnostic. It passes only if:

1. `/Library/Managed Preferences/com.apple.desktop.plist` exists (i.e., your MDM is actually enforcing a wallpaper via `com.apple.desktop`).
2. That plist has an `override-picture-path` key.
3. The file at that path exists and is writable by your user without `sudo`.

If any of those fail, `wallswap` won't help on your machine. See [Alternatives](#alternatives) below.

## Prerequisites

- macOS. Tested on macOS 14 (Sonoma), 15 (Sequoia), and 26 (current-latest).
- Your MDM must enforce wallpaper via a `com.apple.desktop` config profile with `override-picture-path`.
- The enforced file must be world-writable. Many MDM deployments ship it this way; some don't. `--check` tells you which case you're in.
- Bash (ships with macOS).
- `sips` and `plutil` (both macOS builtins).

No admin rights, no MDM changes, no third-party dependencies.

## Install

```bash
git clone https://github.com/YOUR-ORG/wallswap.git
cd wallswap
./bin/wallswap --check
```

Optional — put `wallswap` on your `PATH`:

```bash
ln -s "$PWD/bin/wallswap" /usr/local/bin/wallswap
# or, if /usr/local/bin isn't in your PATH:
ln -s "$PWD/bin/wallswap" ~/bin/wallswap
```

## Usage

```bash
wallswap ~/Pictures/my-image.png    # set a custom wallpaper
wallswap --check                    # run the compatibility diagnostic
wallswap --target                   # print the MDM-enforced path
wallswap --restore                  # revert to the original MDM wallpaper
```

Supported input formats: anything `sips` reads (JPEG, PNG, HEIC, TIFF, BMP, etc.). The script converts to match the format the target path expects.

The first time you run `wallswap <image>`, it saves the original MDM wallpaper to `~/Library/Application Support/wallswap/`. `wallswap --restore` puts that back.

Override the backup location with `WALLSWAP_BACKUP_DIR=/some/path wallswap …`.

## Gallery and rotation

Drop images into `~/Pictures/wallswap/` (the default gallery) and `wallswap` can pick from them — once on demand, or on a schedule.

```bash
wallswap --gallery                  # set a random image from the gallery now
wallswap --gallery /some/dir        # set a random image from a specific folder
wallswap --rotate 1h                # install a LaunchAgent that rotates every hour
wallswap --rotate-status            # show whether rotation is installed
wallswap --rotate-stop              # uninstall the rotation LaunchAgent
```

`--rotate` accepts intervals like `30m`, `2h`, `1d`, or a bare number of seconds. Minimum 60s — `launchd` throttles below that.

The LaunchAgent it installs lives at `~/Library/LaunchAgents/com.wallswap.rotate.plist`. Its logs are at `~/Library/Logs/wallswap/rotate.{log,err}`. It runs once at load and then on every interval tick. It picks a random image from the gallery each time, so you may occasionally get the same image twice in a row — that's expected and won't affect anything.

Override the gallery directory with `WALLSWAP_GALLERY=/some/path wallswap --gallery` (or set it before `--rotate` to bake the path into the LaunchAgent).

> **Note:** rotation still produces the same image on every monitor at any given moment, because the underlying file-swap trick can only set one image system-wide. For different images per monitor or per Space, see [Alternatives](#alternatives).

## How it works (theory)

Modern macOS (Sonoma and later) drives wallpapers through a daemon called `WallpaperAgent`. The daemon reads `~/Library/Application Support/com.apple.wallpaper/Store/Index.plist` to figure out what to render on each display and each Space. When an MDM config profile with `override-picture-path` is installed, the daemon ignores most of that plist and always renders the file at the override path.

The old public APIs for setting wallpapers (`NSWorkspace.setDesktopImageURL`, AppleScript `set picture`) predate this daemon and still try to write to `Index.plist`. The daemon reads those writes, then overrides them. So they silently no-op under an enforced profile.

`wallswap` sidesteps all of that. It:

1. Reads `override-picture-path` out of the managed preferences plist to find the enforced file path.
2. Backs up the current contents of that file (once).
3. Converts your input image to the format the target path expects (via `sips`).
4. Overwrites the target file in place.
5. Kills `WallpaperAgent` so it reloads the image bytes from disk. (launchd auto-respawns it.)

No APIs are called, no policies are modified, no elevation is needed. The only "privilege" being used is the write permission the MDM itself granted to the file.

## Caveats

- **Same image on every monitor and every Space.** The MDM enforces a single path, so there's only one file to replace. For per-monitor or per-Space images, see [Alternatives](#alternatives).
- **MDM can re-deploy the file.** Config profiles deliver *paths*, not bytes — so profile refreshes won't undo your change. But if your MDM uses a software distribution mechanism (Jamf policy with a package, Munki, etc.) that redelivers the original file, your change will be reverted the next time that job runs. Just re-run `wallswap`.
- **Backups are per-machine.** If you want to preserve the ability to `--restore`, don't delete `~/Library/Application Support/wallswap/`.
- **Your MDM admin can tell.** If your IT team runs reports on file hashes in `/Library/Desktop Pictures/`, the swapped file will show up as modified. This tool does nothing to hide itself. Don't use it in environments where "not modifying corporate assets" is a policy you've agreed to follow.
- **Won't work if the file isn't writable.** Some MDMs lock it down. `--check` will tell you.

## Alternatives

If `wallswap --check` fails, or if you want per-monitor/per-Space wallpapers, consider:

- **[Übersicht](https://tracesof.net/uebersicht/)** — runs HTML widgets as desktop-level windows; since they're windows and not wallpapers, MDM can't block them.
- **[Plash](https://sindresorhus.com/plash)** — same trick: a desktop-level window per display, draws whatever you point it at.
- **Build your own** — a ~150-line Swift app that creates a borderless `NSWindow` per display at `CGWindowLevel.desktop`, assigned to the right `NSWindowCollectionBehavior`, can paint any image (or video, or web page) under the icons. Per-monitor and per-Space are trivial in that model.

## License

MIT. See [LICENSE](LICENSE).

## Contributing

PRs welcome. Particularly interested in:

- Reports of MDM configurations where `--check` fails but something close to this approach still works.
- Reports of MDM configurations that ship the target file non-writable — is there a common deployment that does this?
- Tests on older macOS (11–13) where the old `Index.plist` format may mean you don't even need this tool.
