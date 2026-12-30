# Original AUR maintainers:
# Guillaume Meunier <guillaume.meunier@centraliens.net>
# Maintainer: Jappe02 <Jappe00001@gmail.com>
# Contributor: Sapphire <imsapphire0@gmail.com>
pkgbase=wivrn-server
pkgname=(
	wivrn-server
	lib32-wivrn-server
)
pkgver=26.11
pkgrel=2
pkgdesc="A wireless Monado-based OpenXR runtime for standalone headsets."
arch=(x86_64)
url="https://github.com/WiVRn/WiVRn"
license=("GPL-3.0-or-later")

_depends_server=(
	"avahi"
	"boost-libs"
	"cairo"
	"ffmpeg"
	"glib2"
	"glibc"
	"libarchive"
	"libbsd"
	"libgcc"
	"libgl"
	"libnotify"
	"libpipewire"
	"libpng"
	"librsvg"
	"libstdc++"
	"libx11"
	"libxcb"
	"openssl"
	"systemd-libs"
	"vulkan-icd-loader"
	"x264"
)

_depends_lib32_server=(
	"lib32-gcc-libs"
	"lib32-glibc"
	"lib32-libglvnd"
	"lib32-vulkan-icd-loader"
)

depends=(${_depends_server[@]} ${_depends_lib32_server[@]})

makedepends=(
	# Shared
	"boost"
	"cmake"
	"git"
	"glib2-devel"
	"ninja"
	"nlohmann-json"
	"vulkan-headers"

	# Server
	"cli11"
	"eigen"
	"libdrm"
	"libxrandr"
)

source=("$pkgname-$pkgver.tar.gz::https://github.com/WiVRn/WiVRn/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('8f600e7a54b9ffe3d9ff0e0800d69359bbbb80d577bf7ca2619e79df2c3083d6')

build() {
	cd "WiVRn-$pkgver"

	cmake -B build-server . \
	-G Ninja \
	-DGIT_TAG=v${pkgver} \
	-DCMAKE_BUILD_TYPE=Release \
	-DCMAKE_INSTALL_PREFIX="/usr" \
	-DWIVRN_BUILD_SERVER=ON \
	-DWIVRN_BUILD_SERVER_LIBRARY=ON \
	-DWIVRN_BUILD_CLIENT=OFF \
	-DWIVRN_BUILD_DASHBOARD=OFF \
	-DWIVRN_BUILD_WIVRNCTL=OFF \
	-DWIVRN_BUILD_DISSECTOR=OFF \
	-DWIVRN_BUILD_TEST=OFF \
	-DWIVRN_OPENXR_MANIFEST_TYPE=relative \
	-DWIVRN_USE_PIPEWIRE=ON \
	-DWIVRN_USE_VAAPI=ON \
	-DWIVRN_USE_NVENC=ON \
	-DWIVRN_USE_VULKAN_ENCODE=ON \
	-DWIVRN_USE_X264=ON \
	-DOVR_COMPAT_SEARCH_PATH=/opt/xrizer:/opt/opencomposite:/opt/VapoR \
	-DWIVRN_FEATURE_STEAMVR_LIGHTHOUSE=ON \
	-Wno-dev

	# 32-bit build
	PKG_CONFIG_PATH="/usr/lib32/pkgconfig" cmake -B build-server-32 -S . \
	-G Ninja \
	-DGIT_TAG=v${pkgver} \
	-DCMAKE_C_FLAGS="-m32" \
	-DCMAKE_CXX_FLAGS="-m32" \
	-DCMAKE_BUILD_TYPE=Release \
	-DCMAKE_INSTALL_PREFIX="/usr" \
	-DCMAKE_INSTALL_LIBDIR="lib32" \
	-DWIVRN_BUILD_SERVER=OFF \
	-DWIVRN_BUILD_SERVER_LIBRARY=ON \
	-DWIVRN_BUILD_CLIENT=OFF \
	-DWIVRN_BUILD_DASHBOARD=OFF \
	-DWIVRN_BUILD_WIVRNCTL=OFF \
	-DWIVRN_BUILD_DISSECTOR=OFF \
	-DWIVRN_BUILD_TEST=OFF \
	-DWIVRN_OPENXR_MANIFEST_TYPE=relative \
	-DWIVRN_OPENXR_MANIFEST_ABI=ON \
	-DVulkan_LIBRARY=/usr/lib32/libvulkan.so \
	-DVulkan_INCLUDE_DIR=/usr/include \
	-GNinja \
	-Wno-dev

	cmake --build build-server
	cmake --build build-server-32
}

package_wivrn-server() {
	provides=("openxr-runtime")
	depends=(${_depends_server[@]})
	optdepends=(
		"opencomposite: OpenVR to OpenXR translation layer"
		"xrizer: Another OpenVR to OpenXR translation layer"
		"vapor-openvr: Yet another OpenVR to OpenXR translation layer"
	)
	install="wivrn-server.install"

	cd "WiVRn-$pkgver"
	DESTDIR="$pkgdir" cmake --install build-server

	# WiVRn is managed exclusively by JappeOS.
    rm -f "$pkgdir/usr/lib/systemd/user/wivrn.service"

    # Do not allow D-Bus activation of the backend.
    rm -f "$pkgdir/usr/share/dbus-1/services/io.github.wivrn.Server.service"

    # Do not install desktop autostart entries.
    rm -f "$pkgdir/etc/xdg/autostart/wivrn.desktop"

	mkdir -p $pkgdir/usr/lib/environment.d
	echo PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1 > $pkgdir/usr/lib/environment.d/wivrn.conf
}

package_lib32-wivrn-server() {
	provides=("lib32-openxr-runtime")
	depends=(${_depends_lib32_server[@]} "wivrn-server=${pkgver}-${pkgrel}")
	optdepends=(
		"lib32-xrizer: OpenVR to OpenXR translation layer"
	)

	cd "WiVRn-$pkgver"
	DESTDIR="$pkgdir" cmake --install build-server-32
}
