include $(TOPDIR)/rules.mk
PKG_NAME:=greet
PKG_VERSION:=1.0
PKG_RELEASE:=1
include $(INCLUDE_DIR)/package.mk

define Package/greet
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Simple Greeting Program
endef

define Package/greet/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/greet $(1)/usr/bin/greet
endef

$(eval $(call BuildPackage,greet))

