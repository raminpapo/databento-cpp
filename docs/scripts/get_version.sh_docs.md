# Documentation: scripts/get_version.sh

## File Metadata

- **Path**: `scripts/get_version.sh`
- **Extension**: `.sh`
- **Size**: 298 bytes
- **Lines**: 8
- **Generated**: 2025-11-18T22:25:25.522547Z

## Original Source

```sh
#! /usr/bin/env bash

SCRIPTS_DIR="$(cd "$(dirname "$0")" || exit; pwd -P)"
PROJECT_ROOT_DIR="$(dirname "${SCRIPTS_DIR}")"
grep --after-context=2 '^project($' "${PROJECT_ROOT_DIR}/CMakeLists.txt" \
  | grep --perl-regexp --only-matching 'VERSION \d+\.\d+\.\d+' \
  | cut --delimiter=' ' --fields=2

```

## High-Level Overview

**Type**: Shell Script


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `scripts/get_version.sh`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```