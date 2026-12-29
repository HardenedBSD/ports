PORTNAME=	keepassxc
DISTVERSION=	2.8.0
CATEGORIES=	security
MASTER_SITES=	https://github.com/keepassxreboot/keepassxc/releases/download/${DISTVERSION}/
DISTNAME=	${PORTNAME}-${DISTVERSION}-src

MAINTAINER=	lwhsu@FreeBSD.org
COMMENT=	KeePass Cross-platform Community Edition
WWW=		https://keepassxc.org

LICENSE=	APACHE20 BSD3CLAUSE CC0-1.0 GPLv2 GPLv3 LGPL21 LGPL3 MIT \
		NOKIA-LGPL-EXCEPTION
LICENSE_COMB=	multi
LICENSE_NAME_NOKIA-LGPL-EXCEPTION=	Nokia Qt LGPL Exception version 1.1
LICENSE_FILE_NOKIA-LGPL-EXCEPTION=	${WRKSRC}/LICENSE.NOKIA-LGPL-EXCEPTION
LICENSE_PERMS_NOKIA-LGPL-EXCEPTION=	dist-mirror dist-sell pkg-mirror \
					pkg-sell auto-accept

BUILD_DEPENDS=	asciidoctor:textproc/rubygem-asciidoctor
LIB_DEPENDS=	libbotan-3.so:security/botan3 \
		libpcsclite.so:devel/pcsc-lite \
		libqrencode.so:graphics/libqrencode \
		libxkbcommon.so:x11/libxkbcommon

<<<<<<< HEAD
USE_HARDENING=	safestack

PAGEEXEC_DISABLE=	bin/keepassxc
MPROTECT_DISABLE=	bin/keepassxc

FLAVORS=	default lite
FLAVOR?=	${FLAVORS:[1]}
lite_PKGNAMESUFFIX=	-lite

USES=		cmake compiler:c++17-lang cpe desktop-file-utils minizip \
		pkgconfig qt:5 readline shared-mime-info tar:xz xorg
=======
USES=		cmake compiler:c++20-lang cpe desktop-file-utils minizip \
		pkgconfig qt:6 readline shared-mime-info tar:xz xorg
>>>>>>> rad/freebsd/main

USE_QT=		base svg tools:build
USE_XORG=	x11 xi xtst

CMAKE_OFF=	KPXC_FEATURE_UPDATES

CONFLICTS_INSTALL=	keepassx keepassx-0.* keepassx2 keepassxc276

WRKSRC=		${WRKDIR}/${DISTNAME:S/-src//}

<<<<<<< HEAD
OPTIONS_DEFINE=		AUTOTYPE BROWSER FDOSECRETS KEESHARE NETWORKING \
			PASSKEYS SSHAGENT TEST YUBIKEY
OPTIONS_DEFAULT=	AUTOTYPE BROWSER FDOSECRETS KEESHARE NETWORKING \
			PASSKEYS SSHAGENT
.if ${FLAVOR:U} == lite
OPTIONS_EXCLUDE:=	AUTOTYPE BROWSER FDOSECRETS KEESHARE NETWORKING SSHAGENT
.endif

OPTIONS_EXCLUDE_FreeBSD_13=	YUBIKEY
OPTIONS_EXCLUDE_FreeBSD_14=	YUBIKEY
=======
OPTIONS_DEFINE=		BROWSER FDOSECRETS NETWORKING SSHAGENT TEST
OPTIONS_DEFAULT=	BROWSER FDOSECRETS NETWORKING SSHAGENT
>>>>>>> rad/freebsd/main
OPTIONS_SUB=		yes

BROWSER_DESC=		Browser integration and passkeys with KeePassXC-Browser
FDOSECRETS_DESC=	freedesktop.org secrets service support
NETWORKING_DESC=	Networking support (e.g. for downloading website icons)
SSHAGENT_DESC=		SSH agent support

BROWSER_CMAKE_BOOL=	KPXC_FEATURE_BROWSER

FDOSECRETS_CMAKE_BOOL=	KPXC_FEATURE_FDOSECRETS

NETWORKING_CMAKE_BOOL=	KPXC_FEATURE_NETWORK

SSHAGENT_CMAKE_BOOL=	KPXC_FEATURE_SSHAGENT

TEST_CMAKE_BOOL=	WITH_GUI_TESTS WITH_TESTS
TEST_TEST_TARGET=	test

.include <bsd.port.mk>
