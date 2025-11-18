# Documentation: tests/cmake_fetch_content/CMakeLists.txt

## File Metadata

- **Path**: `tests/cmake_fetch_content/CMakeLists.txt`
- **Extension**: `.txt`
- **Size**: 649 bytes
- **Lines**: 27
- **Generated**: 2025-11-18T22:25:25.596270Z

## Original Source

```txt
add_test(
  NAME cmake_fetch_content_configure
  COMMAND
    ${CMAKE_COMMAND}
    -G "${CMAKE_GENERATOR}"
    -DCMAKE_CXX_COMPILER=${CMAKE_CXX_COMPILER}
    ${CMAKE_CURRENT_SOURCE_DIR}/project
)
if(DEFINED OPENSSL_ROOT_DIR)
  set_tests_properties(
    cmake_fetch_content_configure
    PROPERTIES ENVIRONMENT "OPENSSL_ROOT_DIR=${OPENSSL_ROOT_DIR}"
  )
endif()
add_test(
  NAME cmake_fetch_content_build
  COMMAND ${CMAKE_COMMAND} --build .
)
set_tests_properties(
  cmake_fetch_content_configure
  PROPERTIES FIXTURES_SETUP cmake_fetch_content
)
set_tests_properties(
  cmake_fetch_content_build
  PROPERTIES FIXTURES_REQUIRED cmake_fetch_content
)

```

## High-Level Overview

**Type**: CMake Build Configuration


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```