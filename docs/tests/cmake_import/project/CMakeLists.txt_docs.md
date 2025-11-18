# Documentation: tests/cmake_import/project/CMakeLists.txt

## File Metadata

- **Path**: `tests/cmake_import/project/CMakeLists.txt`
- **Extension**: `.txt`
- **Size**: 189 bytes
- **Lines**: 9
- **Generated**: 2025-11-18T22:25:25.600873Z

## Original Source

```txt
cmake_minimum_required(VERSION 3.24)

project(DummyImport LANGUAGES CXX)

find_package(databento REQUIRED)

add_executable(dummy main.cpp)
target_link_libraries(dummy databento::databento)

```

## High-Level Overview

**Type**: CMake Build Configuration


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### CMake Commands Used
- `add_executable`
- `find_package`
- `project`
- `target_link_libraries`


## Related Files

No explicit related files detected.

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```