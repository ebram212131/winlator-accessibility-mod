# Winlator Accessibility Mod

A fork of [Winlator](https://github.com/brunodev85/winlator) that adds
Wine accessibility support so screen readers (TalkBack on Android, Orca
on GNU/Linux) can read Wine apps running inside the container.

## What is added

### 1. Enable Accessibility switch in container settings

When **creating** or **editing** a container, a new switch
**"Enable Accessibility"** appears under the "System" tab. When enabled,
the container saves `accessibilityEnabled = true` in its `.container`
config file. The flag is also copied when a container is duplicated.

### 2. AccessibilitySupervisor — Unix-domain socket layer + supervisor

`AccessibilitySupervisor` binds an **AF_UNIX socket** at
`<container_root>/a11y-supervisor.sock` whenever a container with
accessibility enabled starts. The guest side
(Wine + [orca-wine-bridge](https://github.com/ebram212131/orca-wine-bridge/))
connects to the **same path inside the guest's proot namespace**
(bind-mounted from the host) and reports accessibility events
(object-changed, focus-changed, …) over a line-based JSON protocol.

This mirrors the AT-SPI / at-spi2-registryd architecture used on
GNU/Linux, ported to Android. **No TCP port is occupied on the host** —
the supervisor uses `android.net.LocalServerSocket` exclusively.

The supervisor exposes three environment variables to the guest:

```
WINE_A11Y_SUPERVISOR=1
ORCA_WINE_BRIDGE_PATH=/usr/local/bin/orca-wine-bridge
WINE_A11Y_SOCKET_PATH=<container_root>/a11y-supervisor.sock
```

### 3. Official Prism Android bindings (no custom bindings)

The host side speaks accessibility events through the **official Prism
Android bindings** shipped in the `prism-release.aar` artifact from
[Prism v0.18.4](https://github.com/ethindp/prism/releases/tag/v0.18.4)
(the official Java package `com.github.ethindp.prism.*`). **We do not
write any custom bindings** — we instantiate
`com.github.ethindp.prism.AndroidTextToSpeechBackend` and call its
official `speak(ByteBuffer, boolean interrupt)` method directly.

Prism's `PrismInitProvider` (declared in the AAR's manifest and merged
into our app's manifest) auto-initializes `PrismContext` at process
startup, so the backend can find the application context without us
calling it manually.

**No keyboard extension is installed on Android.** Prism handles speech
only; all UI events come from the container via the bridge.

### 4. Interrupt speech (speech-dispatcher priority style)

Every `speak()` call from the supervisor passes `interrupt=true`, which
on the Android TTS backend maps to `QUEUE_FLUSH` — new utterances
immediately cancel whatever was being spoken. This mirrors how
speech-dispatcher handles "important" priority messages on GNU/Linux,
avoiding the stale-queue annoyance that desktop Linux users often
suffer from with speech-dispatcher. When a new focus event arrives, the
old speech is cancelled and the new one starts immediately.

### 5. File manager search (TalkBack compatible)

The container file manager has a search box at the top that filters
files as you type. Labels and hints are in English and the SearchView is
marked as `importantForAccessibility="yes"` so TalkBack reads it out.

### 6. No AT-SPI implementation

AT-SPI is **not** implemented on the Android side. The Prism library
already provides speech output via the Android `TextToSpeech` API (and
optionally via `AccessibilityManager` announcement events when a screen
reader is running), which is what an Android user expects. The guest
side talks to our supervisor via the Unix socket; the supervisor
forwards events to Prism. No at-spi2-registryd, no D-Bus.

## Usage

1. Install Winlator Accessibility Mod on your Android device
   (requires Android 8.0 / API 26 or later, arm64-v8a).
2. Create or edit a container → System tab → **Enable Accessibility**
   switch.
3. Run any Windows app inside that container. The supervisor will bind
   the Unix socket, the orca-wine-bridge agent will connect, and
   accessibility events will be spoken via Prism.

## Building from source

Requirements:
- Android SDK with `platforms;android-36`, `build-tools;36.0.0`,
  `ndk;24.0.8215888`, `cmake;3.22.1`.
- JDK 21 (the Prism AAR is compiled with Java 21 bytecode).
- Android Gradle Plugin 8.7.3.

Steps:
```
cd app
./gradlew :app:assembleRelease
```

The signed APK is output to
`app/app/build/outputs/apk/release/app-release.apk`.

The signing keystore is committed alongside the source
(`app/app/winlator-a11y.keystore`) so anyone can reproduce the exact
same signed build. Password is `winlator`, alias `winlator-a11y`.

## License

GPL 3.0. See [LICENSE](LICENSE).

The Prism AAR (`app/app/libs/prism-classes.jar` and
`app/app/src/main/jniLibs/*/libprism.so`) is licensed under the
Mozilla Public License 2.0. See
https://github.com/ethindp/prism/blob/master/LICENSE.

## Upstream

This is a fork of [brunodev85/winlator](https://github.com/brunodev85/winlator)
(LGPL 2.1). The accessibility additions are GPL 3.0.

## References

- orca-wine-bridge: https://github.com/ebram212131/orca-wine-bridge/
- Prism speech library: https://github.com/ethindp/prism
- Prism v0.18.4 release: https://github.com/ethindp/prism/releases/tag/v0.18.4
