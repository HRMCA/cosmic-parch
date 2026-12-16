pkgname=cosmic-parch
pkgver=1.0.0
pkgrel=1
pkgdesc="parch linux cosmic config"
arch=("any")
url="https://github.com/parchlinux"
license=("GPL")
depends=(
	"cosmic-comp"
	"cosmic-app-library"
	"cosmic-panel"
	"cosmic-applets"
	"cosmic-workspaces"
	"parch-wallpaper-forth-anniversary"
	"qt5ct"
	"qt6ct-kde"
)
options=(!strip !emptydirs)
source=("rootfs.zip")
sha256sums=('SKIP')

package() {
	install -dm755 ${pkgdir}/etc
	cp -r ${srcdir}/etc/* ${pkgdir}/etc
}
