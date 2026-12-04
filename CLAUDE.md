# rn-strudel: notes for working on this repo

Read [README.md](README.md) and [docs/FINDINGS.md](docs/FINDINGS.md), and rn-web-audio-compat's docs/FINDINGS.md
before touching anything that runs on the audio thread.

- **Pending upgrade (noted 2026-11-30, not started):** this repo is still on react-native-audio-api 0.13.6 with the old
  native patch (`native/rnaa-0.13.6/`, applied by `scripts/apply-native.js`) and Expo SDK 57. rn-web-audio-compat has
  moved on: since rnaa 1.0 it has no patch and builds its kernels in its own native module on
  `<audioapi/compatibility/StableAPI.h>`. It is now on react-native-audio-api 1.0.2 (peer `^1.0.2`) with
  react-native-audio-worklets 0.1.0, and its example is on Expo SDK 58 (react-native 0.88.1, react-native-worklets
  0.13.0). Porting this repo means moving the `StrudelKernels` to that stable-API extension model (see
  rn-web-audio-compat's native/README.md and `common/cpp/rnwac/`), dropping the 0.13.6 patch and `apply-native.js`,
  then the Expo 58 bump. 1.0.2 fixes the event-queue exhaustion (rnaa #1487); `DelayNode.delayTime` still ignores
  connected signals (#1491, fix on upstream main, unreleased). Ardsley-Park-Sound-Walk no longer uses this library (it moved to
  Tone.js), so nothing downstream waits on this. Run `/upgrade-pinned-deps` here when starting.
- **License:** AGPL-3.0-or-later (ports superdough code). Anything generic (not derived from Strudel) belongs in the MIT
  sibling `rn-web-audio-compat` instead.
- **Processors:** `src/processors/*.ts` are ports of superdough's `worklets.mjs`, parity-tested against the real
  classes (`npm test`). They are the spec for the C++ kernels in `native/.../rnwac_ext/StrudelKernels.cpp`
  (`npm run parity`). `process()` must be self-contained with its own 'worklet' directive; grep a new processor for
  references to module-level bindings from inside `process()`: Jest can't catch that, only a device can.
- **Native files:** only ADD files under `rnwac_ext/` (ids 100-255); never edit files rn-web-audio-compat's patch
  touches. `scripts/apply-native.js` copies them after applying the compat patch.
- **Single source of truth:** `conformance/rows.ts` feeds COVERAGE.md (`npm run coverage`), the example app and the web
  demo.
- **Strudel's types:** `src/strudel.d.ts` is generated (`npm run gen-types`, scripts/gen-strudel-types.ts) from the
  packages `src/language.ts` loads. Rerun it after upgrading @strudel/* or loading another package that adds Pattern
  methods; don't edit it by hand.
- **Device runs:** `rm -rf example/android/app/build/generated/assets/react` before `./gradlew :app:assembleRelease`
  (stale bundle otherwise). `EXPO_PUBLIC_AUTORUN=1` tests every row on launch; read `[STRUDEL]` lines from logcat.
  Keep the phone unlocked (`adb shell svc power stayon usb`).
- **Pinned upstream versions** (@strudel/* 1.2.6 / 1.3.0): superdough internals are patched by name
  (`createFeedbackDelay`, `createReverb`, the crackle sound); re-check them when upgrading.
- **Keep patches to upstream at a minimum** (superdough by-name replacements, the @kabelsalat/web fix, anything in
  react-native-audio-api): if it can live in our own code (this library, rn-web-audio-compat's native module, a JS
  wrapper), put it there; report upstream bugs upstream so the patch can be dropped. A patch is a last resort.
- **iOS:** run the `iOS example build` workflow (free: public repo), sideload the .ipa, read `[STRUDEL]` lines from the
  device log (`pymobiledevice3 syslog live`, started before opening the app). A free Apple ID allows 3 sideloaded apps;
  profiles of uninstalled apps still count (`pymobiledevice3 provision list` / `remove`).
- **After porting or changing a processor:** `npm test` and `npm run parity` (desktop), then the example's Benchmarks
  panel on a device (`EXPO_PUBLIC_AUTORUN=bench`): "Native vs JS check" must stay all-match, and the kernel cost shows
  what the port bought.
- **Pinned/patched upstream versions:** a SessionStart hook (`.claude/hooks/pinned-deps-check.mjs`, config in
  `.claude/pinned-deps.json`) checks every 3 days that they are at npm `latest` (GitHub libraries: remote HEAD) and
  reports what is behind; `/upgrade-pinned-deps` investigates and applies upgrades, asking before each step. The
  same setup is in Ardsley-Park-Sound-Walk, rn-web-audio-compat and rn-strudel; keep the script identical across the three.
