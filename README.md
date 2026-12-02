[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-lightgrey)](https://github.com/38decibel/Solar-Mask-Generator)
[![No install](https://img.shields.io/badge/No%20install-Single%20HTML%20file-orange)](index.html)

# Solar Mask Generator

**Solar Mask Generator** is a zero-install web app for surveying the solar horizon mask of any location. Point your phone at each obstacle around you, tap to record — export a clean CSV file ready for [Solar Mask](https://github.com/38decibel/solar-mask) or any PV simulation software.

No account. No server. No app store. One HTML file.

![Visual](screenshot.jpg)

## Why

Tools like [Azimutis](https://play.google.com/store/apps/details?id=com.azimutis) are great but limit free measurements. Other options require dedicated hardware or desktop software.

Solar Mask Generator is a free, open-source alternative that runs directly in your browser using your phone's camera, compass, and gyroscope.

## Features

- 📷 **Live camera viewfinder** with crosshair reticle and corner brackets
- 🧭 **Real-time compass** — animated rose with needle, updates live
- 📐 **Azimuth & elevation readout** — displayed to 0.1° (not a guarantee of accuracy)
- 💾 **Steady capture** — uses a recent stable reading from before the tap, or waits up to 750 ms for stability
- 📈 **Camera horizon overlay** — projects recorded points and nearby segments onto the live camera view, with adjustable field of view
- 📋 **Points review** — undo the latest point or delete individual points before export
- 📥 **CSV export** — copy or download points sorted by azimuth, compatible with Solar Mask and PVGIS
- 🌐 **English and French** — follows the browser language when supported, otherwise defaults to English
- 🌗 **Dark tactical UI** — designed for outdoor use in bright sunlight
- 📦 **Single HTML file** — no dependencies, no install, works offline

## Usage

### 1 — Open the app
Go to [Solar Mask Generator](https://38decibel.github.io/Solar-Mask-Generator/) with your smartphone (Android or iOS).

Choose **English** or **Français** from the language selector. The initial language follows your browser if it is English or French; otherwise it is English. The selection applies for the current page session.

> You can also add it to your home screen for a full-screen, app-like experience:
> - **Android**: Chrome → ⋮ → *Add to Home Screen*
> - **iOS**: Safari → Share → *Add to Home Screen*

### 2 — Grant permissions

Tap **Start**. The app will request:
- **Camera** — for the live viewfinder
- **Motion & Orientation** — for azimuth, elevation and motion detection (iOS 13+ requires explicit permission)

### 3 — Survey the horizon

Stay at your measurement point (pool edge, terrace, rooftop…) and turn to survey the horizon:

1. Aim the crosshair at the top of each obstacle on the skyline
2. Hold still until the status says **Steady — ready to record**
3. Tap **Record** — the app uses a stable reading from 100–400 ms before the touch to avoid tap-induced movement. If none is available, keep aiming at the target: it waits up to 750 ms for a fresh stable reading. Record is disabled while waiting. A flash confirms a successful capture; a timeout records nothing.
4. Repeat every 10–15° around the full 360°, adding more points where the horizon is complex

> **Tip:** Hold the phone as you would to take a photo. The elevation is 0° when the rear camera points horizontally; positive values mean the obstacle is above the horizon. If rotation-rate data is unavailable or its permission is denied, the status says **orientation only** and stability is assessed from orientation readings alone.

Green dots and lines show your recorded horizon directly over the live camera view as you turn and tilt the phone. Only points at most 30° apart are connected, including across north. **Undo** removes the most recently captured point.

Use **Camera horizontal FOV** to align recorded points with visible landmarks away from the crosshair. This is the horizontal field of view of the full camera image before the preview is cropped to fill the screen. The starting value is 65°; browsers generally do not expose the real camera field of view. Adjust until the spacing matches. FOV affects only the overlay, not captured angles or CSV data. Retune after changing cameras or orientation if necessary.

The overlay is approximate: compass error, sensor latency, lens distortion and camera/sensor alignment can still cause drift. Stay at the same measurement position. When camera or orientation data is unavailable or stale, the overlay is hidden rather than left at an incorrect position.

### 4 — Export

Tap **CSV** to review your points (sorted by azimuth). Delete any outliers, then tap **Copy CSV** to paste the data into Solar Mask, or **⬇ Download CSV** to save the file. If clipboard access is unavailable, select and copy the displayed CSV text manually.

## Output Format

The exported CSV is directly compatible with [Solar Mask](https://github.com/38decibel/Solar-Mask), [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/tools.html), and PVsyst:

```csv
azimuth,elevation
0.0,3.2
15.0,4.8
45.0,12.5
90.0,22.1
135.0,28.4
180.0,18.0
...
350.0,3.5
```

- **azimuth**: compass direction in degrees (0 = North, 90 = East, 180 = South, 270 = West)
- **elevation**: angle above horizontal in degrees

## Compatibility

| Platform | Browser | Camera | Compass | Notes |
|----------|---------|--------|---------|-------|
| Android | Chrome | ✅ | ✅ | No permission prompt needed |
| iOS 13+ | Safari | ✅ | ✅ | Tap *Start* to grant orientation permission |
| iOS 13+ | Chrome | ✅ | ⚠️ | Orientation may be limited in Chrome on iOS |
| Desktop | Any | ✅ | ❌ | Capture requires an absolute heading and a live camera |

> For best results, use **Chrome on Android** or **Safari on iOS**.

## Tips for Accurate Measurements

- **Calibrate your compass** before starting: wave your phone in a figure-8 pattern a few times to reduce magnetic interference
- **Keep away from metal structures** (fences, railings) when taking readings — they distort the compass
- **Stand exactly at the point you want to measure** — a few metres make a difference for nearby obstacles
- **Aim for the top edge** of each obstacle, not its middle
- **Take more points** in the south quadrant (around 180°) — that's where the sun spends most of its time and where accuracy matters most
- If an obstacle spans a wide azimuth range, capture both its left edge, top, and right edge

## Integration with Solar Mask

In Home Assistant, add the Solar Mask integration and paste the copied CSV into its horizon data field. You can also reconfigure an existing UI-configured zone to replace its data.

Alternatively, for legacy YAML configuration, place the downloaded CSV file in `/config/solar_masks/` and reference it in your `configuration.yaml`:

```yaml
solar_mask:
  - name: pool
    mask_file: /config/solar_masks/pool.csv
```

For YAML configuration, the Solar Mask integration picks up the file on the next restart and creates the entities for that zone.

For a visual confirmation, the [Solar Mask Card](https://github.com/38decibel/Solar-Mask-Card) will display your measured horizon overlaid with the sun's trajectories.

## Technical Notes

The app uses three standard browser APIs:

- **`getUserMedia`** — camera access (rear-facing, highest available resolution)
- **`DeviceOrientationEvent`** — compass heading and tilt angle
  - iOS: uses `webkitCompassHeading` and orientation angles
  - Android: calculates the rear camera direction from the full absolute orientation
  - Recent readings must be fresh and stable before capture; relative-only orientation is not accepted
- **`DeviceMotionEvent`** — when available and permitted, rotation rate also prevents capture while the phone is moving
- **`Blob` + `URL.createObjectURL`** — client-side CSV download, no server involved

All data stays on your device. Nothing is sent anywhere.

## Limitations

- Compass accuracy depends on your device hardware and local magnetic environment; a stable reading can still be inaccurate.
- The app does not correct for magnetic declination. North reference and accuracy depend on the device and browser; Apple's `webkitCompassHeading` is documented relative to magnetic north.
- Camera and orientation access generally require HTTPS and browser permissions. If either the camera or an absolute heading is unavailable, capture is disabled and the app offers a retry.
- The rear camera is assumed to align with the back of the device. Lens alignment and sensor calibration can introduce systematic errors. Near-vertical camera directions do not have a reliable azimuth and cannot be captured.
- Points are kept only in the current page; export them before closing or refreshing it.

## Related Projects

| Project | Description |
|---------|-------------|
| [Solar Mask](https://github.com/38decibel/Solar-Mask) | Home Assistant integration — computes sun visibility per zone from a horizon mask |
| [Solar Mask Card](https://github.com/38decibel/solar-Mask-Card) | Lovelace card — visualises sun paths over the horizon mask |

## License

MIT License — see [LICENSE](LICENSE) for details.
