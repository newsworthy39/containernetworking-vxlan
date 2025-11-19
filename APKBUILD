# Maintainer: newsworthy39 <newsworthy39@github.com>
pkgname=containernetworking-vxlan
pkgver=1.0.0
pkgrel=1
pkgdesc="containernetworking-vxlan is a conternetnetwork-binary for the CNI-controlplane."
url="https://github.com/newsworthy39/containernetworking-vxlan"
arch="all"
license="MIT"
depends=""
makedepends="containerd"
source="$pkgname"
options="!check"
builddir="."
install="$pkgname.post-install $pkgname.post-deinstall"

#build() {
#    go build -o "$builddir/$pkgname" .
#}

package() {
    install -Dm755 "opt/cni/bin/vxlan6" "$pkgdir/usr/lib/cni/vxlan6"
}

sha512sums="
2d043da0ce47bbdd3c2843806362a03620b5828ac7598373cc23d91c5933c80b59446de2de35606a678ff6313cd38af6191f72d9b6f58f3cf97a98892f2617d8  cniplugincloudflare
"
