pkgname=psmisc
pkgver=23.7
pkgrel=1
pkgdesc="Miscellaneous procfs tools"
arch=('x86_64')
url="https://gitlab.com/psmisc/psmisc"
license=('GPL-2.0-or-later')
groups=('base')
depends=('glibc')
source=(https://sourceforge.net/projects/psmisc/files/${pkgname}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(58c55d9c1402474065adae669511c191de374b0871eec781239ab400b907c327)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
