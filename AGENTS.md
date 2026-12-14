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
wine-a11y-sock (ARM64 Android binary, built with NDK, SERVER mode)
  ↓ AF_UNIX filesystem socket — Java connects as the client
AccessibilitySupervisor (Java, CLIENT — event-driven retry, no fixed timeout)
  ↓ speak(text)
PrismSpeechSink (auto: TalkBack if running, else Prism AndroidTextToSpeechBackend)
```

Since v11.16 the socket direction is **C server, Java client** (mirrors
Orca connecting to the a11y bus): `wine-a11y-sock` binds
`<containerRoot>/a11y-supervisor.sock` itself and spawns the agents
immediately after bind; the Java `AccessibilitySupervisor` connects with
`LocalSocketAddress(..., Namespace.FILESYSTEM)` and retries every 250 ms
until the socket appears. Do NOT go back to Java-side
`LocalServerSocket(String)` — it binds the ABSTRACT namespace, never
creates the filesystem socket file, and the bridge then dies with
"connect: No such file or directory" before ever starting bridge.exe
(the v11.15 regression).

Since v11.17 the guest program launch is GATED on the a11y stack being
up ("socket first, then the program"): `GuestProgramLauncherComponent`
spawns `wine-a11y-sock` first and then waits for the C server's `READY`
line on its stdout — emitted only AFTER the filesystem socket is bound
and the Wine agents have been fork+execvp'd — before `ProcessHelper.exec`
starts the desktop or the selected file. The wait is event-driven with NO
fixed timeout: it ends on the READY line or on supervisor process exit
(in which case the program still starts, just without a11y). The stdout
watcher thread also tees every supervisor stdout/stderr line into the
a11y log prefixed with `[sock] `.

Since v11.19 every layer has a KEEPER LOOP (user requirement: "حلقه نگهدارنده
— the a11y link must not sit half-dead or die quietly"):

- **Link keepalive (C + Java)**: the Java client sends
  `{"id":N,"cmd":"ping"}` every 5 s; the C supervisor answers
  `{"id":N,"ok":true,"pong":true}` ITSELF (never fanned out to the agents).
  No pong for 15 s (or a failed ping write) → the client closes the link and
  the event-driven connect loop rebuilds it. These are link-liveness
  budgets, NOT startup timeouts — the connect loop still retries forever.
- **Agent keeper loop (C)**: each agent owns a permanent slot. A dead
  incarnation is respawned in place after 1.5 s. An incarnation that dies
  younger than 10 s counts as a fast death; after 5 consecutive fast deaths
  the slot is exhausted and `AGENTS_FAILED` is printed on stdout AND sent to
  the client as an `agentsFailed` event (spoken + dialog). The supervisor
  exits ONLY on SIGTERM/SIGINT — agent deaths and client connect/disconnect
  cycles never end it.
- **Supervisor keeper loop (Java)**: an UNEXPECTED supervisor exit
  mid-session (crash/OOM/stray SIGKILL — the `exitCode=137` the user hit) is
  repaired by relaunching `wine-a11y-sock` (max 3 per session, stale socket
  file deleted first); the final failure goes through
  `notifyLaunchFailure` (dialog + TTS), never a silent no-a11y session.
- **Graceful teardown**: `GuestProgramLauncherComponent.stop()` now sends
  SIGTERM (`Process.destroy()`) and waits up to 4 s before SIGKILL, so the C
  cleanup runs — agents are killed, socket + lock unlinked, no orphans.
- **Session-restart safety**: the pid/gate fields in
  `GuestProgramLauncherComponent` are per-instance again (they were `static`
  — a superseded activity's `stop()` then killed the NEXT session's
  supervisor and guest through the shared statics, the connect/drop restart
  loop), and `AccessibilitySupervisor.start/stop` take an owner token so an
  old activity can neither stop the new session's client nor leave two
  connect loops fighting over the singleton.

Since v11.18 the a11y binaries SELF-HEAL and failures are LOUD:

- `GuestProgramLauncherComponent.launchA11ySupervisor()` checks
  `wine-a11y-sock` / `wine-a11y-bridge.exe` / `wine-a11y-bridge32.exe`
  before exec; if any is missing it extracts just the `wine-a11y-*` entries
  from `assets/rootfs_patches.tzst` into the rootfs (covers containers
  restored from a backup, or launches where `applyGeneralPatches()` was
  skipped or failed). If the files are STILL missing it does not exec a
  nonexistent binary — it reports the failure loudly and releases the gate.
- Every a11y launch failure (missing binaries, supervisor exited before
  READY) goes through
  `AccessibilitySupervisor.notifyLaunchFailure(reason, spokenText)`:
  the host activity (`XServerDisplayActivity.showA11yFailureDialog`) shows
  a bilingual EN+FA dialog and the spoken announcement is queued until
  `PrismSpeechSink` is ready (Prism init runs in a background thread and
  can finish after the failure). The user who ticked the accessibility
  switch must NEVER get a silent session without accessibility.
- Do not "optimize" the self-heal away: `applyGeneralPatches()` only runs
  on app/rootfs version changes, so restored/imported containers skip it.

### Key files

- `winebridge/wine_a11y_sock.c`
  — the C supervisor. SERVER mode (`--sock <path>`): binds the AF_UNIX
  filesystem socket, spawns the agents over stdio pipes immediately after
  bind, routes client requests to agent stdins and agent events to the
  client. A `--connect` mode (event-driven wait, no fixed timeout) exists
  for debugging only.
- `app/app/src/main/java/com/winlator/accessibility/AccessibilitySupervisor.java`
  — Java socket CLIENT. Waits event-driven for the C server's socket at
  `<containerRoot>/a11y-supervisor.sock` (FILESYSTEM namespace), reads
  JSON events, speaks them via PrismSpeechSink, auto-reconnects when the
  container restarts.
- `app/app/src/main/java/com/winlator/accessibility/PrismSpeechSink.java`
  — Auto-selects backend: TalkBack (via `View.announceForAccessibility`) if a
  screen reader is running, else Prism's `AndroidTextToSpeechBackend`. Posts
  to the UI thread via `View.post()` since speak() can be called from the
  supervisor's reader thread.
- `app/app/src/main/java/com/winlator/xenvironment/components/GuestProgramLauncherComponent.java`
  — Launches `wine-a11y-sock` as a background process with `--sock`
  (SERVER mode), `--wine`, `--agent`, `--agent32` args when accessibility
  is enabled.
  Writes a `wine-a11y-runner.sh` wrapper script (box64 wine "$@") because
  `wine-a11y-sock` uses `execvp()` which doesn't do shell expansion.
- `app/app/src/main/assets/rootfs_patches.tzst` — Contains the wine-a11y-sock
  binary, Windows agents (.exe), and hook/SAPI/UIA DLLs at `./usr/local/bin/`.

### The orca-wine-bridge binaries

Built from [ebram212131/orca-wine-bridge](https://github.com/ebram212131/orca-wine-bridge)
using mingw-w64 (x86_64 + i686). The `wine-a11y-sock` supervisor is rebuilt
for Android ARM64 with the NDK; since v11.16 it runs in its upstream SERVER
mode (`--sock`) and the Java app connects to it as the client. A local
`--connect` mode patch remains for debugging only (event-driven wait, no
fixed timeout). **Do not push local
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
