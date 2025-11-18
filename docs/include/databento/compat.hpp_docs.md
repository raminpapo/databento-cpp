# Documentation: include/databento/compat.hpp

## File Metadata

- **Path**: `include/databento/compat.hpp`
- **Extension**: `.hpp`
- **Size**: 879 bytes
- **Lines**: 28
- **Generated**: 2025-11-18T22:25:17.305895Z

## Original Source

```hpp
// Record definitions from previous DBN versions and helper functions.
#pragma once

#include <cstddef>  // size_t
#include <cstdint>

#include "databento/v1.hpp"
#include "databento/v2.hpp"

namespace databento {
static constexpr std::size_t kSymbolCstrLenV1 = v1::kSymbolCstrLen;
static constexpr std::size_t kSymbolCstrLenV2 = v2::kSymbolCstrLen;

constexpr std::size_t VersionSymbolCstrLen(std::uint8_t version) {
  return version < 2 ? kSymbolCstrLenV1 : kSymbolCstrLenV2;
}

using InstrumentDefMsgV1 = v1::InstrumentDefMsg;
using InstrumentDefMsgV2 = v2::InstrumentDefMsg;
using ErrorMsgV1 = v1::ErrorMsg;
using ErrorMsgV2 = v2::ErrorMsg;
using SymbolMappingMsgV1 = v1::SymbolMappingMsg;
using SymbolMappingMsgV2 = v2::SymbolMappingMsg;
using SystemMsgV1 = v1::SystemMsg;
using SystemMsgV2 = v2::SystemMsg;
// DBN version 1 instrument definition.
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
- `databento/v1.hpp`
- `databento/v2.hpp`


## Related Files

Based on includes and dependencies:
- `cstddef` (external)
- `cstdint` (external)
- [databento/v1.hpp](../include/databento/v1.hpp_docs.md)
- [databento/v2.hpp](../include/databento/v2.hpp_docs.md)

## Testing and Usage

Potential test file: `tests/include/databento/compat_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```