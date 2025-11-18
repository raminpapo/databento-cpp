# Documentation: cmake/version.hpp.in

## File Metadata

- **Path**: `cmake/version.hpp.in`
- **Extension**: `.in`
- **Size**: 229 bytes
- **Lines**: 8
- **Generated**: 2025-11-18T22:25:17.290724Z

## Original Source

```in
#pragma once

#define DATABENTO_VERSION "@PROJECT_VERSION@"

#define DATABENTO_MAJOR_VERSION @PROJECT_VERSION_MAJOR@
#define DATABENTO_MINOR_VERSION @PROJECT_VERSION_MINOR@
#define DATABENTO_PATCH_VERSION @PROJECT_VERSION_PATCH@

```

## High-Level Overview


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `cmake/version_tests.cpp.in`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```