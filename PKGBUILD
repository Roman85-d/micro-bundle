pkgname=micro-bundle
pkgver=1.0
pkgrel=1
pkgdesc="Micro editor and all its dependencies from local storage"
arch=('x86_64')
license=('custom')
# Мы перечисляем все файлы .zst как источники
source=(
    "micro-2.0.15-2-x86_64.pkg.tar.zst" 
    "filesystem-2025.10.12-1-any.pkg.tar.zst"            
    "iana-etc-20260425-1-any.pkg.tar.zst"          
    "tzdata-2026b-1-x86_64.pkg.tar.zst"
    "glibc-2.43+r22+g8362e8ce10b2-1-x86_64.pkg.tar.zst"  
    "linux-api-headers-6.19-1-x86_64.pkg.tar.zst"
    "hicolor-icon-theme-0.18-1-any.pkg.tar.zst"

)
sha256sums=('SKIP') # Для локальных пакетов проверку можно не делать

package() {
    # Этот цикл просто распаковывает содержимое всех пакетов в систему
    for f in "${source[@]}"; do
        # Распаковываем пакет, исключая метаданные pacman
        tar -I zstd -xvf "$srcdir/$f" -C "$pkgdir/" --exclude='.PKGINFO' --exclude='.INSTALL' --exclude='.MTREE' --exclude='.BUILDINFO'
    done
}
