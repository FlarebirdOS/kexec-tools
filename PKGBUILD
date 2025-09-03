pkgname=kexec-tools
pkgver=2.0.31
pkgrel=1
pkgdesc="Load another kernel from the currently executing Linux kernel"
arch=('x86_64')
url="https://kernel.org/pub/linux/utils/kernel/kexec/"
license=('GPL-2.0-or-later')
depends=(
    'xz'
    'zlib'
    'zstd'
)
source=(https://git.kernel.org/pub/scm/utils/kernel/kexec/kexec-tools.git/snapshot/${pkgname}-${pkgver}.tar.gz)
sha256sums=(1d384f31df36492188a964e599a36abda6cd8435580616aced2dc6ca5dbc355c)

prepare() {
    cd ${pkgname}-${pkgver}

    ./bootstrap
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --without-lzma
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -D -m644 kexec/kexec.8 ${pkgdir}/usr/share/man/man8/kexec.8
}
