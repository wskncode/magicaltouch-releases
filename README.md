# Magical Touch for macOS (Official Releases & Sparkle Feed)

Silent tap-to-click, 2-finger right-click, 3-finger middle-click, 3-finger drag, and window swipes for Apple Magic Mouse (`macOS 12+`, Apple Silicon).

## Download & Year-End Pro Offer ($3.00, 70% Off)

- **Download Free DMG (v1.4.2, Build 112):** [MagicalTouch-1.4.2-b112.dmg](https://github.com/wskncode/magicaltouch-releases/releases/download/v1.4.2-b112/MagicalTouch-1.4.2-b112.dmg) (`3,382,124` bytes)
  - SHA-256: `2141001adb9edd18955bace630766a99f53f3f5cfda327c1f5c922bafdb23300`
- **Official Website & Video Tour:** [wskncode.github.io/magicaltouch](https://wskncode.github.io/magicaltouch/?utm_source=github&utm_medium=readme&utm_campaign=yearend)
- **Year-End Pro Upgrade ($3.00 with code `YEAREND`):** [Get Pro for $3.00 on Gumroad](https://wskncode.gumroad.com/l/magicaltouch/YEAREND?wanted=true&utm_source=github&utm_medium=readme&utm_campaign=yearend) (70% off `$10` regular price through **Dec 31, 2026 PST**, one-time purchase, no subscription, 14-day money-back guarantee)

## Free Forever vs. Pro (14-Day Full Trial)

- **Free Forever (no card required):**
  - Silent 1-finger tap-to-click
  - 2-finger tap for right-click
  - 3-finger tap for middle-click
  - Sensitivity and timing sliders, adjustable active surface boundaries, menu bar and login toggles
- **Pro (14-day full free trial built in, then `$3.00` with `YEAREND` through Dec 31, 2026 PST):**
  - 3-finger drag (trackpad-style dragging and text selection)
  - CAD / 3D orbit via middle-drag (Blender, Maya, Unity)
  - 3-finger window swipes (up/down) with 8 actions + modifier-key secondary actions
  - Pinch to zoom and 2-finger rotate

## First Launch (Gatekeeper: Open Anyway)

Because Magical Touch is distributed directly outside the Mac App Store, macOS asks you to allow it once on first open:

1. Drag `MagicalTouch.app` into `/Applications` and double-click it.
2. When macOS shows the security prompt, click **Done** (or **Cancel**).
3. Open **System Settings > Privacy & Security**, scroll to **Security**, and click **Open Anyway** ([Apple Support guide](https://support.apple.com/en-us/102445)).
4. Enter your Mac password and click **Open**.
5. Grant **Accessibility** permission when prompted so gestures can work across apps.

## Sparkle Auto-Update Feed & Verification

- `appcast.xml` and `updates/` host the signed EdDSA Sparkle payloads for in-app updates.
- Compare downloaded DMGs with:

```bash
shasum -a 256 ~/Downloads/MagicalTouch-1.4.2-b112.dmg
```

## Support & More wskncode Mac Apps

- **Support / 14-day refund requests:** `wskncode@gmail.com`
- **RuleKeys (any key -> Mac shortcuts, `$3.00 YEAREND` through Dec 31, 2026 PST):** [wskncode.github.io/rulekeys](https://wskncode.github.io/rulekeys/?utm_source=github&utm_medium=readme&utm_campaign=yearend)
- **All wskncode Apps:** [wskncode.github.io/magicaltouch/apps](https://wskncode.github.io/magicaltouch/apps/?utm_source=github&utm_medium=readme&utm_campaign=yearend)
