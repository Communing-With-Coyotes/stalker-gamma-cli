# Maintainer: (your name) <(your email)>
#
# TODO: Future improvement — add dotnet-sdk to makedepends and run the full
#       build pipeline in build() for a self-building PKGBUILD. This would
#       require: dotnet-sdk, curl, tar, xz, python3, pip, and the project's
#       Makefile at build/linux/Makefile.
#       Current approach packages a pre-built binary from build/linux/build/stalker-gamma-cli/

BUILDDIR="${startdir}/build/linux/build/stalker-gamma-cli"

pkgname=stalker-gamma-cli-bin
pkgver=1.35.0
pkgrel=1
pkgdesc='CLI to install Stalker Anomaly and the GAMMA mod pack'
arch=('x86_64')
url='https://github.com/FaithBeam/stalker-gamma-cli'
license=('GPL-3.0-or-later')
depends=('unzip')
options=(!strip)

package() {
    # Install main binary and native libraries from local build output
    install -Dm755 "${BUILDDIR}/stalker-gamma" "${pkgdir}/usr/lib/stalker-gamma-cli/stalker-gamma"
    install -Dm644 "${BUILDDIR}/libcurl-impersonate.so" "${pkgdir}/usr/lib/stalker-gamma-cli/libcurl-impersonate.so"
    install -Dm644 "${BUILDDIR}/libgit2-3f4182d.so" "${pkgdir}/usr/lib/stalker-gamma-cli/libgit2-3f4182d.so"
    install -Dm644 "${BUILDDIR}/cacert.pem" "${pkgdir}/usr/lib/stalker-gamma-cli/cacert.pem"
    install -Dm644 "${BUILDDIR}/README.md" "${pkgdir}/usr/lib/stalker-gamma-cli/README.md"

    # Install resources directory (7zz, cloudscraper)
    install -dm 755 "${pkgdir}/usr/lib/stalker-gamma-cli/resources"
    install -Dm755 "${BUILDDIR}/resources/7zz" "${pkgdir}/usr/lib/stalker-gamma-cli/resources/7zz"
    install -Dm755 "${BUILDDIR}/resources/cloudscraper" "${pkgdir}/usr/lib/stalker-gamma-cli/resources/cloudscraper"

    # Create symlink in PATH
    install -dm 755 "${pkgdir}/usr/bin"
    ln -s /usr/lib/stalker-gamma-cli/stalker-gamma "${pkgdir}/usr/bin/stalker-gamma"
}
