# Documentation: pkg/PKGBUILD

## File Metadata

- **Path**: `pkg/PKGBUILD`
- **Extension**: ``
- **Size**: 876 bytes
- **Lines**: 40
- **Generated**: 2025-11-18T22:25:25.520281Z

## Original Source

```text
# Maintainer: Databento <support@databento.com>
_pkgname=databento-cpp
pkgname=databento-cpp-git
pkgver=0.43.0
pkgrel=1
pkgdesc="Official C++ client for Databento"
arch=('any')
url="https://github.com/databento/databento-cpp"
license=('Apache-2.0')
depends=('cpp-httplib' 'chrono-date' 'openssl' 'nlohmann-json' 'zstd')
makedepends=('cmake' 'gtest')
source=("${_pkgname}::git+${url}.git")
sha256sums=('SKIP')

pkgver() {
  "${_pkgname}/scripts/get_version.sh"
}

prepare() {
  cmake -S "${_pkgname}" -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX='/usr' \
    -DDATABENTO_USE_EXTERNAL_DATE=ON \
    -DDATABENTO_USE_EXTERNAL_HTTPLIB=ON \
    -DDATABENTO_USE_EXTERNAL_JSON=ON \
    -Wno-dev
}

build() {
  cmake --build build --parallel
}

check() {
  ctest --test-dir build --output-on-failure
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}

```

## High-Level Overview


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `pkg/PKGBUILD`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```