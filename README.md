<h1 align="center">ClipFlow Has Moved to KAGE Studio</h1>

<p align="center">
  <strong>Notice of Rebranding &amp; Repository Migration</strong>
</p>

> [!IMPORTANT]
> **ClipFlow** has been officially rebranded, redesigned, and migrated to **[KAGE (`KAGE Studio`)](https://github.com/drexjgobgt/KAGE)**.
> New releases, bug fixes, UI updates, and issues are now maintained in the new repository:
>
> **https://github.com/drexjgobgt/KAGE**

---

## Why the Move?

All active development from `ClipFlow-Dev` has transitioned into **KAGE Studio (`v2.0.0`)** with major architectural upgrades:

- **Direct MP4 Screen Recording (`Alt + R`)**: Stream continuous MP4 recordings directly to disk (0 MB replay ring overhead when disarmed) or share the GPU encoder while Replay Buffer (`Alt + C`) is armed.
- **KAGE Studio UI Overhaul**: Warm obsidian editorial-tactical interface designed in FigCraft with bundled `Instrument Serif` typography, modular 5-tab layout (`Studio`, `Library`, `Profiles`, `Telemetry`, `Settings`), and updated lossless keyframe Trimmer.
- **COM / Media Foundation Leak & DXGI Contract Fixes**: Resolved Issue #1 (`ProcessOutput` `IMFSample`/`IMFCollection` releases), fixed DXGI `AcquireNextFrame` timeout/release handling, eliminated `MFTEnumEx` activation leaks, and improved non-blocking MFT event draining.
- **Lightweight RAM & 100% Offline Footprint**: Automatic Windows working-set trimming when hidden to system tray, disk-cached JPEG thumbnails (`%APPDATA%\KAGE\thumbs\`), bounded audio/ring allocations, and zero background network or updater requests.

---

## Where to Go Now

- **Latest Source & Releases**: https://github.com/drexjgobgt/KAGE
- **Report Issues & Feature Requests**: https://github.com/drexjgobgt/KAGE/issues

This `ClipFlow-Dev` repository remains archived/superseded for historical reference.
