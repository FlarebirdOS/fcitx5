pkgname=fcitx5
pkgver=5.1.16
_dictver=20121020
pkgrel=1
pkgdesc="Next generation of fcitx"
arch=('x86_64')
url="https://github.com/fcitx/fcitx5"
license=('LGPL-2.1-or-later AND Unicode-DFS-2016')
groups=('fcitx5-im')
depends=(
    'cairo'
    'enchant'
    'gdk-pixbuf'
    'iso-codes'
    'json-c'
    'libglvnd'
    'libxkbcommon-x11'
    'libxkbfile'
    'pango'
    'systemd'
    'wayland'
    'xcb-imdkit'
    'xcb-util-wm'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'git'
    'ninja'
    'wayland-protocols'
)
backup=(etc/profile.d/fcitx5.sh)
source=(git+https://github.com/fcitx/fcitx5.git#tag=${pkgver}
    https://download.fcitx-im.org/data/en_dict-${_dictver}.tar.gz
    fcitx5.sh)
noextract=(en_dict-${_dictver}.tar.gz)
sha256sums=(df21bedf68026f2b6519f0c112e56d73ea9004f449c036b19e3b74cd1a8a63cc
    c44a5d7847925eea9e4d2d04748d442cd28dd9299a0b572ef7d91eac4f5a6ceb
    4c20cb584828b5dde930e675423e000e2f24054b91217d60b503cbdb7bc001a6)

prepare() {
    cd ${pkgname}

    mv ${srcdir}/en_dict-${_dictver}.tar.gz src/modules/spell/en_dict-${_dictver}.tar.gz

    # grep to make sure the version is correct
    grep "SPELL_EN_DICT_VER ${_dictver}" src/modules/spell/CMakeLists.txt
}

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_INSTALL_SYSCONFDIR=/etc
        -D BUILD_SHARED_LIBS=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    install -pm 644 -D ${srcdir}/fcitx5.sh ${pkgdir}/etc/profile.d/fcitx5.sh
}
