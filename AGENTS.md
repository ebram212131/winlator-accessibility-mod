# AGENTS.md — Winlator Accessibility Mod

Guidance for AI agents and contributors working on this repository.

## What this is

An accessibility-focused fork of [Winlator](https://github.com/brunodev85/winlator)
that integrates the [orca-wine-bridge](https://github.com/ebram212131/orca-wine-bridge)
accessibility bridge so blind users can use Wine apps on Android with TalkBack
or Android TTS.

## Repository structure

- **Main repo** (`winlator-accessibility-mod`): the top-level project. The
  actual Android app lives in the `app/` submodule.
- **App submodule** (`winlator-app`): the Android application. All Java code,
  native code (CMake), and assets live here.
- **Other submodules**: `gladio` (graphics), `vortek` (graphics) — upstream,
  do not modify.

## Build environment

- **JDK 21** (Adoptium Temurin 21.0.5+11)
- **Android SDK**: platforms;android-36, build-tools;36.0.0,
  ndk;24.0.8215888, cmake;3.22.1, platform-tools
- **AGP** 8.7.3, **Gradle** 8.14.5
- **compileSdk** 36, **minSdk** 26, **targetSdk** 28
- **ABI**: arm64-v8a only
- Keystore: `app/app/winlator-a11y.keystore` (password: `winlator`,
  alias: `winlator-a11y`)
- Aliyun Maven mirrors are configured in `build.gradle` to avoid
  Maven Central rate-limiting.

## How to build

```sh
export JAVA_HOME=<path-to-jdk21>
export ANDROID_HOME=<path-to-android-sdk>
export PATH="$JAVA_HOME/bin:$ANDROID_HOME/platform-tools:$PATH"
echo "sdk.dir=$ANDROID_HOME" > app/local.properties
cd app && chmod +x gradlew
./gradlew :app:assembleRelease --no-daemon --no-build-cache
# APK: app/app/build/outputs/apk/release/app-release.apk
```

If the build fails with "Cannot query the value of this provider because it
has no value available", check that `android.jar` exists at
`$ANDROID_HOME/platforms/android-36/android.jar` — the SDK platform install
can be incomplete after a sandbox recycle. Fix with:
`rm -rf $ANDROID_HOME/platforms/android-36 && sdkmanager "platforms;android-36"`.

## Accessibility architecture

```
Wine apps (x86_64/x86, run via box64)
  ↓ MSAA/UIA events
wine-a11y-bridge.exe / wine-a11y-bridge32.exe (Windows PE agents)
  ↓ JSON over stdio
wine-a11y-sock (ARM64 Android binary, built with NDK, --connect mode)
  ↓ AF_UNIX socket
AccessibilitySupervisor (Java, binds the socket, reads JSON lines)
  ↓ speak(text)
PrismSpeechSink (auto: TalkBack if running, else Prism AndroidTextToSpeechBackend)
```

### Key files

- `app/app/src/main/java/com/winlator/accessibility/AccessibilitySupervisor.java`
  — Java socket server. Binds `a11y-supervisor.sock` inside the container
  root. Reads JSON events from wine-a11y-sock, speaks them via PrismSpeechSink.
- `app/app/src/main/java/com/winlator/accessibility/PrismSpeechSink.java`
  — Auto-selects backend: TalkBack (via `View.announceForAccessibility`) if a
  screen reader is running, else Prism's `AndroidTextToSpeechBackend`. Posts
  to the UI thread via `View.post()` since speak() can be called from the
  supervisor's accept thread.
- `app/app/src/main/java/com/winlator/xenvironment/components/GuestProgramLauncherComponent.java`
  — Launches `wine-a11y-sock` as a background process with `--connect`,
  `--wine`, `--agent`, `--agent32` args when accessibility is enabled.
  Writes a `wine-a11y-runner.sh` wrapper script (box64 wine "$@") because
  `wine-a11y-sock` uses `execvp()` which doesn't do shell expansion.
- `app/app/src/main/assets/rootfs_patches.tzst` — Contains the wine-a11y-sock
  binary, Windows agents (.exe), and hook/SAPI/UIA DLLs at `./usr/local/bin/`.

### The orca-wine-bridge binaries

Built from [ebram212131/orca-wine-bridge](https://github.com/ebram212131/orca-wine-bridge)
using mingw-w64 (x86_64 + i686). The `wine-a11y-sock` supervisor is rebuilt
for Android ARM64 with the NDK, with a local `--connect` mode patch (connect
to an existing server socket instead of binding one). **Do not push local
modifications to the orca-wine-bridge repo** — that is the Linux port. Build
locally, ship the binaries in rootfs_patches.tzst.

### JSON protocol (agent → supervisor)

The agents send line-delimited JSON:

```json
{"type":"event","event":"focus","node":{"name":"OK","role":43,"value":"","className":"Button",...}}
{"type":"event","event":"foreground","node":{"name":"Notepad",...}}
{"type":"event","event":"valueChange","node":{"name":"Volume","value":"50",...}}
```

The Java supervisor's `processMessage()` extracts `event`, `name`, `value`,
`description` from the line using a simple string-based JSON field extractor
(no JSON library) and speaks them.

## Version bump

Edit `app/app/build.gradle`:
```groovy
versionCode <next integer>
versionName "<x.y>-a11y"
```

## Release process

1. Commit to `main` in both the app submodule and the main repo.
2. Tag `v<x.y>-a11y` in both.
3. Push both repos: `git push origin main --tags`.
4. Create a GitHub release on `winlator-accessibility-mod` with the APK and
   `sha256.txt` as assets. The release script is at
   `/home/z/my-project/scripts/release.py`.

## Common pitfalls

- **Fragment no-arg constructor**: All Fragment subclasses MUST have a public
  no-arg constructor. Use `newInstance()` factory methods + `setArguments()`.
  Without this, the app crashes with `Fragment$InstantiationException` after
  process death.
- **Toast on background thread**: `Toast.makeText()` requires a thread with
  `Looper.prepare()`. If `setupXEnvironment()` runs on a background executor,
  wrap Toast/speak calls in `runOnUiThread()`.
- **MSLink.java**: Wrap `.lnk` parsing in try-catch for
  `BufferUnderflowException` — invalid `.lnk` files must not crash the app.
- **disk space**: The build needs ~2GB free. If disk is full, clean
  `app/build/`, `app/.gradle/`, and old APKs in `download/`.
