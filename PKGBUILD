# Maintainer: NotAProton <git@notaproton.me>

pkgname=boxes-dev-bin
pkgver=1.0.1165
pkgrel=1
_debver=1.0.1165-1058
_deb_x86_64='pool/main/b/boxes-dev/boxes-dev_1.0.1165_amd64.deb'
_deb_aarch64='pool/main/b/boxes-dev/boxes-dev_1.0.1165_arm64.deb'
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
sha512sums_x86_64=('60f254b4b4dc9793a669d97530aaaccd1d6bf388fec16dbf6df2aee48fc8dff79b6518c666cc918e988aa041612d35e4508105fa749ee99dfef4546df532dd6d')
sha512sums_aarch64=('f07dcd4f3db26514046edcc989ba1233e5c5a9c3d00acf3f4364ea06cdd25a5361ce2da89031495050c3e47c5ecb9f823a679408d09793b1f15bba71a59633b1')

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
