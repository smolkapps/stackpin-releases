# Changelog

All notable changes to StackPin releases are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
