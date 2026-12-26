# StackPin Releases & Issue Tracker

[![Website](https://img.shields.io/badge/Website-smolkapps.com%2Fstackpin-0369a1)](https://smolkapps.com/stackpin/)
[![Latest Release](https://img.shields.io/github/v/release/smolkapps/stackpin-releases)](https://github.com/smolkapps/stackpin-releases/releases)

Official binary releases, SHA-256 verification manifests, changelogs, and public issue tracker for **StackPin** (`© 2026 Smolk Apps`), a native macOS window Z-order hierarchy and always-on-top manager built in Swift, AppKit, and `ScreenCaptureKit`.

Keep reference windows like Terminal, Safari, notes, or companion utilities ranked in an explicit `#1 > #2 > #3 > Normal` stack above full-width editors and IDEs without disabling macOS System Integrity Protection (SIP).

- **Website & Pricing:** [smolkapps.com/stackpin](https://smolkapps.com/stackpin/)
- **Setup & Support:** [smolkapps.com/stackpin/support](https://smolkapps.com/stackpin/support/)
- **Privacy Policy:** [smolkapps.com/stackpin/privacy](https://smolkapps.com/stackpin/privacy/)
- **Lost License Key Recovery:** [smolkapps.com/stackpin/recover](https://smolkapps.com/stackpin/recover/)

## Highlights

- **Zero-SIP GPU Portals (`ScreenCaptureKit` + `IOSurface`):** Streams GPU-backed window textures directly into borderless, non-activating floating `NSPanel` tiers ranked by priority (`#1 > #2 > #3`) without modifying system security settings.
- **Exact Occlusion Cutouts:** Deterministic `CAShapeLayer` even-odd cutout masking keeps higher-priority portals crisp over lower-priority ones without bleed-through while lower portals still float above normal windows.
- **Apple Liquid Glass & Classic Frosted UI:** Uses native `NSGlassEffectView` / `.glassEffect()` on macOS 26/27 with a Fresnel specular fallback on macOS `12.3–25` (respecting Increase Contrast), WCAG-AA light-mode tier accents, and one-click switching to Classic Frosted.
- **Event-Driven Coordination:** Zero steady-state polling — powered by `NSWorkspace`, per-PID `AXObserver`, and passive `CGEventTap` for `<8 ms` focus sync and click-to-interact handoff.
- **Keep Active (UI + Command Line):** Keep background apps, browser tabs, or cloud VM windows awake without disabling macOS sleep globally (`Ctrl+Option+K` or `/Applications/StackPin.app/Contents/MacOS/StackPin keep-active start|status|stop|pause|resume|pulse|windows`), with idle gates up to 30 min and automatic time limits.
- **51 Native Interface Languages:** Full built-in localization across 51 locales (including right-to-left Arabic, Hebrew, and Urdu), selectable in **Settings → General → Interface Language** or matching macOS system language.
- **Ghost Click-Through & Compact PiP:** Toggle click-through fade (`Ctrl+Option+G`), collapse portals into compact PiP thumbnails (`Ctrl+Option+M`), use the labeled hover toolbar, or manage stacks from the Quick Hierarchy HUD (`Ctrl+Option+H`).
- **Simple Pricing:** Free 1-window tier forever (including Keep Active UI + CLI, Ghost click-through, compact PiP, Quick Hierarchy HUD, Spaces pinning, and 51 interface languages). **$10 one-time Pro Lifetime** unlocks unlimited ranked tiers, Auto-Pin rules, and workspace profiles on up to **5 personal Macs** via offline Ed25519 certificates (`license.json`) and a 30-day money-back guarantee.

## Install & Downloads

### macOS via Homebrew

```bash
brew install --cask smolkapps/tap/stackpin
```

### Direct Downloads (`v1.5.0`)

Grab signed binaries from the [Releases](https://github.com/smolkapps/stackpin-releases/releases) page or [smolkapps.com/stackpin](https://smolkapps.com/stackpin/):

| Platform | Artifact | Size | Notes |
| --- | --- | --- | --- |
| **macOS 12.3+** (Apple Silicon `arm64` & Intel `x86_64`) | `StackPin-1.5.0-Universal.dmg` | `2,365,656` bytes (`2.3 MB`) | Self-contained Universal binary (no extra runtime downloads); Apple Developer ID signed & double-notarized (`SHA-256: fc9c77da93142fdc6f41bb83250acdc35c01d208e756d553df8742472763144c`) |

### Verify Checksums

```bash
shasum -a 256 -c SHA256SUMS.txt
```

### macOS Gatekeeper Verification

Official `StackPin-1.5.0-Universal.dmg` and `StackPin.app` releases are signed with our Apple Developer ID certificate (`4R42A425CK`) with Hardened Runtime, notarized by Apple, and stapled, so Gatekeeper opens them directly:

```bash
spctl -a -vvv -t open --context context:primary-signature StackPin-1.5.0-Universal.dmg
xcrun stapler validate StackPin-1.5.0-Universal.dmg
```

## Permissions

On first launch, grant two macOS permissions under **System Settings → Privacy & Security**:
1. **Screen Recording** — allows `ScreenCaptureKit` to stream live on-device `IOSurface` textures for pinned portals (nothing leaves your Mac).
2. **Accessibility** — enables `<8 ms` focus-change detection, window frame tracking, and click/scroll handoff into pinned windows.

## Reporting Bugs & Feature Requests

Please use our [Issue Templates](https://github.com/smolkapps/stackpin-releases/issues/new/choose) and include your macOS version, architecture (`arm64` or `x86_64`), StackPin version, permission status, and non-sensitive reproduction steps.
