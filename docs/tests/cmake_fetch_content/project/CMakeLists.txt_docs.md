# Documentation: tests/cmake_fetch_content/project/CMakeLists.txt

## File Metadata

- **Path**: `tests/cmake_fetch_content/project/CMakeLists.txt`
- **Extension**: `.txt`
- **Size**: 549 bytes
- **Lines**: 20
- **Generated**: 2025-11-18T22:25:25.597334Z

## Original Source

```txt
cmake_minimum_required(VERSION 3.24)

project(DummyImport LANGUAGES CXX)

include(FetchContent)

get_filename_component(GIT_REPOSITORY_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/../../.. ABSOLUTE)
FetchContent_Declare(
  databento
  GIT_REPOSITORY ${GIT_REPOSITORY_DIRECTORY}
  GIT_TAG HEAD
)
FetchContent_MakeAvailable(databento)

add_executable(with_namespace_target main.cpp)
target_link_libraries(with_namespace_target databento::databento)

add_executable(without_namespace_target main.cpp)
target_link_libraries(without_namespace_target databento)

```

## High-Level Overview

**Type**: CMake Build Configuration


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### CMake Commands Used
- `add_executable`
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