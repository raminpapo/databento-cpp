# Documentation: scripts/build.sh

## File Metadata

- **Path**: `scripts/build.sh`
- **Extension**: `.sh`
- **Size**: 470 bytes
- **Lines**: 19
- **Generated**: 2025-11-18T22:25:25.521574Z

## Original Source

```sh
#! /usr/bin/env bash
set -euo pipefail
set -x

# Control the parallelism with the `NPROC` env
# If unset, it defaults to the smaller of `nproc` or 8
if [ -z "${NPROC+x}" ]; then
    NPROC="$(nproc)"
    NPROC="$(( $NPROC > 8 ? 8 : $NPROC ))"
fi

cmake -S . -B build \
  -DDATABENTO_ENABLE_UNIT_TESTING=1 \
  -DDATABENTO_ENABLE_EXAMPLES=1 \
  -DDATABENTO_ENABLE_CLANG_TIDY=1 \
  -DDATABENTO_ENABLE_ASAN=1 \
  -DDATABENTO_ENABLE_UBSAN=1
cmake --build build -- -j "$NPROC"

```

## High-Level Overview

**Type**: Shell Script


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `scripts/build.sh`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```