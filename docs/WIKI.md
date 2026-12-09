# LG Smart Touch Enabler

LG Smart Touch Enabler is a userspace macOS driver and menu-bar app that turns the touchscreen on the LG 31.5-inch 4K Smart Monitor Swing into a practical touch surface.

## What it does

- Converts taps, drags, holds, scrolling, pinch, and multi-finger swipes into macOS input.
- Provides configurable keyboard shortcuts for 3-, 4-, and 5-finger gestures.
- Supports optional native pinch, rotate, Spaces, and Mission Control gestures.
- Tracks up to 10 simultaneous contacts.
- Includes calibration for offset, scale, skew, mirroring, and rotation.
- Provides touch helpers for text selection, window snapping, resizing, and title-bar dragging.
- Ships as both a menu-bar settings app and a headless `touchd` daemon.

## Current status

Single-touch input and two-finger scrolling are confirmed on hardware. The remaining multi-finger gestures, native gestures, calibration UI, and Accessibility-based window helpers still need verification on the real monitor. DDC/CI input switching is currently unverified on the test Mac.

## Requirements

- macOS 13 or later
- Swift 5.9 or newer
- LG monitor touch digitizer: VID `0x284B`, PID `0x8300`
- Accessibility and Input Monitoring permissions

## Install and run

Build the menu-bar app:

```bash
./scripts/build-app.sh
cp -R "build/LG Smart Touch Enabler.app" /Applications/
open "/Applications/LG Smart Touch Enabler.app"
```

Then open Settings and grant Accessibility and Input Monitoring. For stable permissions across rebuilds, create the local signing identity once:

```bash
./scripts/setup-signing.sh
```

For a headless install:

```bash
./scripts/install-launchagent.sh install
```

Run only the app or the daemon at a time; both inject events.

## Configuration

The app and daemon share:

```text
~/Library/Application Support/touchd/config.json
```

The file is live-reloaded. Missing keys use defaults. If the JSON is corrupt, it is moved to `config.json.bad` and defaults are restored.

Useful commands:

```bash
touchd status
touchd config path
touchd config print
touchd config reset
touchd dump
```

## Gesture model

| Input | Default behavior |
|---|---|
| One-finger tap / drag / hold | Click / drag / right-click |
| Two-finger drag | Natural scrolling with momentum |
| Two-finger tap | Right-click |
| Two-finger pinch | Zoom shortcut, or native zoom when enabled |
| Three or more fingers | Spaces, Mission Control, App Exposé, or custom shortcuts |
| Four-finger pinch | Launchpad / Show Desktop shortcuts |
| One-finger title-bar drag | Window snap, tile, or maximize |

All bindings can be recorded, selected from presets, or disabled in Settings → Gestures.

## Troubleshooting

### Touch does nothing

Run `touchd status` and confirm both Accessibility and Input Monitoring are granted to the exact app or executable being used.

### Permissions disappear after rebuilding

Ad-hoc signatures change between builds. Run `./scripts/setup-signing.sh`, rebuild, and grant permissions to the stable signed build.

### Touch is offset or rotated

Choose the target display and rotation in Settings → General. If the offset is not uniform, run **Calibrate…** and touch all five targets with one finger.

### Mission Control shortcuts do nothing

Enable the corresponding shortcuts in System Settings → Keyboard → Keyboard Shortcuts → Mission Control.

## Adding another touchscreen

See [Adding another touchscreen](ADDING_SCREENS.md) for VID/PID discovery, HID protocol checks, display mapping, tuning, and contribution guidance.

## Development

The gesture engine is isolated behind `EventSink` and injected clock/scheduler interfaces, which keeps most behavior hardware-independent and testable.

```bash
swift build
./scripts/test.sh
```

Relevant source areas:

- `Sources/TouchCore/` — HID parsing, calibration, gesture recognition, event injection, configuration
- `Sources/touchd/` — CLI daemon
- `Sources/TouchdApp/` — SwiftUI settings app
- `Tests/TouchCoreTests/` — gesture and configuration tests

## Limitations and safety

The digitizer reports tip switch, contact ID, and X/Y only. It does not provide pressure or contact size, so pressure sensitivity and palm rejection are not available. Native gestures use undocumented event fields and should be treated as experimental.

## License

MIT
