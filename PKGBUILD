pkgname=libuv
pkgver=1.51.0
pkgrel=1
pkgdesc="Multi-platform support library with a focus on asynchronous I/O"
arch=('x86_64')
url="https://github.com/libuv/libuv"
license=(
    'MIT'
    'CC-BY-4.0'
    'ISC'
    'BSD-2-Clause'
)
depends=('glibc')
source=(https://dist.libuv.org/dist/v${pkgver}/${pkgname}-v${pkgver}.tar.gz)
sha256sums=(5f0557b90b1106de71951a3c3931de5e0430d78da1d9a10287ebc7a3f78ef8eb)

prepare() {
    cd ${pkgname}-v${pkgver}

    sh autogen.sh
}

build() {
    cd ${pkgname}-v${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-v${pkgver}

    make DESTDIR=${pkgdir} install
}
