# Documentation: examples/live/CMakeLists.txt

## File Metadata

- **Path**: `examples/live/CMakeLists.txt`
- **Extension**: `.txt`
- **Size**: 175 bytes
- **Lines**: 6
- **Generated**: 2025-11-18T22:25:17.299649Z

## Original Source

```txt
cmake_minimum_required(VERSION 3.24)

add_example_target(live-readme readme.cpp)
add_example_target(simple simple.cpp)
add_example_target(live-smoke-test live_smoke_test.cpp)

```

## High-Level Overview

**Type**: CMake Build Configuration


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `examples/live/CMakeLists.txt`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```