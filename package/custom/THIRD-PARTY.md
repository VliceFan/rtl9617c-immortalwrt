# honk 集成来源

`honk/` 的运行脚本、默认配置、LuCI 页面与 `luci-lib-daeuniverse/` 来自
[`daeuniverse/openwrt-packages`](https://github.com/daeuniverse/openwrt-packages)，
复制时上游提交为 `2feceaca37f9f54754a95a574a86220f508854ac`（2026-11-26）。
这些文件保留上游的 GPL-3.0-or-later / GPL-3.0 授权声明。

与原打包方式的主要差异：

- `honk/Makefile` 只封装本仓库 Actions 从 `VliceFan/honk` 源码编译出的静态
  aarch64 musl `honk-core`，不再依赖 `vmlinux-btf` 或外部预编译归档。
- 产物在每次工作流运行时重新编译 `honk-core`、eBPF 对象及内嵌的 doona UI。
- LuCI 页面与共享库保持原样，供 LuCI 中配置和启停 honk 使用。

`honk/src` 不提交到本仓库；工作流的独立 `honk` job 检出
[`VliceFan/honk`](https://github.com/VliceFan/honk) 并用其官方静态 musl
构建脚本 `ci/build-musl.sh` 编译。构建时固定工具链、doona 与 bpf-linker
版本，均读取该提交中的 `rust-toolchain.toml`、`crates/honk-ebpf/rust-toolchain.toml`
和 `.github/ci/pins.env`。
