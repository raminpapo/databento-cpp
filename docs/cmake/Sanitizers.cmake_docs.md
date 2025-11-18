# Documentation: cmake/Sanitizers.cmake

## File Metadata

- **Path**: `cmake/Sanitizers.cmake`
- **Extension**: `.cmake`
- **Size**: 461 bytes
- **Lines**: 17
- **Generated**: 2025-11-18T22:25:17.283706Z

## Original Source

```cmake
function(enable_sanitizer sanitizer)
  # Add for all targets
  add_compile_options(-fsanitize=${sanitizer})
  add_link_options(-fsanitize=${sanitizer})
  message(STATUS "Enabled ${sanitizer} sanitizer.")
endfunction()

if(${PROJECT_NAME_UPPERCASE}_ENABLE_ASAN)
  enable_sanitizer("address")
endif()
if(${PROJECT_NAME_UPPERCASE}_ENABLE_TSAN)
  enable_sanitizer("thread")
endif()
if(${PROJECT_NAME_UPPERCASE}_ENABLE_UBSAN)
  enable_sanitizer("undefined")
endif()

```

## High-Level Overview

**Type**: CMake Build Configuration


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `cmake/Sanitizers.cmake`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```