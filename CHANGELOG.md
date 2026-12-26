# Changelog

All notable changes to StackPin releases are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.0] - 2026-12-26

### Added
- **51 Native Interface Languages:** Full built-in localization across 51 locales (all 50 Apple catalog languages plus Burmese, including right-to-left Arabic, Hebrew, and Urdu), selectable in **Settings → General → Interface Language** or matching macOS system language.
- **Keep Active (UI + Command Line):** Keep background apps, browser tabs, or cloud VM windows awake without disabling macOS sleep globally via `Ctrl+Option+K`, Settings, or `/Applications/StackPin.app/Contents/MacOS/StackPin keep-active start|status|stop|pause|resume|pulse|windows` with Brief Focus Pulse and Background Direct modes, idle gates (`--min-idle` up to 30 min), and automatic time limits (`--ttl`, default 8 h, up to 7 d).
- **Labeled Hover Toolbar & Non-Alert Overlay Roles:** Added clear labels to the pinned portal hover toolbar (`PiP`, `Fade`, `Ghost`, `Active`, `Unpin`, `More`) with responsive breakpoints, and assigned non-alert Accessibility subroles (`AXFloatingWindow` / `AXUnknown`) to overlay windows so screen readers and UI automation don't treat portals as system alerts.
- **51-Locale Storefront:** Expanded `smolkapps.com/stackpin/` to 51 localized editions with matching localized `llms.txt` documentation and refreshed v1.5.0 screenshots.

### Changed
- **Universal Release Artifact (`2.3 MB`):** `StackPin-1.5.0-Universal.dmg` (`2,365,656` bytes, `arm64` + `x86_64`, macOS 12.3+, Apple Developer ID signed & double-notarized, `SHA-256: fc9c77da93142fdc6f41bb83250acdc35c01d208e756d553df8742472763144c`).

## [1.2.0] - 2026-12-17

### Added
- **Dormant Zero-Wakeup Idle Mode:** Detaches all `NSWorkspace`, `AXObserver`, `CGEventTap`, `SCStream`, and SwiftUI `NSHostingView` / `AttributeGraph` graphs when no windows are pinned (`9.49 MB` dormant physical footprint, `2.93 MB` heap, `0.0%` CPU and `51.7x` fewer Mach IPCs across app switches).
- **3-Tier `ScreenCaptureKit` Capture Lifecycle:** Transitions seamlessly between native 60–120 Hz interactive rendering, 1 FPS zero-wakeup Warm Standby while typing in a focused pinned window (`<16 ms` instant blur restore), and `0 MB` VRAM Deep Suspend when minimized, hidden (`⌘H`), in fullscreen, off-Space, or occluded for `>5 s`.
- **Zero-Copy `IOSurface` Previews & Pure-AppKit Lazy Hover Toolbar:** Binds live GPU `IOSurface` textures directly to Popover and HUD preview layers without `CIContext` readbacks, and builds a pure-AppKit hover toolbar lazily on first hover with compact `<276 pt` layout, `#rank` drag handle, right/middle click and PiP coordinate remapping, and native `NSEvent.cgEvent` scroll forwarding.
- **Modal-Safe Levels & Disjoint Cutout Masking:** Uses modal-safe window levels (`7..3`, strictly below macOS modal panels and alerts) with unlimited-tier relative Z-ordering and pairwise-disjoint `DisjointRectDecomposer` strip cutouts so overlapping active windows and attached Save/Open sheets never invert or get buried.
- **Native Launch at Login & Full HUD Keyboard Control:** Wired `SMAppService.mainApp` Launch at Login, drag-and-drop tier reordering, full HUD keyboard shortcuts (`↑/↓`, `⌥↑/⌥↓`, `⏎`, `⌘G`, `⌘M`, `⌫`, `Esc`), and reserved system shortcut protection.

### Changed
- **48% Smaller Notarized Universal DMG (`1.5 MB`):** Stripped dead symbols (`6.4 MB -> 2.8 MB` Universal `arm64 + x86_64` Mach-O), optimized icon and installer assets, and switched to ULMO LZMA compression (`StackPin-1.2.0-Universal.dmg`: `1,589,470` bytes, `SHA-256: 7245ca0df7668542a66797d7e188e5ec7ff537849f070bcf28dc663873a631c4`).
- **Reliability & Lifecycle Hardening:** Fixed single-Space (`allSpaces == false`) off-Space visibility preservation, isolated active-device license revocation alerts, eliminated UI hosting memory retention when closing Popover/HUD/Settings, and hardened destroyed-window pruning.

## [1.1.0] - 2026-12-15

### Added
- **Apple Liquid Glass & Classic Frosted Themes:** Native `NSGlassEffectView` / `.glassEffect()` chrome on macOS 26/27, Fresnel specular Liquid Glass fallback on macOS `12.3–25` (respecting Increase Contrast), and an instant switcher to Classic Frosted in **Settings**.
- **macOS 12.3+ Universal Support:** Lowered minimum deployment target from macOS 13.0 to `macOS 12.3` Monterey across both `arm64` and `x86_64` Universal slices while preserving macOS 26/27 SDK behaviors.
- **WCAG-AA Light-Mode Accents:** Added accessible high-contrast tier badges (`#0369A1`, `#B45309`, `#047857`, `#475569`) for Light Mode HUD, popover, and toolbar labels.

### Changed
- **3x–49.8x Engine & WindowServer Speedups:**
  - Replaced linear scans in `HierarchyEngine` with `O(1)` window-ID indexing, zero-allocation single-cutout storage, and a fast `RenderPlanDiff` path (**3.05x** faster on 8-pinned stacks).
  - Added bundle-indexed lookup and bounded negative-cached regex compilation in `AutoPinStore` (**5.58x** warm / **12.8x** cold).
  - Replaced double `optionAll` WindowServer scans with `.optionOnScreenOnly` discovery plus targeted `CGWindowListCreateDescriptionFromArray` pinned lookups (**49.8x** faster targeted sync; **14.1x** faster refresh discovery).
  - Coalesced Accessibility notifications over an `8 ms` window, synchronized `StreamSlot` frame delivery with zero-backpressure coalescing, and throttled GPU-backed `CIContext` thumbnail snapshots.
- **Hardening & Reliability Fixes:** Eliminated post-unpin `StreamSlot` frame leaks, hardened click-replay verification with target bounds and blocker polling (`250 ms`), fixed Dark Mode Settings sidebar contrast, preserved manually unpinned/offscreen windows across fast refreshes, and guaranteed deterministic plan-diff removal order.

## [1.0.0] - 2026-12-14

### Added
- **Initial Universal Release (`org.smolkin.stackpin`):** Apple Developer ID signed (`4R42A425CK`) and double-notarized Universal `.app` and `.dmg` (`arm64` + `x86_64`).
- **Zero-SIP `ScreenCaptureKit` Hardware Portals:** Multi-tier Z-order hierarchy (`#1 > #2 > #3 > Normal`) with even-odd `CAShapeLayer` occlusion cutouts, `<8 ms` focus handoff, Ghost click-through (`Ctrl+Option+G`), compact PiP (`Ctrl+Option+M`), Quick Hierarchy HUD (`Ctrl+Option+H`), Auto-Pin rules, and Workspace Profiles.
- **Free Tier & $10 Pro Lifetime:** Free single-window tier (including Ghost click-through, compact PiP, Quick Hierarchy HUD, and Spaces pinning) plus `$10` one-time Stripe Checkout issuing hardware-bound Ed25519 certificates (`license.json`, up to 5 personal Macs) and consent-gated update/revocation checks.
- **Distribution:** 14-locale storefront at `smolkapps.com/stackpin/` and Homebrew cask `smolkapps/tap/stackpin`.
