#
# Signed daeuniverse APK repository used by honk's LuCI "Check for updates" /
# "Upgrade" buttons. This is configuration only; the packages themselves are
# fetched and verified by apk from https://openwrt.daeuniverse.org at runtime.
#
# $(CURDIR) is the buildroot root; resolve this package directory before includes.
PKG_DIR:=$(patsubst %/,%,$(dir $(abspath $(lastword $(MAKEFILE_LIST)))))

include $(TOPDIR)/rules.mk

PKG_NAME:=daeuniverse-feed
PKG_VERSION:=1.0.0
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/daeuniverse-feed
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=Signed daeuniverse APK repository for honk in-place upgrades
  URL:=https://openwrt.daeuniverse.org/
  DEPENDS:=+ca-bundle
  PKGARCH:=all
endef

define Package/daeuniverse-feed/description
  Installs the daeuniverse signing key and package repository configuration
  used by luci-app-honk's update check and upgrade actions. Only the package
  index is fetched during apk update; packages are downloaded and verified by
  apk when the user chooses to upgrade.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/daeuniverse-feed/install
	$(INSTALL_DIR) $(1)/etc/apk/keys
	$(INSTALL_DATA) $(PKG_DIR)/files/public-key.pem $(1)/etc/apk/keys/daeuniverse.pem
	$(INSTALL_DIR) $(1)/etc/apk/repositories.d
	$(INSTALL_CONF) $(PKG_DIR)/files/daeuniverse.list $(1)/etc/apk/repositories.d/daeuniverse.list
	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	printf '%s\n' '/etc/apk/keys/daeuniverse.pem' '/etc/apk/repositories.d/daeuniverse.list' > $(1)/lib/upgrade/keep.d/daeuniverse-feed
endef

$(eval $(call BuildPackage,daeuniverse-feed))
