pkgname=tinysparql
pkgver=3.9.2
pkgrel=1
pkgdesc="Low-footprint RDF triple store with SPARQL 1.1 interface"
arch=('x86_64')
url="https://tinysparql.org"
license=('GPL-2.0-or-late')
depends=(
    'avahi'
    'gcc-libs'
    'glib2'
    'glibc'
    'icu'
    'json-glib'
    'libsoup'
    'libstemmer'
    'libxml2'
    'sqlite'
)
makedepends=(
    'bash-completion'
    'dbus'
    'glib2-devel'
    'gobject-introspection'
    'meson'
    'python-asciidoc'
    'python-dbus-python'
    'python-gi-docgen'
    'python-pygobject3'
    'systemd'
    'vala'
)
source=(https://download.gnome.org/sources/tinysparql/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(14ce039024135e181022bcce4b1aad2e00377dd9c7d812b98391ccfc756dad8e)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -e "s/'generate'/&, '--no-namespace-dir'/"         \
        -e "/--output-dir/s/@OUTPUT@/&\/tinysparql-3.9.2/" \
        -i docs/reference/meson.build
}

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D man=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
