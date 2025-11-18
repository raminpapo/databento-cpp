# Documentation: src/dbn_constants.hpp

## File Metadata

- **Path**: `src/dbn_constants.hpp`
- **Extension**: `.hpp`
- **Size**: 731 bytes
- **Lines**: 20
- **Generated**: 2025-11-18T22:25:25.530006Z

## Original Source

```hpp
#pragma once

#include <cstddef>
#include <cstdint>
#include <limits>

namespace databento {
constexpr std::size_t kMagicSize = 4;
constexpr std::size_t kMetadataPreludeSize = 8;
constexpr std::uint32_t kZstdMagicNumber = 0xFD2FB528;
constexpr auto kDbnPrefix = "DBN";
constexpr std::size_t kFixedMetadataLen = 100;
constexpr std::size_t kDatasetCstrLen = 16;
constexpr std::size_t kMetadataReservedLen = 53;
constexpr std::size_t kMetadataReservedLenV1 = 47;
constexpr std::uint16_t kNullSchema = std::numeric_limits<std::uint16_t>::max();
constexpr std::uint8_t kNullSType = std::numeric_limits<std::uint8_t>::max();
constexpr std::uint64_t kNullRecordCount = std::numeric_limits<std::uint64_t>::max();
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstddef`
- `cstdint`
- `limits`


## Related Files

Based on includes and dependencies:
- `cstddef` (external)
- `cstdint` (external)
- `limits` (external)

## Testing and Usage

Potential test file: `tests/src/dbn_constants_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```