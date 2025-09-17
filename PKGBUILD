pkgname=appstream-glib
pkgver=0.8.3
pkgrel=1
pkgdesc="Objects and methods for reading and writing AppStream metadata"
arch=('x86_64')
url="https://people.freedesktop.org/~hughsient/appstream-glib"
license=('LGPL-2.1-or-later')
depends=(
    'cairo'
    'curl'
    'fontconfig'
    'freetype2'
    'gcc-libs'
    'gdk-pixbuf'
    'glib2'
    'glibc'
    'gtk3'
    'json-glib'
    'libarchive'
    'libyaml'
    'pacman'
    'pango'
    'util-linux-libs'
)
makedepends=(
    'gobject-introspection'
    'gperf'
    'gtk-doc'
    'meson'
)
source=(http://people.freedesktop.org/~hughsient/appstream-glib/releases/${pkgname}-${pkgver}.tar.xz)
sha256sums=(84754064c560fca6e1ab151dc64354fc235a5798f016b91b38c9617253a8cf11)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D alpm=true
        -D gtk-doc=true
        -D rpm=false
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}

    rm -r ${pkgdir}/usr/share/installed-tests
}
