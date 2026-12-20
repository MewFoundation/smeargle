# Copyright (c) 2026 Allexander Bergmans. All Rights Reserved.
#
# meson package information

NAME="meson"
VERSION="1.10.1"
RELEASE="1"
DESCRIPTION="A high productivity build system"
LICENSE="Apache-2.0"
ARCH="x86_64"

# Sources
SOURCE="https://github.com/mesonbuild/meson/releases/download/${VERSION}/meson-${VERSION}.tar.gz"
CHECKSUM="sha256:c42296f12db316a4515b9375a5df330f2e751ccdd4f608430d41d7d6210e4317"


# Build dependencies
BUILD_DEPENDS=(
    "python"
)

# Runtime dependencies
DEPENDS=(
    "python"
    "ninja"
)

# Build functions
prepare() {
    cd "${SRC_DIR}"
}

build() {
    python3 setup.py build
}

check() {
    python3 run_tests.py --core --no-suite=python3
}

package() {
    python3 setup.py install --root="${PKG_DIR}" --prefix=/usr
}
