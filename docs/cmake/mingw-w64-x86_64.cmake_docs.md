# Documentation: cmake/mingw-w64-x86_64.cmake

## File Metadata

- **Path**: `cmake/mingw-w64-x86_64.cmake`
- **Extension**: `.cmake`
- **Size**: 576 bytes
- **Lines**: 17
- **Generated**: 2025-11-18T22:25:17.289203Z

## Original Source

```cmake
set(CMAKE_SYSTEM_NAME Windows)
set(TOOLCHAIN_PREFIX x86_64-w64-mingw32)

# Cross compilers to use for C and C++
set(CMAKE_C_COMPILER ${TOOLCHAIN_PREFIX}-gcc)
set(CMAKE_CXX_COMPILER ${TOOLCHAIN_PREFIX}-g++)
# Compiler for Windows resource files
set(CMAKE_RC_COMPILER ${TOOLCHAIN_PREFIX}-windres)

# Target environment on the build host system
set(CMAKE_FIND_ROOT_PATH /usr/${TOOLCHAIN_PREFIX})

# Modify default behavior of FIND_XXX() commands
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)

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

Potential test file: `cmake/mingw-w64-x86_64.cmake`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```