# Documentation: include/databento/constants.hpp

## File Metadata

- **Path**: `include/databento/constants.hpp`
- **Extension**: `.hpp`
- **Size**: 2112 bytes
- **Lines**: 50
- **Generated**: 2025-11-18T22:25:17.306877Z

## Original Source

```hpp
#pragma once

#include <cstdint>
#include <limits>

#include "databento/system.hpp"   // DATABENTO_CXX_COMPILER_*, DATABENTO_SYSTEM_*
#include "databento/version.hpp"  // DATABENTO_VERSION

namespace databento {
static constexpr auto kApiVersion = 0;
static constexpr auto kApiVersionStr = "0";
static constexpr auto kApiKeyLength = 32;
// The decimal scaler of fixed prices.
static constexpr std::int64_t kFixedPriceScale = 1000000000;
// The sentinel value for an unset or null price.
static constexpr auto kUndefPrice = std::numeric_limits<std::int64_t>::max();
// The sentinel value for an unset or null order size.
static constexpr auto kUndefOrderSize = std::numeric_limits<std::uint32_t>::max();
// The sentinel value for an unset statistic quantity.
static constexpr auto kUndefStatQuantity = std::numeric_limits<std::int64_t>::max();
// The sentinel value for an unset or null timestamp.
static constexpr auto kUndefTimestamp = std::numeric_limits<std::uint64_t>::max();
// The current version of the DBN encoding.
static constexpr auto kDbnVersion = 3;
// The length of fixed-length symbol strings.
static constexpr auto kSymbolCstrLen = 71;
// The length of fixed-length asset string.
static constexpr auto kAssetCstrLen = 11;
// The multiplier for converting the `length` field in `RecordHeader` to bytes.
static constexpr std::size_t kRecordHeaderLengthMultiplier = 4;

static constexpr auto kUserAgent =
    "Databento/" DATABENTO_VERSION " C++/" DATABENTO_CXX_COMPILER_ID
    "/" DATABENTO_CXX_COMPILER_VERSION " " DATABENTO_SYSTEM_ID
    "/" DATABENTO_SYSTEM_VERSION;

// This is not a comprehensive list of datasets, for that see the `Dataset`
// enum.
namespace dataset {
// The dataset code for Databento Equities Basic.
static constexpr auto kDbeqBasic = "DBEQ.BASIC";
// The dataset code for CME Globex MDP 3.0.
static constexpr auto kGlbxMdp3 = "GLBX.MDP3";
// The dataset code for OPRA.PILLAR.
static constexpr auto kOpraPillar = "OPRA.PILLAR";
// The dataset code for Nasdaq TotalView-ITCH.
static constexpr auto kXnasItch = "XNAS.ITCH";
}  // namespace dataset
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento, dataset

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstdint`
- `databento/system.hpp`
- `databento/version.hpp`
- `limits`


## Related Files

Based on includes and dependencies:
- `cstdint` (external)
- [databento/system.hpp](../include/databento/system.hpp_docs.md)
- [databento/version.hpp](../include/databento/version.hpp_docs.md)
- `limits` (external)

## Testing and Usage

Potential test file: `tests/include/databento/constants_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```