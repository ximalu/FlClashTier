<div>

[**English**](README.md)

</div>

# FlClashTier

**FlClashTier** 是一个独立维护的 Android 客户端（基于 [FlClash](https://github.com/chen08209/FlClash) 二次开发，GPL-3.0）：
在**同一个** Android `VpnService` 里同时运行代理（mihomo）和 ZeroTier 私有网络，用**一个** VPN 槽位同时提供私网访问与代理出口：

- **ZeroTier** 管私网（ZT managed routes）
- **mihomo** 管代理 / 公网（DIRECT / PROXY）

- **源码在本仓库。**
- **APK 发布在本仓库的 [Releases](https://github.com/ximalu/FlClashTier/releases)，问题反馈走本仓库 Issues。**

## 下载 / Install

- 平台：Android **arm64-v8a**（只有 arm64 有 ZeroTier 静态库）
- 包名：`com.flclashtier`
- 升级方式：**覆盖安装，不要卸载** —— 卸载会清掉 ZeroTier identity，节点地址改变，需要在 Central 重新授权
- 签名：正式 release key，证书 SHA-256 `b719cbf2…70370f`
- 资源名形如 `FlClashTier-<version>-arm64-release.apk`，每个 release 正文附 `sha256`

首次使用顺序：① 配置文件页导入 Clash 配置 → ② 设置 → ZeroTier 填 Network ID → ③ 首页开启 VPN → ④（只需要一次）在 ZeroTier Central 授权这个节点。identity 会持久化，之后升级、重启都不用重新授权。

## 相比上游新增

- 嵌入式 ZeroTier core 1.16.2，与本机 TUN 共用同一条数据通道，不需要第二个 VPN 服务。
- 基于 Managed Routes 的分流：命中 ZT 网段的流量走 ZT core，其余走 mihomo。路由来自 core 下发，绝不硬编码网段。
- 物理路径自愈：ZT 的 UDP socket 绑定**当前**物理网络（`Network.bindSocket`），换网时重建 socket 并重置对端路径（立即重新打洞），失败再升级为重建 node。
- 数据面诊断：分层计数（wire rx → core → frames → TUN）、sendto errno 直方图、导出日志时附带 `zt-diag.log` / `app-diag.log`。
- 网络页：服务 / 出口 / TCP 探测 / 对端 / 诊断，含 ZT 实时收发速率；工具页按任务分组并支持功能与设置项搜索。

## 架构

```
Android VpnService
      │  real TUN fd
      ▼
┌───────────────┐
│  Flow Router  │  ← 按 ZeroTier Managed Routes 分流
└───┬───────┬───┘
    │       │
    ▼       ▼
 ZT core  mihomo（socketpair → sing_tun）
```

- 分流依据只有一条：ZeroTier core 下发的 managed routes（不硬编码网段）
- ZeroTier 的物理 UDP socket 绑定当前物理网络，换网时重建并重置对端路径（路径级自愈）
- 诊断：分层计数、sendto errno 直方图、`zt-diag.log` / `app-diag.log`

## 构建

依赖：Flutter 3.47+、Go 1.26、Android NDK r28c。

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export ANDROID_NDK=$HOME/Android/Sdk/ndk/28.2.13676358
export GOPROXY=https://goproxy.cn,direct
make core-android ARCH=arm64
export PATH=$HOME/flutter/bin:$PATH
flutter build apk --release --target-platform android-arm64
```

- 必须带 `--target-platform android-arm64`：只有 arm64 有 ZeroTier 静态库（32 位 arm 链接必然失败）。
- ZeroTier 静态库在 `core/zerotier/lib/`，由 ZeroTierOne 1.16.2 + 一处补丁（导出 `ZT_Node_resetPeerPaths`）编译而来。
- 预编译的 C++ wrapper 由构建脚本编译；改动 `wrapper.cpp` 后必须 `go build -a`（Go 的构建缓存不跟踪外部 .o 文件内容）。

## 更新记录

- **0.9.48**（2026-12-19）：工具页按任务重排为 6 个分组；顶部搜索支持功能名/同义词/路径/说明与设置项级索引（直达并高亮目标行）；访问控制页与 ZeroTier 组网页交互重做（状态卡、显式保存、切模式确认、实时摘要）；移植上游 4 项非界面修复（Android 图标缓存、应用列表 isolate 解析、Core 启停串行化、重启前 TUN 授权）。
- **0.9.42**（2026-12-03）
  - 修复：WebDAV 备份、「上传日志到 WebDAV」在 VPN 开启时失败（提示 Bad Gateway）
  - 优化：日志导出自动压缩，单份体积约降 90%，上传更快
  - 新增：日志页「上传到 WebDAV」按钮，导出后一键上传到已配置的 WebDAV
- **0.9.40**（2026-12-01）
  - 优化：换网后自愈更稳定（修复内部重试次数上限未生效的问题）
- **0.9.35 – 0.9.39**（2026-11-28 ~ 12-01）
  - 新增：日志按来源分离；导出文件头带版本号与会话信息
  - 优化：网络切换、屏幕/Doze 状态的观测记录更完整

## 已知限制

- 仅 arm64。
- 需要系统 VPN 槽位（所有 `VpnService` 应用都一样）。
- 对端列表无法显示「直连 / 中继」：ZeroTier 的 C API 给不出可靠证据，界面改为显示路径数量。
- 冷启动后的第一次换网，ZT 通路可能需要约 90 秒才恢复；后续换网通常无感。

## 许可与致谢

- 本项目遵循 **GPL-3.0**（见 `LICENSE`），与上游一致
- 独立维护的二次开发项目，基于 [FlClash](https://github.com/chen08209/FlClash) by chen08209（GPL-3.0）
- 代理内核：[mihomo / Clash.Meta](https://github.com/MetaCubeX/mihomo)（GPL-3.0）
- 虚拟网络内核：[ZeroTierOne](https://github.com/zerotier/ZeroTierOne)，BSL 1.1（源码可得；个人/内部/学术免费；每版本 4 年后转 Apache 2.0）
- 依赖：sagernet/sing-tun、sagernet/gvisor
