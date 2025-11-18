# Documentation: cmake/StaticAnalyzers.cmake

## File Metadata

- **Path**: `cmake/StaticAnalyzers.cmake`
- **Extension**: `.cmake`
- **Size**: 1033 bytes
- **Lines**: 33
- **Generated**: 2025-11-18T22:25:17.286562Z

## Original Source

```cmake
if(${PROJECT_NAME_UPPERCASE}_ENABLE_CLANG_TIDY)
  find_program(CLANGTIDY NAMES clang-tidy clang-tidy-15 clang-tidy-14 clang-tidy-13)
  if(CLANGTIDY)
    set(
      CMAKE_CXX_CLANG_TIDY ${CLANGTIDY}
      -extra-arg=-Wno-unknown-warning-option
    )
    message(STATUS "Clang-Tidy finished setting up.")
  else()
    message(SEND_ERROR "Clang-Tidy requested but executable not found.")
  endif()
endif()

if(${PROJECT_NAME_UPPERCASE}_ENABLE_CPPCHECK)
  find_program(CPPCHECK cppcheck)
  if(CPPCHECK)
    set(
      CMAKE_CXX_CPPCHECK ${CPPCHECK}
      --enable=all
      --suppress=missingIncludeSystem  # False positives
      --suppress=preprocessorErrorDirective
      --suppress=unusedFunction        # False positives
      --suppress=unmatchedSuppression  # Support different cppcheck versions
      --inline-suppr
      --relative-paths=${CMAKE_SOURCE_DIR}
      --quiet
    )
    message(STATUS "Cppcheck finished setting up.")
  else()
    message(SEND_ERROR "Cppcheck requested but executable not found.")
  endif()
endif()

```

## High-Level Overview

**Type**: CMake Build Configuration


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### CMake Commands Used
- `set`


## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `cmake/StaticAnalyzers.cmake`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```