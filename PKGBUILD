# Maintainer: Anton Filimonov <anton.filimonov@gmail.com>

pkgname=klogg
pkgver=22.06
_subversion=0.1289
pkgrel=4
pkgdesc="A multi-platform GUI application that helps browse and search through long and complex log files. It is designed with programmers and system administrators in mind and can be seen as a graphical, interactive combination of grep, less, and tail"
arch=('x86_64')
url='https://klogg.filimonov.dev'
license=('GPL3')
provides=('klogg')
conflicts=('klogg')
depends=('qt5-base' 'hicolor-icon-theme' 'hyperscan' 'xxhash' 'uchardet' 'tbb')
makedepends=('cmake' 'git')

source=("${pkgname}-${pkgver}.tar.gz::https://github.com/variar/klogg/archive/refs/tags/v${pkgver}.tar.gz"
        "https://github.com/variar/klogg/releases/download/v${pkgver}/${pkgname}-${pkgver}.${_subversion}.deps.tar.gz"
        "crash_handler.patch"
        "qt6_karchive.patch"
        "maddy_cstdint.patch"
        "robin_hood_cstdint.patch"
        "qt6_operator_conflict_final.patch")
sha256sums=('a6a68b45d828a0de34572a77a25cb0bac7ce15f7e0328b4f4dae573b990e3970'
            'c9316454cbca126ee7fb55dd7b3af5bab92a914ec4df950fcf7c435a2f2c8276'
            '653ad64febd55ee1b62c4604ecf7ac43574f81ca55f7d672a339c02114661be6'
            '606ec346a361dfe4e4cf9743df43c8897677553d9b2d028af157b2220e580bfc'
            '58c0a5afca26f208c5858a7f9b6bccab6eae27cb0a32d646317ff6b9ac092e0e'
            'f868ef9f51c99c2bef1cea7e5ffcd7a61c94a0fb7b75c81ff21b94a0f8b26e04'
            'fb7418d802c26e4caa07e7af6b5699ca96cdf0479e4e6aa8b5f898b58e6a8e32')

prepare() {
    patch -p0 --input="${srcdir}/crash_handler.patch"
    patch -p0 --input="${srcdir}/qt6_karchive.patch"
    patch -p0 --input="${srcdir}/qt6_operator_conflict_final.patch"
}

build() {
    KLOGG_VERSION=${pkgver}.${_subversion} \
    cmake \
        -B "${pkgname}-${pkgver}/build" \
        -S "${pkgname}-${pkgver}" \
        -DCMAKE_BUILD_TYPE='RelWithDebugInfo' \
        -DCMAKE_INSTALL_PREFIX='/usr' \
        -DCPM_USE_LOCAL_PACKAGES=ON \
        -DCPM_SOURCE_CACHE=${srcdir}/cpm_cache \
        -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
        -DWARNINGS_AS_ERRORS=OFF \
        -DKLOGG_USE_SENTRY=OFF \
        -DKLOGG_BUILD_TESTS=OFF

    # Apply maddy cstdint patch to CPM cache after cmake downloads dependencies
    if [ -d "${srcdir}/cpm_cache/maddy" ]; then
        cd "${srcdir}/cpm_cache/maddy"
        maddy_dir=$(find . -maxdepth 1 -type d -name "*" | grep -v "^\.$" | head -1)
        if [ -n "$maddy_dir" ]; then
            cd "$maddy_dir"
            patch -p1 < "${srcdir}/maddy_cstdint.patch"
            cd "${srcdir}"
        fi
    fi

    # Apply robin_hood cstdint patch to CPM cache 
    if [ -d "${srcdir}/cpm_cache/robin_hood" ]; then
        cd "${srcdir}/cpm_cache/robin_hood"
        robin_hood_dir=$(find . -maxdepth 1 -type d -name "*" | grep -v "^\.$" | head -1)
        if [ -n "$robin_hood_dir" ]; then
            cd "$robin_hood_dir"
            patch -p1 < "${srcdir}/robin_hood_cstdint.patch"
            cd "${srcdir}"
        fi
    fi

    make -C "${pkgname}-${pkgver}/build" klogg
}

package() {
    make -C "${pkgname}-${pkgver}/build" DESTDIR="$pkgdir" install
    install -D -m644 "${pkgname}-${pkgver}/COPYING" -t "${pkgdir}/usr/share/licenses/${pkgname}"
}
