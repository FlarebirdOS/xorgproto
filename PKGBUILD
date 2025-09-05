pkgname=xorgproto
pkgver=2024.1
pkgrel=1
pkgdesc="combined X.Org X11 Protocol headers"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=(
    'BSD-2-Clause'
    'HPND'
    'HPND-sell-variant'
    'ICU'
    'MIT'
    'MIT-open-group'
    'SGI-B-2.0'
    'SMLNJ'
    'X11'
    'X11-distribute-modifications-variant'
)
makedepends=(
    'xorg-util-macros'
    'meson'
)
source=(https://xorg.freedesktop.org/archive/individual/proto/${pkgname}-${pkgver}.tar.xz)
sha256sums=(372225fd40815b8423547f5d890c5debc72e88b91088fbfb13158c20495ccb59)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}

    mv ${pkgdir}/usr/share/doc/xorgproto{,-${pkgver}}

    rm -f ${pkgdir}/usr/include/X11/extensions/apple*
    rm -f ${pkgdir}/usr/share/pkgconfig/applewmproto.pc
}
