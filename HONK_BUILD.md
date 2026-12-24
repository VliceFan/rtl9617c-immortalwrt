# 在 GitHub Actions 编译带 honk 的 RTL9617C 固件

本仓库的 `Realtek Taurus ImmortalWrt Builder` 会把
[`VliceFan/honk`](https://github.com/VliceFan/honk) 中与上游发布一致的标签
（默认 `v0.1.0-beta.7`）编成静态 aarch64 musl 的 `honk-core`，再把它作为本地软件包装进
ImmortalWrt 固件，并配置官方签名源供后续在线升级。
固件主仓库使用 [`VliceFan/rtl9617c-packages`](https://github.com/VliceFan/rtl9617c-packages)
作为 `rtl9617c` 软件源。

## 启动构建

1. 打开仓库的 **Actions → Realtek Taurus ImmortalWrt Builder → Run workflow**。
2. 选择与你的光猫完全一致的 `profile`。`honk` 保持勾选（默认 `true`）；
   `honk_ref` 默认 `v0.1.0-beta.7`。请填上游发布标签，APK 版本会自动从标签转换。
3. `reuse_toolchain=true` 时优先复用工具链缓存；`upload_release=true` 时把固件发布到
   本仓库 Releases 并保留最近 3 个发布。

默认固件预装 **DDNS-Go（`ddns-go` + `luci-app-ddns-go` + 中文翻译）**，服务默认关闭；
使用 LuCI 的 **服务 → DDNS-Go** 配置并启用。**不预装 frp / frpc、ZeroTier 以及
UPnP IGD / PCP / NAT-PMP**（miniupnpd 的两个变体和 luci-app-upnp 都不安装）；
`.github/required-packages.txt` 与编译后 rootfs 校验会阻止它们被默认配置或依赖意外带入。
确实需要恢复时，要同时修改默认配置、禁止清单和编译后校验，不能只靠 `extra_packages`。

当前仓库的 push / 默认手动触发使用 `youhua_pt1570_h10_cu_2p5g`（友华 PT1570-H10-CU
2.5G，Wi-Fi 6 + WFO + FXS）。**其他机型不要刷这个默认固件**；请从 Actions 手动运行
并选择实际机型。固件名会包含所选机型（例如 `...youhua_pt1570_h10_cu_2p5g...itb`），
刷机前请核对 Release 说明或 Artifact 名里的机型。

一次运行有三个 job：

| Job | 作用 |
| --- | --- |
| `honk-ebpf`（`ubuntu-24.04`） | 按 beta.7 标签自己的发布流程，用固定 nightly、`rust-src` 和官方 bpf-linker 编译 `bpfel-unknown-none` eBPF 对象并验证 `.BTF`，上传 Artifact；同时输出解析后的源码提交 SHA |
| `honk`（`ubuntu-24.04`） | 检出 `VliceFan/honk` 的发布标签，按该标签的发布工作流安装 stable/nightly 和 Zig 0.14.1，交叉编译静态 aarch64 musl 核心并上传 `honk-core-aarch64-musl` Artifact |
| `build`（`ubuntu-24.04`） | 下载上面的 Artifact、更新 feeds、`make defconfig`、编译固件，校验后上传固件 Artifact 并发布 Release |

`honk` 关闭时两个 honk job 都会跳过，固件 job 不安装 honk 包。若启用 honk 后
`honk-ebpf` 或 `honk` 失败，固件 job 会跳过而不是生成一个缺少 honk 的镜像。

## 自动选择的 honk 构建

`honk-core` 每次从你的 honk 仓库所包含的上游发布标签源码重新编译，不下载第三方预编译二进制。
当前默认标签 `v0.1.0-beta.7` 对应提交 `f7415d0ac505e330cf22bda562719d396e6b9a26`；
你的 fork 原先没有同步标签，已于 2026-12-24 在该提交上补上同名标签。
构建特性与 honk 上游的 `full` 版本一致：

```text
ebpf,rprx,clash-api,native-ui,jemalloc
```

- `ebpf`：真实 TC/NFQUEUE 以及 packet/XDP/TUN 数据面；eBPF 对象在构建时从源码生成并嵌入。
- `native-ui`：Native API 内嵌 doona 与 doona-lite，默认监听 `0.0.0.0:9527`。
- `clash-api`：Clash 兼容 API，默认只监听 `127.0.0.1:9090`。
- `rprx`：VLESS/VMess 等所需协议支持；`jemalloc` 为 honk 上游 full 版的分配器。

`v0.1.0-beta.7` 早于 honk 后来的 `ci/build-musl.sh`，所以这里按该 tag 自带的
`.github/workflows/release.yml` 配方构建：stable 工具链装 aarch64 musl target，
nightly 编译 eBPF 对象，使用 `ci/zigcc`、`ci/zigcxx`、`ci/zig-bindgen-env` 和
Zig 0.14.1 交叉编译。工具链、eBPF nightly、bpf-linker 与 doona 的版本均读取检出源码中的
`rust-toolchain.toml`、`crates/honk-ebpf/rust-toolchain.toml` 与 `.github/ci/pins.env`。
执行 `cargo build` 时把 `GITHUB_REF` 临时设为 `refs/tags/v0.1.0-beta.7`，这样 build.rs
嵌进二进制的是 `v0.1.0-beta.7`，而不是 GitHub 宿主工作流的 `master`。
Artifact 里的 `SOURCE_TAG`、`SOURCE_SHA`、`HONK_VERSION`、`VERSION` 与 `SHA256SUMS`
记录本次来源与校验和。工作流从检出标签自动生成 apk 合法版本：
`v0.1.0-beta.7` → `0.1.0_beta7`（加 `PKG_RELEASE=1` 后即官方 feed 的 `0.1.0_beta7-r1`），
并验证编译出的二进制 `--version` 确实是 `honk-core v0.1.0-beta.7`。不再使用 `0.1.0` 或
`_git<sha>` 这类会导致版本比较错误的后缀。

## 编进内核的 honk 前提

`target/linux/taurus/config-6.18` 与 `configs/taurus.config` 显式打开了：

| 内核配置 | 用途 |
| --- | --- |
| `DEBUG_INFO`, `DEBUG_INFO_BTF`，关闭 `DEBUG_INFO_REDUCED` | 内核自带 BTF，供 honk 的 CO-RE eBPF 程序做重定位；由 `DWARVES/pahole` 生成 |
| `CGROUPS`, `CGROUP_BPF` | honk 将 socket 身份与 TCP `sock_ops` 程序挂到 root cgroup v2 |
| `BPF`, `BPF_SYSCALL`, `BPF_JIT` | eBPF 系统调用与 JIT |
| `NET_SCHED`, `NET_CLS_ACT`, `NET_XGRESS`, `NET_NS` | TC/TCX 程序挂载、`daens` 网络命名空间 |
| `XDP_SOCKETS` | XDP/AF_XDP 后端 |
| `NF_TABLES` 系列、`NETFILTER_NETLINK_QUEUE`、`VETH`、`TUN`、`NET_CLS_BPF`、`NET_ACT_BPF` | 内核模块随固件安装：nftables、NFQUEUE、veth、TUN、TC-BPF |

内核模块与运行时包由本地 `package/custom/honk` 声明并由 defconfig 自动选中：

```text
kmod-veth kmod-tun kmod-sched-core kmod-sched-bpf
kmod-nft-core kmod-nft-queue kmod-nfnetlink-queue kmod-nf-conntrack
v2ray-geoip v2ray-geosite
```

工作流不只看 `.config`：编译后会检查实际内核构建目录的 `.config`、`vmlinux`
是否含 `.BTF` 段，以及最终设备 rootfs 中是否有静态 aarch64 的
`/usr/bin/honk-core`、init 脚本、默认配置、LuCI 和 geo 数据。任一项不满足都会让
构建失败，避免产出「勾了 honk 但实际没数据面 / 没进固件」的镜像。

## 本地包布局

```text
package/custom/
├── honk/                 honk 包定义、procd init、UCI 配置、默认 config.dae
│   └── prebuilt/         工作流运行时写入 honk-core，不提交二进制
├── luci-app-honk/        honk 的 LuCI 页面
├── luci-lib-daeuniverse/ honk/dae 共用 LuCI 库及翻译
├── daeuniverse-feed/     官方签名 APK 源的公钥与 repositories.d 配置
├── vmlinux-btf-builtin/  在内置 BTF 内核上提供官方 honk 包依赖的 vmlinux-btf 虚拟包
└── THIRD-PARTY.md        运行时脚本与 LuCI 文件的来源说明
```

`feeds.conf.default` 已把 `rtl9617c` 源改为你的 `VliceFan/rtl9617c-packages`。该源内部
的模块 submodule 仍按它自己的 `.gitmodules` 拉取。honk 包本身不在该源里，由主仓库
的本地包目录和 honk job 提供。

## 固件内可持续升级

`package/custom/daeuniverse-feed` 会把官方公钥安装到
`/etc/apk/keys/daeuniverse.pem`，并安装
`/etc/apk/repositories.d/daeuniverse.list`，指向
`https://openwrt.daeuniverse.org/25.12/packages/aarch64_cortex-a53/packages.adb`。
该地址是 daeuniverse 官方签名的 apk 源；这里用未加 `@daeuniverse` 标签的普通仓库，
因为固件内置的 honk 是从 rootfs 安装的未标记包，LuCI 的升级 helper 执行的是
`apk upgrade honk ...`，普通仓库才能被它直接看到。固件没有安装 ImmortalWrt 自带的旧版
honk，因此不存在同名包抢占问题。

本固件的 honk 包版本、依赖与官方源当前发布的 `honk-0.1.0_beta7-r1.apk` 对齐；同时预装
`vmlinux-btf-builtin`（提供 `vmlinux-btf`）和 `libstdcpp`，保证以后官方发布更高版本时
`apk` 能直接替换成本地包依赖更完整的官方动态构建包。官方源与公钥配置在 sysupgrade
时通过 `/lib/upgrade/keep.d/daeuniverse-feed` 保留。

刷入后在 LuCI 的 **服务 → honk** 点 **Check for updates**，有新版本时再点 **Upgrade**。
当前官方 feed 最新就是 `0.1.0_beta7-r1`，与固件相同，所以刚刷入时显示“已是最新”是正常的；
等上游发布并上传更高版本（例如后续 beta）后，升级按钮会实际升级 honk、LuCI 页面及翻译，
并保留配置。上游仓库现在已经有一个 beta.8 的 Git tag，但尚未发布到官方 apk feed，
所以本固件按你指定的最新已发布版本 `v0.1.0-beta.7` 构建。

## 刷入后启用

为遵循 honk 上游的安全默认值，固件虽然已经安装 honk 和 doona，但服务默认不启动。
先用 LuCI 或 SSH 配好节点与路由，再启用：

```sh
uci set honk.config.enabled='1'
uci commit honk
/etc/init.d/honk start
```

默认配置位于 `/etc/honk/config.dae`，初始 `fallback: direct`，LAN 接口是 `br-lan`。
浏览器打开 `http://<光猫 LAN IP>:9527/`（默认一般是
`http://192.168.1.1:9527/`）创建管理员并配置节点。`/etc/honk/data/` 在 sysupgrade
时保留。服务状态、日志和配置入口在 LuCI 的 **服务 → honk**。首次部署前请确认
你有带外管理方式，并且不要把 9527 管理页暴露到 WAN。

honk 与 ImmortalWrt 的 dae 使用同一套 `dae0`、`daens` 与接口挂载，二者不要同时运行。

## 更新

- 在线更新 honk：LuCI 的 **服务 → honk → Check for updates → Upgrade** 会从已配置的
  官方签名源升级到新版本；不要只改 `VERSION` 或包名，那不会更新二进制。
- 重新编译更新：在 `VliceFan/honk` 同步上游的新发布标签后，手动运行工作流并把
  `honk_ref` 填成该标签（如 `v0.1.0-beta.8`）；工作流会据此自动生成合法 APK 版本。
- 当前默认构建仍对应 beta.7；只有上游正式发布 beta.8 后才建议把它设为默认并作为
  下一次重新编译的目标。
- 更新主树：把 `VliceFan/rtl9617c-immortalwrt` 与上游同步后，保持本页提到的本地包、
  kernel 配置片段与工作流步骤；新的内核版本需要重新核对 BTF/BPF 配置仍生效。
- 只重新编译固件而不重编 honk：手动运行工作流并把 `honk` 取消勾选；需要 honk 时保持勾选。
