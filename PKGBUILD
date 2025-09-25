pkgname=netpbm
pkgver=10.86.47
pkgrel=1
pkgdesc="A toolkit for manipulation of graphic images"
arch=('x86_64')
url="http://netpbm.sourceforge.net/"
license=(
    'Artistic-1.0'
    'GPL-2.0-only'
    'LGPL-2.0-only'
    'MIT'
)
depends=(
    'bash'
    'gcc-libs'
    'glibc'
    'jbigkit'
    'libjpeg-turbo'
    'libpng'
    'libtiff'
    'libxml2'
    'perl'
    'zlib'
)
source=(https://downloads.sourceforge.net/project/netpbm/super_stable/${pkgver}/${pkgname}-${pkgver}.tgz
    netpbm-CAN-2005-2471.patch
    netpbm-security-code.patch
    netpbm-security-scripts.patch
    reproducible-man-gzip.patch)
sha256sums=(4c7575dc0f38521e75917438835f19c07651523fa87f6d63492fa2a97d1ab21f
    7348274b72b8285add042d0f45d124c9833206ee3440bd1846cfc792b9b4d5e5
    698645215d46bcee515d75847fc550ce99c5fcb6fae63dacdba1d773f327c80e
    5ee27b4187577cbb9e85f6b36c5e5a421e03927f9195f888be7be2b647a5ac9d
    b0be94fbfbf247552c5cc3f1cdd93e2d549f59c3d218350ccc1bea44e9bebc9b)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -p1 < ${srcdir}/netpbm-CAN-2005-2471.patch
    patch -p1 < ${srcdir}/netpbm-security-code.patch
    patch -p1 < ${srcdir}/netpbm-security-scripts.patch
    patch -p1 < ${srcdir}/reproducible-man-gzip.patch

    cp config.mk.in  config.mk
    echo 'CFLAGS_SHLIB = -fPIC' >> config.mk
    echo 'TIFFLIB = libtiff.so' >> config.mk
    echo 'JPEGLIB = libjpeg.so' >> config.mk
    echo 'PNGLIB = libpng.so' >> config.mk
    echo 'ZLIB = libz.so' >> config.mk
    echo 'JBIGLIB = /usr/lib64/libjbig.a' >> config.mk

    sed -i 's|misc|share/netpbm|' common.mk
    sed -e 's|/sharedlink|/lib|' -e 's|/staticlink|/lib|' -i lib/Makefile
    sed -i 's|install.manwebmain install.manweb install.man|install.man|' GNUmakefile
}

build() {
    cd ${pkgname}-${pkgver}

    CFLAGS+=' -std=gnu17'
    CC="${CHOST}-gcc"
    CXX="${CHOST}-g++"

    make
}

package() {
  cd ${pkgname}-${pkgver}

    make pkgdir=${pkgdir}/usr PKGMANDIR=share/man install-run install-dev

    # Replace obsolete utility
    echo -e '#!/bin/sh\npamditherbw $@ | pamtopnm\n' > ${pkgdir}/usr/bin/pgmtopbm

    mv -v ${pkgdir}/usr/lib{,64}

    ln -svf libnetpbm.so.11 ${pkgdir}/usr/lib64/libnetpbm.so
}
