# Wine Bridge — Android Port

This directory contains the **Android port** of the
[orca-wine-bridge](https://github.com/ebram212131/orca-wine-bridge)
supervisor (`wine-a11y-sock`).

## What changed from the upstream Linux port

The only source modification is in `wine_a11y_sock.c`: a `--connect <path>`
mode was added. Instead of binding its own AF_UNIX server socket, the
supervisor connects to an existing server socket (the Java
`AccessibilitySupervisor`'s socket). The relay logic (agent stdout →
socket, socket → agent stdin) is unchanged.

This modification is **local to this Android port** and is NOT pushed to
the upstream `orca-wine-bridge` repo (that is the Linux port for Orca).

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

- `wine_a11y_sock.c` — the supervisor (with `--connect` mode patch)
- `bridge.h` — bridge header (upstream, unmodified)
- `bridge_ipc.h` — IPC contract header (upstream, unmodified)

## Binaries shipped in rootfs_patches.tzst

The prebuilt `wine-a11y-sock` (ARM64 Android), `wine-a11y-bridge.exe`
(x86_64), `wine-a11y-bridge32.exe` (x86), hook/SAPI DLLs, and `nvda.exe`
are shipped in `app/app/src/main/assets/rootfs_patches.tzst` at
`./usr/local/bin/`.
