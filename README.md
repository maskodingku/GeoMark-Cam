<div align="center">

# GeoMark Cam

**A modern Android camera app built with Jetpack Compose & Material 3 for real-time GPS-watermarked photography, field documentation, and site surveys.**

<p>
  <strong>🇬🇧 English</strong> | <a href="README.id.md">🇮🇩 Bahasa Indonesia</a>
</p>

<p>
  <a href="https://github.com/maskodingku/GeoMark-Cam/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/release-v1.5.0-10B981?style=flat-square" alt="Release v1.5.0"></a>
  <img src="https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 7.0+">
  <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-EF4444?style=flat-square" alt="All Rights Reserved">
  <img src="https://img.shields.io/badge/CameraX-1.4.2%20(16%20KB)-0F766E?style=flat-square" alt="CameraX 1.4.2 16 KB">
</p>

<p>
  <a href="https://github.com/maskodingku/GeoMark-Cam/releases/latest"><strong>⬇ Download APK</strong></a> ·
  <a href="https://github.com/maskodingku/GeoMark-Cam/wiki"><strong>📖 Documentation Wiki</strong></a> ·
  <a href="https://github.com/maskodingku/GeoMark-Cam/issues"><strong>🐞 Report Issue</strong></a>
</p>

</div>

---

> **Official Release & Documentation Hub.** The source code for GeoMark Cam is **private and proprietary** (not open source). Official unmodified APK builds are distributed exclusively through [GitHub Releases](https://github.com/maskodingku/GeoMark-Cam/releases). See [LICENSE](LICENSE) for details.

---

## ✨ Key Features

- **Real-Time Map & Location Watermark** — Live mini-map (Street, Satellite, Light, Dark), coordinates (Decimal, DMS, Labeled), reverse-geocoded address, altitude, GPS accuracy, compass bearing, speed, and barometric pressure.
- **Full Watermark Customization** — 4 template styles (`Classic GPS`, `Modern Card`, `Minimalist`, `Project Report`), top/bottom position, accent colors, opacity & scale sliders, custom brand text & logo, auto photo codes (`GM-0001`), and unlimited custom key-value fields.
- **Real-Time Camera Effects & 1:1 GPU Engine** — 12 color filter presets, 5 beauty presets, manual tone sliders (brightness, contrast, saturation, warmth, vignette), auto enhance, *press-and-hold to compare original*, GPU preview-match rendering (`Identik 1:1` at JPEG 100%), and streamlined **Gaya / Detail / Koreksi** tabs with squircle icons.
- **Global Quick Preset Dropdown (12 Camera + Effect Presets)** — Top-bar preset pill combining device auto-tuned camera/ISP profiles (`Rekomendasi HP`, `Instan`, `Kualitas Maksimal`) with curated effect presets across 4 groups (*Dasar*, *Survei & Outdoor*, *Portrait & Malam*, *Film & Estetik*) and unique icons.
- **Export & Import Presets (`.geomark`)** — Back up or share your complete watermark configuration, effects, camera settings, and logo (auto-resized to max `512px` transparent PNG) in a single dated ZIP archive with SHA-256 checksum, layered validation, and a per-section confirmation dialog (**Ignore** / **Cancel**).
- **Camera, Device Features & Output Quality Settings** — Gear button next to **Mark** with default camera lens (`Front`/`Back`), smart capture presets (`Max`, `Balanced`, `Fast & Saving`, `Light`, `Custom`), per-lens Camera2-detected resolution **dropdown** selector, dedicated **Device Features** tab (Camera2 Interop ISP controls, CameraX Extensions, Ultra HDR JPEG Gain Map with capability fallback), output format (`JPEG`/`WebP`/`PNG`), compression quality, max file size target (`≤ 1 MB` / `≤ 500 KB`), custom filename patterns, album subfolder, mirror selfie, save original (`_ORIG`), EXIF notes, shutter sound, haptic feedback, screen flash, and volume key shutter.
- **Enhanced GeoMark Gallery** — Multi-select share & delete (with Android 11+ MediaStore confirmation), filename/project search, sort (`Newest`/`Oldest`/`Name`), filters (`All`/`Watermark`/`Original` & date range `All`/`Today`/`7 Days`), Indonesian date grouping, grid column toggle (`2`/`3`/`4`), photo count & storage summary, `ORIG`/format corner badges, empty states with quick actions, and pull-to-refresh.
- **Modern & Smooth UI** — Dynamic Color (Android 12+), *Predictive Back*, *swipe-down to dismiss* panels, *double-tap zoom* in Photo Viewer, thumbnail `LruCache`, optimized bottom sheets, symmetrical 3-button camera bar, and responsive watermark insets across screen sizes.
- **EXIF Metadata Embedding** — Embeds location metadata directly into saved JPG files.
- **16 KB Page Size Ready** — All native `.so` libraries (CameraX `1.4.2`) are aligned to `16 KB` (`0x4000`).

---

## 📥 Download

Download the latest official APK from **[GitHub Releases](https://github.com/maskodingku/GeoMark-Cam/releases/tag/v1.5.0)**:

- `app-release-v1.5.0.apk`

---

## 📖 Documentation (Wiki)

Detailed user guides and preset specifications are available in the **[GeoMarkCam Wiki](https://github.com/maskodingku/GeoMark-Cam/wiki)**:

- **[User Guide](https://github.com/maskodingku/GeoMark-Cam/wiki/User-Guide)** — Camera controls, filters, watermark customization, settings, gallery & viewer.
- **[`.geomark` Preset Format](https://github.com/maskodingku/GeoMark-Cam/wiki/Preset-Format-Geomark)** — Archive layout, JSON schema, validation & security.
- **[FAQ & Troubleshooting](https://github.com/maskodingku/GeoMark-Cam/wiki/FAQ-and-Troubleshooting)** — Common questions & fixes.

---

## © License & Copyright

Copyright © 2026 **Abdi Syahputra Harahap (`maskodingku`)**. **All Rights Reserved.**
Redistribution, rebranding, decompilation, or publishing to any app store (including Google Play Store) without written permission is strictly prohibited. See [LICENSE](LICENSE).
