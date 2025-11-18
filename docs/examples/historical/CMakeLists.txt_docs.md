# Documentation: examples/historical/CMakeLists.txt

## File Metadata

- **Path**: `examples/historical/CMakeLists.txt`
- **Extension**: `.txt`
- **Size**: 373 bytes
- **Lines**: 9
- **Generated**: 2025-11-18T22:25:17.292459Z

## Original Source

```txt
cmake_minimum_required(VERSION 3.24)

add_example_target(batch batch.cpp)
add_example_target(metadata metadata.cpp)
add_example_target(historical-readme readme.cpp)
add_example_target(symbology-resolve symbology_resolve.cpp)
add_example_target(timeseries-get-range timeseries_get_range.cpp)
add_example_target(timeseries-get-range-to-file timeseries_get_range_to_file.cpp)

```

## High-Level Overview

**Type**: CMake Build Configuration


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `examples/historical/CMakeLists.txt`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```