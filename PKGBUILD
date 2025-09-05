pkgname=libfontenc
pkgver=1.1.8
pkgrel=1
pkgdesc="X11 font encoding library"
arch=('x86_64')
url="https://gitlab.freedesktop.org/xorg/lib/libfontenc"
license=('MIT')
depends=(
    'glibc'
    #'xorg-fonts-encodings'
    'zlib'
)
makedepends=(
    'pkgconf'
    'xorgproto'
    'xorg-util-macros'
)
source=(https://www.x.org/pub/individual/lib/libfontenc-${pkgver}.tar.xz)
sha256sums=(7b02c3d405236e0d86806b1de9d6868fe60c313628b38350b032914aa4fd14c6)

build() {
    cd libfontenc-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libfontenc-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libfontenc-${pkgver}

    make DESTDIR=${pkgdir} install
}

