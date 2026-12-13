# Winlator Accessibility Mod

A fork of [Winlator](https://github.com/brunodev85/winlator) that adds
Wine accessibility support so screen readers (TalkBack on Android, Orca
on GNU/Linux) can read Wine apps running inside the container.

## What is added

### 1. Enable Accessibility switch in container settings

When creating or editing a container, a new switch **"Enable Accessibility"**
appears under the "System" tab. When enabled, the container saves
`accessibilityEnabled = true` in its config file.

### 2. AccessibilitySupervisor — Socket layer + supervisor

`AccessibilitySupervisor` opens a TCP server on `127.0.0.1:17771`
whenever a container with accessibility enabled starts. The guest
side (Wine + [orca-wine-bridge](https://github.com/ebram212131/orca-wine-bridge/))
connects to this socket and reports accessibility events
(object-changed, focus-changed, …) over a line-based JSON protocol.

This mirrors the AT-SPI / at-spi2-registryd architecture used on
GNU/Linux, ported to Android.

The supervisor exposes two environment variables to the guest:

```
WINE_A11Y_SUPERVISOR=1
ORCA_WINE_BRIDGE_PATH=/usr/local/bin/orca-wine-bridge
```

### 3. PrismSpeechSink — Android speech via Prism

The host side speaks accessibility events through the official Prism
library ([github.com/ethindp/prism](https://github.com/ethindp/prism))
aar using its Java API.

**No keyboard extension is installed on Android.** Prism handles speech
only; all UI events come from the container via the bridge.

### 4. File manager search (TalkBack compatible)

The container file manager now has a search box at the top that filters
files as you type. Labels and hints are in English and the SearchView is
marked as `importantForAccessibility="yes"` so TalkBack reads it out.

## Usage

1. Install Winlator Accessibility Mod on your Android device.
2. Create or edit a container → System tab → **Enable Accessibility** switch.
3. Run any Windows app inside that container. The supervisor will start
   and the orca-wine-bridge agent will connect, enabling screen readers
   to read Wine UI elements.

## License

GPL 3.0. See [LICENSE](LICENSE).

## Upstream

This is a fork of [brunodev85/winlator](https://github.com/brunodev85/winlator)
(LGPL 2.1). The accessibility additions are GPL 3.0.

## References

- orca-wine-bridge: https://github.com/ebram212131/orca-wine-bridge/
- Prism speech library: https://github.com/ethindp/prism
