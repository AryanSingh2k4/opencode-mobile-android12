# Android 12 port of OpenCode Mobile v0.9.20

Based on upstream tag `android/v0.9.20` (commit `c0e28951`, version code `2110`). The **OpenCode M31** debug APK uses `ai.opencode.mobilecode.debug0920`. It installs beside v0.9.2 and the older debug build. Pair it separately. Existing local app data stays in the previous app.

GitHub-hosted runners generate temporary debug signing keys. An in-place update requires the same signing key and package ID. Use a persistent private signing key for future builds intended for in-place upgrades.

This fork lowers the Android app's `minSdk` from 33 to 31 (Android 12 and 12L), so it installs on API 31 and 32 devices. The Samsung M31 build packages only `arm64-v8a`.

## What changed

This port also includes the upstream [approval fix #520](https://github.com/anomalyco/opencode-mobile/pull/520). Required permissions remain manual when Auto-Accept is on. A failed automatic reply returns to the request dock.

| Area | Android 13+ | Android 12 |
|---|---|---|
| `minSdk` (`OpenCodePlugins.kt`) | 33 | 31 |
| AGSL shader visuals (voice orbs, connection scope, onboarding field, Catch Up field, reveal glow) | drawn | skipped (`AgslSupport.isAvailable`) |
| Activity, goal, side question and shell icons | animated shader dots | still Canvas dots, no animation-driven shell queries |
| Notifications turned off | permission dialog or Settings | Settings directly |
| In-app Back handling for overlays | `OnBackInvokedDispatcher` | `OnBackPressedDispatcher` (`ActivityBack`) |
| Touch vibration attributes | `VibrationAttributes` | the vibrator's defaults (`TouchVibration`) |
| Per-app language | `LocaleManager` | follows the system language |
| Dictation language packs | on-device model install | system recognizer owns the microphone for text dictation in the current language |
| Photo attachments | system photo picker | open media documents on devices without the backported photo picker |
| Reverse geocoding | `GeocodeListener` | interruptible `getFromLocation` on IO with a 10-second deadline |
| `readNBytes`, `URLEncoder/URLDecoder(Charset)` | used | replaced with API 1 equivalents |

## Checks

`.github/workflows/android12-build.yml` builds and verifies universal and M31 debug APKs, then runs `lintDebug` and the unit tests. Robolectric runs notification and activity glyph regression tests on API 31. The workflow uses Google’s Maven Central mirror to avoid throttling on hosted runners.
It's the only workflow meant to run in this fork; upstream's `ci.yml` needs a Blacksmith runner.

## Not verified

The v0.9.20-based APK still needs a physical-device test. The earlier pre-v0.9.0 M31 APK was tested by the user, who reported that the app launches and most main features work, but performance is slow. This rebuild may behave differently. Sending voice as audio still uses the microphone recording path and depends on recognizer support for audio input. Voice calls, push notifications, and less-used paths have not been exhaustively verified.

## Optimized M31 build

OpenCode M31 Fast uses a separate application ID, `ai.opencode.mobilecode.m31fast`, to keep the debug installation intact. Pair it separately. It uses release optimizations, R8 resource shrinking and the runner's temporary debug key. For repeat upgrades, sign with a persistent private key. Build from android with `./gradlew :app:assembleM31 -Popencode.samsungM31Arm64Only=true`.

Appearance → Reduce motion follows the app's existing reduced-motion paths. System animation removal continues to take priority. The agent preview and diagram caches are limited to one eighth and one sixteenth of the app heap respectively, with a 4 MiB floor each and ceilings of 48 and 24 MiB. Visible previews can remain pinned. The additional baseline profile rules are hand-authored. Measure startup, long transcript scrolling and typing while streaming on a physical M31 before making speed claims.
