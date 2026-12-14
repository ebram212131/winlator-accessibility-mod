# Wine Bridge — Android Port

This directory contains the **Android port** of the
[orca-wine-bridge](https://github.com/ebram212131/orca-wine-bridge)
supervisor (`wine-a11y-sock`).

## Architecture (v11.16+): C server, Java client

Like Orca connecting to the accessibility bus, the socket roles are:

```
Wine apps (x86_64/x86, run via box64)
  ↓ MSAA events
wine-a11y-bridge.exe / wine-a11y-bridge32.exe (Windows PE agents)
  ↓ JSON over stdio pipes (v0.9 transport, spawned by the C supervisor)
wine-a11y-sock (ARM64 Android binary) — SERVER
  • binds the AF_UNIX filesystem socket <containerRoot>/a11y-supervisor.sock
  • spawns the agents IMMEDIATELY after bind (race-free: bridge.exe always
    starts, before any client exists)
  ↓ AF_UNIX (filesystem namespace) — one client
AccessibilitySupervisor (Java) — CLIENT
  • event-driven connect loop, NO fixed timeout (250 ms retry)
  ↓ speak(text)
PrismSpeechSink (auto: TalkBack if running, else Prism AndroidTextToSpeechBackend)
```

The server role belongs to the C binary because Android's public
`android.net.LocalSocket` API can connect to a FILESYSTEM-namespace socket
but cannot serve one (`LocalServerSocket(String)` binds the ABSTRACT
namespace — no filesystem socket file is ever created). The old direction
(Java binds, C uses `--connect`) was therefore unusable: the C binary
waited for a filesystem socket that never existed, failed with
`connect: No such file or directory`, and exited before ever spawning
bridge.exe. That is exactly what the v11.15-and-earlier logs showed.

## What changed from the upstream Linux port

`wine_a11y_sock.c` stays in SERVER mode (`--sock`) as upstream. Two local
modifications:

1. `--connect <path>` mode exists for debugging: it waits EVENT-DRIVEN —
   with no fixed timeout — for a server socket to appear, instead of the
   old capped 30 s loop (300 × 100 ms). The app itself never uses it.
2. Header/usage comments document the Android split (C server, Java client).

The relay logic (agent stdout → socket, socket → agent stdin) is unchanged.
These modifications are **local to this Android port** and are NOT pushed
to the upstream `orca-wine-bridge` repo (that is the Linux port for Orca).

## Building

```sh
NDK=/path/to/android-sdk/ndk/24.0.8215888
CC=$NDK/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android24-clang
$CC -O2 -Wall -D_GNU_SOURCE -o wine-a11y-sock wine_a11y_sock.c
```

The binary is dynamically linked (NOT static) — it uses Android's system
libc. `LD_LIBRARY_PATH` must NOT be set when launching wine-a11y-sock
(it points at the container rootfs whose `libc.so` is a GNU linker script,
not an ELF). The runner script (`wine-a11y-runner.sh`) sets
`LD_LIBRARY_PATH` for the `box64 wine` subprocess only.

## Files

- `wine_a11y_sock.c` — the supervisor (C server; `--connect` kept for
  debugging only)
- `bridge.h` — bridge header (upstream, unmodified)
- `bridge_ipc.h` — IPC contract header (upstream, unmodified)

## Binaries shipped in rootfs_patches.tzst

The prebuilt `wine-a11y-sock` (ARM64 Android), `wine-a11y-bridge.exe`
(x86_64), `wine-a11y-bridge32.exe` (x86), hook/SAPI DLLs, and `nvda.exe`
are shipped in `app/app/src/main/assets/rootfs_patches.tzst` at
`./usr/local/bin/`.
