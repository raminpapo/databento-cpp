# Documentation: examples/CMakeLists.txt

## File Metadata

- **Path**: `examples/CMakeLists.txt`
- **Extension**: `.txt`
- **Size**: 149 bytes
- **Lines**: 9
- **Generated**: 2025-11-18T22:25:17.291596Z

## Original Source

```txt
cmake_minimum_required(VERSION 3.24)

project(
  ${CMAKE_PROJECT_NAME}Examples
  LANGUAGES CXX
)
add_subdirectory(historical)
add_subdirectory(live)

```

## High-Level Overview

**Type**: CMake Build Configuration


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### CMake Commands Used
- `project`


## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `examples/CMakeLists.txt`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```