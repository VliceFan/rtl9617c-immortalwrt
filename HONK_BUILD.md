# 在 GitHub Actions 编译带 honk 的 RTL9617C 固件

本仓库的 `Realtek Taurus ImmortalWrt Builder` 从
[`daeuniverse/honk`](https://github.com/daeuniverse/honk) 的**官方发布标签**
编译静态 aarch64 musl `honk-core`，把它作为本地软件包装进 ImmortalWrt 固件，并配置
daeuniverse 官方签名 apk 源，供 LuCI 后续在线升级。固件主仓库使用
[`VliceFan/rtl9617c-packages`](https://github.com/VliceFan/rtl9617c-packages) 作为
`rtl9617c` 软件源。

## 启动构建

1. 打开 **Actions → Realtek Taurus ImmortalWrt Builder → Run workflow**。
2. 选择与光猫完全一致的 `profile`。`honk` 默认 `true`；`honk_ref` 默认
   `v0.1.0-beta.8`，应为 `daeuniverse/honk` 的官方发布标签（不要填 `main` 或旧提交）。
3. `reuse_toolchain=true` 优先复用工具链缓存；`upload_release=true` 把固件发布到本仓库
   Releases 并保留最近 3 个发布。

当前默认固件预装 **DDNS-Go（`ddns-go` + `luci-app-ddns-go` + 中文翻译）**，服务默认关闭，
在 LuCI 的 **服务 → DDNS-Go** 配置后启用。固件不预装 frp / frpc、ZeroTier，以及
UPnP IGD / PCP / NAT-PMP（miniupnpd 的两个变体和 luci-app-upnp 都不装）。
`.github/required-packages.txt` 与编译后校验会共同阻止这些包被意外带入。

默认机型为 `youhua_pt1570_h10_cu_2p5g`（友华 PT1570-H10-CU 2.5G）。其他机型请手动选对
`profile`，刷机前核对 Release 说明和文件名，不要刷错机型。

## 三个构建 job

| Job | 作用 |
| --- | --- |
| `honk-ebpf`（`ubuntu-24.04`） | 用 beta.8 源码自带 `ci/ebpf-objects.sh`、固定 nightly、`rust-src`、`llvm-tools` 和 bpf-linker 构建并验证 `legacy-tc` eBPF 对象，上传预构建对象；输出解析后的提交 SHA |
| `honk`（`ubuntu-24.04-arm`） | 检出同一条已解析的 honk 提交，用上游自带的 `ci/fetch-doona.sh` 和 `ci/build-musl.sh` 在 Alpine 容器内原生编译静态 aarch64 musl `honk-core`，上传 Artifact |
| `build`（`ubuntu-24.04`） | 下载 honk-core、更新 feeds、`make defconfig`、编译固件，校验后上传固件并发布 Release |

`honk` 关闭时两个 honk job 跳过，固件 job 不安装 honk。启用 honk 但构建失败时，固件 job
不会悄悄产出缺少 honk 的固件。若编译后校验失败，后面的打包、上传与发布步骤也会被跳过。

## honk 版本与构建

- 默认标签 `v0.1.0-beta.8`，上游 `daeuniverse/honk` 的正式 prerelease 已发布。
- 二进制以 full 特性构建：`ebpf,rprx,clash-api,native-ui,jemalloc`。包含真实 TC/NFQUEUE、
  packet/XDP/TUN 数据面，eBPF 对象从源码生成并嵌入，Clash API、Native API、内嵌
  doona/doona-lite、rprx、jemalloc。
- 工具链从检出的 honk 源码内 `rust-toolchain.toml`、`crates/honk-ebpf/rust-toolchain.toml`、
  `.github/ci/pins.env` 读取，不另写一套漂移版本。
- `honk` 包版本自动由官方标签转换：`v0.1.0-beta.8` → `0.1.0_beta8`，加 `PKG_RELEASE=1`
  为 `0.1.0_beta8-r1`。构建时会实际运行 arm64 `honk-core --version`，必须输出
  `honk-core v0.1.0-beta.8`，否则失败。
- Artifact 中 `SOURCE_TAG`、`SOURCE_SHA`、`HONK_VERSION`、`VERSION`、`SHA256SUMS`
  记录来源、版本与校验和。不再使用 `0.1.0`、`_git<sha>` 等会导致版本比较错误的写法。

## 固件内可持续升级

`package/custom/daeuniverse-feed` 安装：

```text
/etc/apk/keys/daeuniverse.pem
/etc/apk/repositories.d/daeuniverse.list
   -> https://openwrt.daeuniverse.org/25.12/packages/aarch64_cortex-a53/packages.adb
/lib/upgrade/keep.d/daeuniverse-feed
```

这是官方签名的 apk 源。仓库行故意使用普通（未加 `@daeuniverse`）仓库：固件内置的 honk
是 rootfs 中安装的未标记包，LuCI 的升级 helper 执行的是 `apk upgrade honk ...`，
普通仓库才能被它直接看到；本固件没有 ImmortalWrt 自带的旧版 honk 与它抢占。

本固件同时预装 `vmlinux-btf-builtin`（提供官方 honk 包依赖的 `vmlinux-btf` 虚拟包）+
`libstdcpp`，并保留官方包需要的内核模块与 geo 包，后续官方发布的动态 honk 包可以直接
通过 apk 替换本地静态构建包。配置位于独立的 `daeuniverse-feed` 包，不会随 honk 包被替换
而丢失。

刷入后在 LuCI 的 **服务 → honk** 点 **Check for updates**，有新版本再点 **Upgrade**：

- 本次默认编入的 honk 是 `0.1.0_beta8-r1`，版本高于当时官方 feed 的 `0.1.0_beta7-r1`
  时不会降级；等官方 feed 上传 beta.8 或更高版本，apk 按版本比较并只升不降。
- 官方 feed 一旦发布比已装版本更高的包（例如 beta.9），按钮会实际升级 honk、LuCI 页面
  及翻译，并保留 `/etc/honk/config.dae`、`/etc/config/honk` 与 `/etc/honk/data/`。
- 2026-12-24 上游已经发布 beta.8 的 GitHub Release，但官方 APK feed 在我们构建时仍只有
  beta.7；所以 beta.8 由源码编译，同时配置好之后自动升级所需的一切。

## 内核与 rootfs 校验

`target/linux/taurus/config-6.18` 与 `configs/taurus.config` 显式启用了：

- `DEBUG_INFO`、`DEBUG_INFO_BTF`，关闭 `DEBUG_INFO_REDUCED`；实际构建的 `vmlinux`
  必须含 `.BTF` 与 `.BTF_ids` 段。
- `CGROUPS`、`CGROUP_BPF`、`BPF`、`BPF_SYSCALL`、`BPF_JIT`、`NET_NS`、`NET_SCHED`、
  `NET_CLS_ACT`、`NET_XGRESS`、`XDP_SOCKETS`。
- nftables / NFQUEUE / veth / tun / TC-BPF 内核模块以及 `v2ray-geoip`、`v2ray-geosite`。
- 机型硬件包：Wi-Fi 的 wpad、iw、rtw89 驱动、WFO，FXS 的内核模块/音频/LuCI，由
  `target/linux/taurus/image/Makefile` 的 `DEVICE_PACKAGES` 带入。

编译后校验读取最终设备包清单 `bin/targets/...manifest`（staging rootfs 此时还没有 apk
数据库）并检查：

- 实际 rootfs 中有 `honk-core`、init、配置、LuCI、geo 链接与 `daeuniverse-pkg`，
  脚本为可执行 LF；honk 包版本是 `0.1.0_beta8-r1`，二进制含 beta.8 标签。
- `daeuniverse-feed`、`vmlinux-btf-builtin`、`ddns-go`、`luci-app-ddns-go`、
  `luci-i18n-ddns-go-zh-cn` 已实际安装且文件在 rootfs 中。
- `luci-app-upnp`、`luci-i18n-upnp-zh-cn`、`miniupnpd-nftables`、`miniupnpd-iptables`、
  frp/ZeroTier 包和对应文件均不存在。

补充：发布目录的 `.manifest` 是基础 rootfs 清单，不列 per-device 追加包；Wi-Fi/FXS
驱动是否在固件里以最终镜像 SquashFS 实际内容为准。

## 本地包布局

```text
package/custom/
├── honk/                 honk 包定义、procd init、UCI 配置、默认 config.dae
│   └── prebuilt/         CI 运行时写入 honk-core，不提交二进制
├── luci-app-honk/        honk 的 LuCI 页面
├── luci-lib-daeuniverse/ honk/dae 共用 LuCI 库及翻译
├── daeuniverse-feed/     官方签名 APK 源的公钥与 repositories.d 配置
├── vmlinux-btf-builtin/  为内置 BTF 内核提供官方包所需 vmlinux-btf 虚拟包
└── THIRD-PARTY.md        来源与许可说明
```

`feeds.conf.default` 的 `rtl9617c` 源使用你的 `VliceFan/rtl9617c-packages`。DDNS-Go 使用
固定提交的 `immortalwrt/packages` 与 `immortalwrt/luci` feeds 中现有包，不额外 clone 未知
源码。

## 刷入后

honk 按上游安全默认值安装但不自动启动。配好节点后：

```sh
uci set honk.config.enabled='1'
uci commit honk
/etc/init.d/honk start
```

或在 LuCI **服务 → honk** 启用。doona 默认 `http://<光猫 LAN IP>:9527/`。DDNS-Go 在
**服务 → DDNS-Go** 配置，UCI 默认 `enabled=0`，Web 端口默认 `9876`，配置完成后自行启用。
不要把管理页面暴露到 WAN；honk 与 dae 互斥，不能同时运行。

## 更新

- 在线升级 honk：LuCI 的 **服务 → honk → Check for updates → Upgrade**，依赖官方签名源；
  当前 feed 没有比已装 beta8 更高的包时显示已最新是正常的。
- 重新编译更新：等待 `daeuniverse/honk` 发布新 tag（如后续 beta.9），手动运行工作流并把
  `honk_ref` 填成该标签；APK 版本、二进制版本与 Release 说明会自动跟着标签更新。
- 更新主树时保留本页提到的本地包、内核配置片段与工作流校验；新的内核版本需重新确认
  BTF/BPF 配置仍生效。
