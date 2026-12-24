# honk / daeuniverse feed 集成来源

`honk/` 的运行脚本、默认配置、LuCI 页面与 `luci-lib-daeuniverse/` 来自
[`daeuniverse/openwrt-packages`](https://github.com/daeuniverse/openwrt-packages)，
复制时上游提交为 `2feceaca37f9f54754a95a574a86220f508854ac`（2026-11-26）。
这些文件保留上游的 GPL-3.0-or-later / GPL-3.0 授权声明。

与原打包方式的主要差异：

- `honk/Makefile` 只封装本仓库 Actions 从 `VliceFan/honk` 源码编译出的静态
  aarch64 musl `honk-core`，不下载外部预编译归档；本地包版本与官方 feed 的
  `0.1.0_beta7-r1` 对齐。
- 产物在每次工作流运行时重新编译 `honk-core`、eBPF 对象及内嵌的 doona UI。
- LuCI 页面与共享库保持原样，供 LuCI 中配置和启停 honk 使用。
- `daeuniverse-feed/files/public-key.pem` 是
  `https://openwrt.daeuniverse.org/public-key.pem` 的官方签名公钥（与
  `daeuniverse/openwrt-packages@cfed668a3f8b93eccc833f00c80bc9b5620f6d98` 的
  `keys/public-key.pem` 一致），用于验证运行期从官方源下载的 APK。
- `vmlinux-btf-builtin/Makefile` 复制自同一上游提交；它只提供空的
  `vmlinux-btf` 虚拟依赖，让本固件的内置 BTF 内核可以承接官方动态 honk 包的升级。

`honk/src` 不提交到本仓库；工作流的独立 `honk` job 从
[`VliceFan/honk`](https://github.com/VliceFan/honk) 检出上游发布标签
`v0.1.0-beta.7`（提交 `f7415d0ac505e330cf22bda562719d396e6b9a26`）并用官方静态 musl
构建脚本 `ci/build-musl.sh` 编译。构建时固定工具链、doona 与 bpf-linker
版本，均读取该提交中的 `rust-toolchain.toml`、`crates/honk-ebpf/rust-toolchain.toml`
和 `.github/ci/pins.env`。
