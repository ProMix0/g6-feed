#
# Copyright (C) 20xx TODO shit
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=g6-wifi-driver
PKG_RELEASE:=1

PKG_BUILD_PARALLEL:=1

#PKG_SOURCE_PROTO:=git
#PKG_SOURCE_URL:=https://github.com/jclehner/mtd-rw
#PKG_SOURCE_DATE:=2021-02-28
#PKG_SOURCE_VERSION:=e87767395a6d27380196702f5f7bf98e92774f3f
#EPKG_MIRROR_HASH:=984218d7a8e1252419c45ef313f23fb6e5edfa83088f68a4a356b795444ab381

#PKG_MAINTAINER:=Joseph C. Lehner <joseph.c.lehner@gmail.com>
#PKG_LICENSE=GPL-2.0
#PKG_LICENSE_FILES=LICENSE

include $(INCLUDE_DIR)/package.mk

define KernelPackage/g6-wifi-driver
	SUBMENU:=WTF TODO MENU
	TITLE:=G6 TODO TITLE
	FILES:=$(PKG_BUILD_DIR)/rtk_wifi6.ko
	AUTOLOAD:=$(call AutoProbe,rtk_wifi6)
# TODO correct DEPENDS
#	DEPENDS:=@!(TARGET_x86||TARGET_bcm27xx||TARGET_octeontx)
endef

define KernelPackage/g6-wifi-driver/description
	A kernel module that WAITS FOR IT'S DESCRIPTION.
endef

MAKE_OPTS:= \
	ARCH="$(LINUX_KARCH)" \
	CROSS_COMPILE="$(TARGET_CROSS)" \
	M="$(PKG_BUILD_DIR)"

# CONFIG_RTW_2_4G_DEV set to distinguish 2.4G chip (realtek shit)
MODULE_CONFIG :=	\
	CONFIG_RTLWIFI6=m	\
	CONFIG_RTL8852CE=y	\
	CONFIG_RTL8852DE=y	\
	CONFIG_RTL8832BR=y	\
	CONFIG_RTL8192XB=y	\
	CONFIG_RTW_FW_BUILTIN=y	\
	CONFIG_RTW_80211W_SUPPORT=y \
	CONFIG_RTW_2_4G_DEV="0001:00:01.0"

define KernelPackage/g6-wifi-driver/install
	$(INSTALL_DIR) $(1)/etc/conf
	$(CP) -r $(PKG_BUILD_DIR)/platform/mips_98d/rtl* $(1)/etc/conf/
endef

define Build/Compile
	$(MAKE) -C "$(LINUX_DIR)" $(PKG_JOBS) \
			$(MAKE_OPTS) \
			V=12 \
			$(MODULE_CONFIG) \
			modules
endef

$(eval $(call KernelPackage,g6-wifi-driver))
