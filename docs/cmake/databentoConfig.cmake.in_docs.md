# Documentation: cmake/databentoConfig.cmake.in

## File Metadata

- **Path**: `cmake/databentoConfig.cmake.in`
- **Extension**: `.in`
- **Size**: 695 bytes
- **Lines**: 26
- **Generated**: 2025-11-18T22:25:17.288408Z

## Original Source

```in
set(@PROJECT_NAME@_VERSION @PROJECT_VERSION@)

@PACKAGE_INIT@

# Reuse FindZstd
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_LIST_DIR}")

# Add dependencies here so end-user doesn't have to
include(CMakeFindDependencyMacro)
find_dependency(date)
find_dependency(zstd)
if(NOT TARGET zstd::libzstd)
  if(TARGET zstd::libzstd_shared)
    add_library(zstd::libzstd ALIAS zstd::libzstd_shared)
  elseif(TARGET zstd::libzstd_static)
    add_library(zstd::libzstd ALIAS zstd::libzstd_static)
  endif()
endif()
find_dependency(httplib)
find_dependency(nlohmann_json)
find_dependency(Threads)

include("${CMAKE_CURRENT_LIST_DIR}/@PROJECT_NAME@Targets.cmake")

check_required_components(@PROJECT_NAME@)

```

## High-Level Overview


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `cmake/databentoConfig.cmake.in`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```