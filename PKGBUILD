# Maintainer: NotAProton <git@notaproton.me>

pkgname=boxes-dev-bin
pkgver=1.0.1139
pkgrel=1
_debver=1.0.1139-366
_deb_x86_64='pool/main/b/boxes-dev/boxes-dev_1.0.1139_amd64.deb'
_deb_aarch64='pool/main/b/boxes-dev/boxes-dev_1.0.1139_arm64.deb'
pkgdesc='Cloud dev environments for agentic coding (boxes.dev desktop app)'
arch=('x86_64' 'aarch64')
url='https://boxes.dev'
license=('LicenseRef-proprietary')
depends=(
  'alsa-lib'
  'at-spi2-core'
  'gcc-libs'
  'gtk3'
  'hicolor-icon-theme'
  'libcups'
  'libglvnd'
  'libnotify'
  'libsecret'
  'libx11'
  'libxkbcommon'
  'libxss'
  'libxtst'
  'mesa'
  'nss'
  'util-linux-libs'
  'xdg-utils'
)
optdepends=(
  'org.freedesktop.secrets: store credentials in a system keyring'
)
provides=('boxes-dev')
conflicts=('boxes-dev')
options=('!strip' '!debug')
source_x86_64=("${pkgname}-${pkgver}-${pkgrel}-x86_64.deb::https://deploy.boxes.dev/desktop/linux/apt/${_deb_x86_64}")
source_aarch64=("${pkgname}-${pkgver}-${pkgrel}-aarch64.deb::https://deploy.boxes.dev/desktop/linux/apt/${_deb_aarch64}")
noextract=(
  "${pkgname}-${pkgver}-${pkgrel}-x86_64.deb"
  "${pkgname}-${pkgver}-${pkgrel}-aarch64.deb"
)
sha512sums_x86_64=('c473a8c265c75b41eba3c390cc18e460133dcdfbb8654333cd3aafc9c1060a11ecee37c3b906cd6be3fa90ecce629decaca9e0e42a7ac43d405917efb50bc270')
sha512sums_aarch64=('66f9f5d7e799ea4e9f28791d6247c64a6377e1580c660b9ad17552fb60107559b230646fc5865383a36378890b9132630068f1e1ffc2520b764bb0e625dbffce')

prepare() {
  rm -rf "${srcdir}/deb-extract"
  mkdir -p "${srcdir}/deb-extract"
  bsdtar -xf "${srcdir}/${pkgname}-${pkgver}-${pkgrel}-${CARCH}.deb" -C "${srcdir}/deb-extract"
}

package() {
  local data_tar=("${srcdir}"/deb-extract/data.tar.*)
  bsdtar --no-same-owner -xf "${data_tar[0]}" -C "${pkgdir}"

  rm -rf "${pkgdir}/usr/share/doc"

  install -d "${pkgdir}/usr/bin"
  ln -s "/opt/Boxes.dev/boxes-dev" "${pkgdir}/usr/bin/boxes-dev"

  install -Dm644 "${pkgdir}/opt/Boxes.dev/LICENSE.electron.txt" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.electron.txt"
  install -Dm644 "${pkgdir}/opt/Boxes.dev/LICENSES.chromium.html" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSES.chromium.html"
}
