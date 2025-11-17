# Maintainer: Karim Vergnes <me@thesola.io>

pkgname=intel-ipu6ep-camera-hal-git
_pkgname=ipu6-camera-hal
pkgver=r126.c933525
pkgrel=1
pkgdesc="Intel IPU6 camera HAL (Alder Lake)"
arch=('x86_64')
url="https://github.com/intel/ipu6-camera-hal"
license=('unknown')
depends=()
makedepends=('git' 'cmake')
provides=(ipu6-camera-hal)
conflicts=(intel-ipu6-camera-hal-git)
source=("git+${url}.git")
sha256sums=('SKIP')

pkgver() {
    cd $_pkgname
    printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

prepare() {
    cd $_pkgname
#    sed -i "s|-D_FORTIFY_SOURCE=2||" CMakeLists.txt
#    sed -i "s|<drm/i915_drm.h>|<libdrm/i915_drm.h>|" src/core/CameraBuffer.cpp
}

build() {
    cmake -B build -S "$_pkgname"       \
        -DCMAKE_BUILD_TYPE=Release      \
        -DIPU_VERSIONS="ipu6;ipu6ep;ipu6epmtl"             \
        -DUSE_PG_LITE_PIPE=ON           \
        -DCMAKE_INSTALL_PREFIX="/usr"   \
        -DBUILD_CAMHAL_ADAPTOR=ON \
        -DBUILD_CAMHAL_PLUGIN=ON \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_INSTALL_LIBDIR=lib \
	-DCMAKE_POLICY_VERSION_MINIMUM=3.5

    cmake --build build
}

package() {
    DESTDIR="$pkgdir" cmake --install build
    mkdir -p "$pkgdir/etc/ld.so.conf.d"
    #mv $pkgdir/usr/* "$pkgdir/usr"
    #mv $pkgdir/usr/etc/* "$pkgdir/etc"
    #rmdir "$pkgdir/usr" "$pkgdir/usr/etc"
    echo "/usr/lib/ipu_adl" > "$pkgdir/etc/ld.so.conf.d/intel-ipu6-camera-bin-adl.conf"
}
