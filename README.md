<div>

[**简体中文**](README_zh_CN.md)

</div>

# FlClashTier

**FlClashTier** is an independently maintained Android client (derived from [FlClash](https://github.com/chen08209/FlClash), GPL-3.0) that runs a proxy (mihomo)
**and** a ZeroTier private network inside a single Android `VpnService` slot:

- **ZeroTier** handles the private network (ZT managed routes)
- **mihomo** handles proxy / public traffic (DIRECT / PROXY)

- **Source code lives in this repository.**
- **APKs are published in this repository's [Releases](https://github.com/ximalu/FlClashTier/releases); issues go here too.**

## Download / Install

- Platform: Android **arm64-v8a** only (only arm64 ships the ZeroTier static library)
- Package name: `com.flclashtier`
- Upgrading: **install over the existing app, do not uninstall** — uninstalling clears the ZeroTier identity, changing the node address and requiring re-authorisation in ZeroTier Central
- Signing: release key, certificate SHA-256 `b719cbf2…70370f`
- Asset names look like `FlClashTier-<version>-arm64-release.apk`; every release note includes `sha256`

First use: ① import a Clash profile → ② Settings → ZeroTier → enter Network ID → ③ turn VPN on → ④ (once) authorise the node in ZeroTier Central. The identity is persisted, so later upgrades and restarts need no re-authorisation.

## What this project adds

- Embedded ZeroTier core 1.16.2 inside the same TUN — no second VPN service, no
  fighting over the single VPN slot.
- Managed-route based flow routing: destinations in a ZeroTier managed route go to
  the ZT core, everything else goes to mihomo. Routes come from the core, never
  hard-coded.
- Physical path self-healing: the ZT UDP socket is bound to the **current** physical
  network (`Network.bindSocket`), rebuilt on network change, peer paths are reset so a
  new hole punch starts immediately, escalating to a real node rebuild if that fails.
- Datapath diagnostics: layered counters (wire rx → core → frames → TUN), sendto errno
  histogram, `zt-diag.log` / `app-diag.log` attached to the exported log.
- Network page: service state, exits, TCP probes, peer table and diagnostics, including
  live ZT RX/TX rates; Tools tab grouped by task with feature and setting-level search.

## Architecture

```
Android VpnService
      │  real TUN fd
      ▼
┌───────────────┐
│  Flow Router  │  ← splits by ZeroTier Managed Routes
└───┬───────┬───┘
    │       │
    ▼       ▼
 ZT core  mihomo (socketpair → sing_tun)
```

- The only routing criterion is the managed routes pushed by the ZeroTier core (never hard-coded)
- The ZeroTier UDP socket is bound to the current physical network and rebuilt on network change with peer paths reset (path-level self-healing)
- Diagnostics: layered counters, sendto errno histogram, `zt-diag.log` / `app-diag.log`

## Build

Requirements: Flutter 3.47+, Go 1.26, Android NDK r28c.

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export ANDROID_NDK=$HOME/Android/Sdk/ndk/28.2.13676358
export GOPROXY=https://goproxy.cn,direct
make core-android ARCH=arm64
export PATH=$HOME/flutter/bin:$PATH
flutter build apk --release --target-platform android-arm64
```

- `--target-platform android-arm64` is mandatory: only arm64 ships a ZeroTier static
  library (32-bit arm fails at link time).
- The ZeroTier static library lives in `core/zerotier/lib/`. It is built from
  ZeroTierOne 1.16.2 plus a small patch that exports `ZT_Node_resetPeerPaths`.
- The prebuilt C++ wrapper (`core/zerotier/cpp_src/wrapper.cpp`) is compiled by the
  build tool; after changing it, rebuild with `go build -a` (the Go cache does not
  track external object files).

## Recent changes

- **0.9.48 (2026-12-19):** rebuilt the Tools tab around tasks in six groups; top search now indexes feature names, synonyms, paths, descriptions and setting-level entries (opens the target page and highlights the row); redesigned Access control and ZeroTier pages (status cards, explicit save, mode-switch confirmation, live summary); ported four non-UI upstream fixes (Android icon cache, app-list parsing on a worker isolate, serialized core start/stop, TUN authorization before a core restart).
- **0.9.42 (2026-12-03):**
  - fixed WebDAV backup and "upload logs to WebDAV" failing with Bad Gateway while VPN is on
  - log exports are compressed automatically (~90% smaller) for faster uploads
  - added an "Upload to WebDAV" button on the Logs page for one-tap upload after export
- **0.9.40 (2026-12-01):** more reliable self-healing after network switches (fixed the internal retry cap not taking effect)
- **0.9.35 – 0.9.39 (2026-11-28 ~ 12-01):** logs split by source, export header carries version and session info; richer observation during network switches and screen/Doze state

## Known limitations

- arm64 only.
- Needs the system VPN slot (as every `VpnService` app does).
- The peer table cannot show direct/relay: the ZeroTier C API gives no reliable
  evidence, so the app shows path counts instead of guessing.
- The first network switch after a cold start can take up to ~90 s to bring the ZT
  path back; later switches are usually unnoticeable.

## License and credits

- Licensed under **GPL-3.0** (see `LICENSE`), same as upstream
- Independently maintained derivative of [FlClash](https://github.com/chen08209/FlClash) by chen08209 (GPL-3.0)
- Proxy core: [mihomo / Clash.Meta](https://github.com/MetaCubeX/mihomo) (GPL-3.0)
- Virtual network core: [ZeroTierOne](https://github.com/zerotier/ZeroTierOne) (BSL 1.1)
- Dependencies: sagernet/sing-tun, sagernet/gvisor
