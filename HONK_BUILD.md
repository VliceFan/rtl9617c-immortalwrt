# 在 GitHub Actions 编译带 honk 的 RTL9617C 固件

本仓库的 `Realtek Taurus ImmortalWrt Builder` 会把
[`VliceFan/honk`](https://github.com/VliceFan/honk) 的源码编成
静态 aarch64 musl 的 `honk-core`，再把它作为本地软件包装进 ImmortalWrt 固件。
固件主仓库使用 [`VliceFan/rtl9617c-packages`](https://github.com/VliceFan/rtl9617c-packages)
作为 `rtl9617c` 软件源。

## 启动构建

1. 打开仓库的 **Actions → Realtek Taurus ImmortalWrt Builder → Run workflow**。
2. 选择与你的光猫完全一致的 `profile`。`honk` 保持勾选（默认 `true`）；
   `honk_ref` 默认 `main`，也可填提交 SHA 或标签来固定 honk 版本。
3. `reuse_toolchain=true` 时优先复用工具链缓存；`upload_release=true` 时把固件发布到
   本仓库 Releases 并保留最近 3 个发布。

默认固件只保留 upnp 等常用基础增强，**不预装 frp / frpc 和 ZeroTier**（包括两者的 LuCI
与中文语言包）；`.github/required-packages.txt` 会阻止它们被默认配置或依赖意外带入。
如果以后确实需要，可在手动运行的 `extra_packages` 中同时填写对应的程序包与 LuCI 包。

当前仓库的 push / 默认手动触发使用 `youhua_pt1570_h10_cu_2p5g`（友华 PT1570-H10-CU
2.5G，Wi-Fi 6 + WFO + FXS）。**其他机型不要刷这个默认固件**；请从 Actions 手动运行
并选择实际机型。固件名会包含所选机型（例如 `...youhua_pt1570_h10_cu_2p5g...itb`），
刷机前请核对 Release 说明或 Artifact 名里的机型。

一次运行有三个 job：

| Job | 作用 |
| --- | --- |
| `honk-ebpf`（`ubuntu-24.04`） | 按 honk 上游 release 流程，用固定 nightly、`rust-src` 和官方 bpf-linker 源码编译 `legacy-tc` eBPF 对象并上传 Artifact；同时输出解析后的源码提交 SHA |
| `honk`（`ubuntu-24.04-arm`） | 检出 `VliceFan/honk`，用其 `ci/build-musl.sh` 在 Alpine 容器内原生编译静态 aarch64 musl 核心，上传 `honk-core-aarch64-musl` Artifact |
| `build`（`ubuntu-24.04`） | 下载上面的 Artifact、更新 feeds、`make defconfig`、编译固件，校验后上传固件 Artifact 并发布 Release |

`honk` 关闭时两个 honk job 都会跳过，固件 job 不安装 honk 包。若启用 honk 后
`honk-ebpf` 或 `honk` 失败，固件 job 会跳过而不是生成一个缺少 honk 的镜像。

## 自动选择的 honk 构建

`honk-core` 每次从你的 honk 仓库源码重新编译，不下载第三方预编译二进制。
构建特性与 honk 上游的 `full` 版本一致：

```text
ebpf,rprx,clash-api,native-ui,jemalloc
```

- `ebpf`：真实 TC/NFQUEUE 以及 packet/XDP/TUN 数据面；eBPF 对象在构建时从源码生成并嵌入。
- `native-ui`：Native API 内嵌 doona 与 doona-lite，默认监听 `0.0.0.0:9527`。
- `clash-api`：Clash 兼容 API，默认只监听 `127.0.0.1:9090`。
- `rprx`：VLESS/VMess 等所需协议支持；`jemalloc` 为 honk 上游 full 版的分配器。

它由 honk 的 `ci/build-musl.sh` 在 Alpine 3.24 内编译。工具链、eBPF  nightly、
bpf-linker 与 doona 的版本均读取检出提交中的 `rust-toolchain.toml`、
`crates/honk-ebpf/rust-toolchain.toml` 与 `.github/ci/pins.env`，不是本仓库另写的漂移版本。
Artifact 里的 `SOURCE_SHA`、`HONK_VERSION`、`VERSION` 与 `SHA256SUMS` 记录本次来源与校验和。
其中 apk 包版本使用合法的 `0.1.0`，完整的源码提交另存在 `SOURCE_SHA`，不会用无效的
`_git<sha>` 后缀冒充包版本。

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
└── THIRD-PARTY.md        运行时脚本与 LuCI 文件的来源说明
```

`feeds.conf.default` 已把 `rtl9617c` 源改为你的 `VliceFan/rtl9617c-packages`。该源内部
的模块 submodule 仍按它自己的 `.gitmodules` 拉取。honk 包本身不在该源里，由主仓库
的本地包目录和 honk job 提供，因此不会与上游 daeuniverse feed 的预编译 package 混用。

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

- 更新 honk：在 `VliceFan/honk` 的 `main` 有新提交后重新运行工作流，或在 `honk_ref`
  填入要验证的提交 SHA。
- 更新主树：把 `VliceFan/rtl9617c-immortalwrt` 与上游同步后，保持本页提到的本地包、
  kernel 配置片段与工作流步骤；新的内核版本需要重新核对 BTF/BPF 配置仍生效。
- 只重新编译固件而不重编 honk：手动运行工作流并把 `honk` 取消勾选；需要 honk 时保持勾选。
