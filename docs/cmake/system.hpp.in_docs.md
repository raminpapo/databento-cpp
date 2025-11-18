# Documentation: cmake/system.hpp.in

## File Metadata

- **Path**: `cmake/system.hpp.in`
- **Extension**: `.in`
- **Size**: 252 bytes
- **Lines**: 7
- **Generated**: 2025-11-18T22:25:17.289952Z

## Original Source

```in
#pragma once

#define DATABENTO_CXX_COMPILER_ID "@CMAKE_CXX_COMPILER_ID@"
#define DATABENTO_CXX_COMPILER_VERSION "@CMAKE_CXX_COMPILER_VERSION@"
#define DATABENTO_SYSTEM_ID "@CMAKE_SYSTEM_NAME@"
#define DATABENTO_SYSTEM_VERSION "@CMAKE_SYSTEM_VERSION@"

```

## High-Level Overview


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `cmake/system_tests.cpp.in`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```