# Maintainer: NotAProton <git@notaproton.me>

pkgname=boxes-dev-bin
pkgver=1.0.1144
pkgrel=1
_debver=1.0.1144-370
_deb_x86_64='pool/main/b/boxes-dev/boxes-dev_1.0.1144_amd64.deb'
_deb_aarch64='pool/main/b/boxes-dev/boxes-dev_1.0.1144_arm64.deb'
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
sha512sums_x86_64=('73e72515617737e857bc3f2f680c2dca30a6da75b9a7e4f224fdb4c9e1fda22bcc436bcf76374217d19ebccdf65f1758149bfa9737f99beba99bf85c826a94da')
sha512sums_aarch64=('fc2472558fd13a9c6eb982e83d6246a9d6b05aa450088102d0284b81f5c43d94ec6aeec0cfc5099001059c95dbed7ecaa2b46c67d6e2b2c53e87367fba416d80')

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
