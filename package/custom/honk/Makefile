#
# OpenWrt package: honk, built from the upstream release tag present in the
# VliceFan/honk fork by the "Build honk-core (aarch64 musl)" job.
#
# Unlike the daeuniverse package feed, this package consumes the static musl
# honk-core produced by the fork's own Alpine build. It does not use an
# OpenWrt-built shared binary or a vmlinux-btf package: the Taurus kernel in
# this repository is built with its own BTF.
#
# The init script, UCI defaults and sample configuration are taken from
# daeuniverse/openwrt-packages (GPL-3.0-or-later); see THIRD-PARTY.md.
# Package version 0.1.0_beta7-r1 and dependencies intentionally line up with
# the signed public daeuniverse feed so LuCI can upgrade to a newer release.
#
PKG_DIR:=$(patsubst %/,%,$(dir $(abspath $(lastword $(MAKEFILE_LIST)))))

include $(TOPDIR)/rules.mk

PKG_NAME:=honk
PKG_VERSION:=$(strip $(shell cat $(PKG_DIR)/prebuilt/VERSION 2>/dev/null))
ifeq ($(strip $(PKG_VERSION)),)
  PKG_VERSION:=0.1.0_beta7
endif
PKG_RELEASE:=1

PKG_LICENSE:=GPL-3.0-only
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

HONK_CORE:=$(PKG_DIR)/prebuilt/honk-core

define Package/honk
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=honk eBPF transparent proxy (v0.1.0-beta.7, full, static musl)
  URL:=https://github.com/VliceFan/honk
  LICENSE:=GPL-3.0-only
  # honk's real TC/NFQUEUE datapath needs the veth pair, tc-bpf classifiers,
  # nftables queue expressions and nfnetlink_queue. The geo packages provide
  # the initial geoip.dat / geosite.dat copies searched by honk.
  # libstdcpp + vmlinux-btf-builtin are not needed by this static binary, but
  # the official signed package built from the same tag declares them. Ship
  # both now so the first in-place upgrade to that package resolves cleanly.
  DEPENDS:=+libstdcpp +vmlinux-btf-builtin +kmod-veth +kmod-tun +kmod-sched-core +kmod-sched-bpf \
           +kmod-nft-core +kmod-nft-queue +kmod-nfnetlink-queue \
           +kmod-nf-conntrack +v2ray-geoip +v2ray-geosite
endef

define Package/honk/description
  honk is a transparent proxy engine with an eBPF datapath. This build comes
  from upstream tag v0.1.0-beta.7 in the VliceFan fork and enables the real TC/NFQUEUE and packet datapaths,
  the Clash and native APIs, the embedded doona and doona-lite dashboards,
  jemalloc and the rprx protocol support. It is a static aarch64 musl binary.
  The kernel built by this repository supplies BTF and the required cgroup,
  BPF and netfilter features.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
	@test -s "$(HONK_CORE)" || { \
		echo "honk: prebuilt honk-core is missing; the honk job must download its artifact first"; \
		exit 1; \
	}
	@readelf -h "$(HONK_CORE)" | grep -q 'AArch64' || { \
		echo "honk: prebuilt honk-core is not an aarch64 binary"; \
		file "$(HONK_CORE)"; \
		exit 1; \
	}
	@if readelf -l "$(HONK_CORE)" | grep -q 'program interpreter'; then \
		echo "honk: prebuilt honk-core is dynamically linked; expected static musl"; \
		exit 1; \
	fi
endef

define Package/honk/conffiles
/etc/config/honk
/etc/honk/config.dae
endef

# Preserve the user's start-at-boot choice when apk replaces a conffile.
define Package/honk/preinst
#!/bin/sh
[ -z "$${IPKG_INSTROOT}" ] || exit 0
enabled="$$(uci -q get honk.config.enabled)"
[ -z "$$enabled" ] || echo "$$enabled" > /tmp/honk-autostart
exit 0
endef

define Package/honk/postinst
#!/bin/sh
[ -z "$${IPKG_INSTROOT}" ] || exit 0
case "$$(uci -q get honk.config.enabled)" in
1|on|true|yes|enabled) /etc/init.d/honk restart ;;
esac
exit 0
endef

define Package/honk/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(HONK_CORE) $(1)/usr/bin/honk-core
	$(INSTALL_DIR) $(1)/usr/share/licenses/honk
	$(INSTALL_DATA) $(PKG_DIR)/prebuilt/LICENSE $(1)/usr/share/licenses/honk/LICENSE
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(PKG_DIR)/files/honk.init $(1)/etc/init.d/honk
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(PKG_DIR)/files/honk.config $(1)/etc/config/honk
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) $(PKG_DIR)/files/honk.uci-defaults $(1)/etc/uci-defaults/90-honk-autostart
	$(INSTALL_DIR) $(1)/etc/honk
	$(INSTALL_CONF) $(PKG_DIR)/files/config.dae $(1)/etc/honk/config.dae
	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	printf '%s\n' '/etc/honk/data/' > $(1)/lib/upgrade/keep.d/honk
	$(INSTALL_DIR) $(1)/usr/share/honk
	$(LN) ../v2ray/geoip.dat $(1)/usr/share/honk/geoip.dat
	$(LN) ../v2ray/geosite.dat $(1)/usr/share/honk/geosite.dat
endef

$(eval $(call BuildPackage,honk))
