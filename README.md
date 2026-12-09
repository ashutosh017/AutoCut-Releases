# AutoCut

> A native macOS desktop video editor that automatically detects and trims silence with instant non-destructive preview and lossless hardware-accelerated export.

[**Download Latest Release (.dmg)**](https://github.com/ashutosh017/AutoCut-Releases/releases/latest)

---

## Features

- **Multi-Format Video Import**: Drag and drop or open `MP4`, `MOV`, `MKV`, `WebM`, and `M4V` files locally from Finder.
- **Instant Non-Destructive Preview**: Evaluates an in-memory Edit Decision List (EDL) directly against your source video with zero pre-rendering delay.
- **Automatic Silence Trimming**: Extracts a lightweight 16 kHz audio proxy locally on your Mac to isolate speech and remove dead air cleanly.
- **Interactive Waveform & Boundary Editing**: Color-coded Speech and Silence timeline with smooth zoom, scrubbing, and draggable interval boundary handles.
- **Precision Sensitivity Controls**: Fine-tune **Threshold** (`-55 dB` to `-15 dB`), **Min silence** (`0.10 s` to `2.00 s`), and **Speech padding** (`50 ms` to `500 ms`), automatically saved across launches.
- **Dual-Tier Lossless Export**:
  - **Visually Lossless (MP4)**: Hardware-accelerated macOS VideoToolbox H.264 / 10-bit HEVC constant-quality encoding (with software CRF 16 fallback), preserving source resolution, wide-gamut/HDR color metadata, and native VFR timestamps.
  - **ProRes 422 Master (MOV)**: 10-bit 4:2:2 Apple ProRes 422 with uncompressed lossless PCM audio preserving the source channel layout—ready for Final Cut Pro, Premiere Pro, and DaVinci Resolve.
- **100% Local Media Processing**: All video decoding, waveform analysis, preview playback, and exports run locally on your Mac.

---

## Installation & Requirements

### System Requirements
- **macOS 14.0 (Sonoma) or later** (Apple Silicon)
- **FFmpeg** installed locally for media analysis and export:
  ```bash
  brew install ffmpeg
  ```

### Install from `.dmg`
1. Download the latest `.dmg` from the [Releases](https://github.com/ashutosh017/AutoCut-Releases/releases/latest) page.
2. Open the `.dmg` file and drag **AutoCut** into your **Applications** folder.
3. On first launch, if macOS displays an unidentified developer or Gatekeeper warning, right-click **AutoCut.app** in Applications and click **Open**, or run:
   ```bash
   xattr -cr /Applications/AutoCut.app
   ```

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `⌘O` | Open a video file |
| `Space` | Play / Pause instant preview |
| `←` / `→` | Seek backward / forward by 1 second |
| `Shift + ←` / `Shift + →` | Jump to previous / next interval boundary |
| `⌘E` | Open Export dialog |
| `Esc` | Minimize active export or close dialog |

---

## Licensing

- **Free to try locally:** Importing videos, generating waveforms, adjusting silence sensitivity, and previewing trimmed playback are free.
- **Export license:** Exporting rendered videos requires a **$99 USD one-time lifetime license key** (includes up to **3 Mac activations**, transferable anytime by deactivating a Mac inside the app, and all future feature updates; requires an active internet connection for license verification).

---

## Support

- **Releases:** [github.com/ashutosh017/AutoCut-Releases](https://github.com/ashutosh017/AutoCut-Releases/releases)
- **Support Email:** support@autocut.app
