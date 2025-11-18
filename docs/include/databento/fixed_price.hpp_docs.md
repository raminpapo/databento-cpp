# Documentation: include/databento/fixed_price.hpp

## File Metadata

- **Path**: `include/databento/fixed_price.hpp`
- **Extension**: `.hpp`
- **Size**: 350 bytes
- **Lines**: 17
- **Generated**: 2025-11-18T22:25:25.474542Z

## Original Source

```hpp
#pragma once

#include <cstdint>
#include <string>

#include "databento/pretty.hpp"

namespace databento {
// Has been renamed to pretty::Px
using FixPx [[deprecated]] = pretty::Px;

// Has been moved to the pretty namespace
[[deprecated]] inline std::string PxToString(std::int64_t px) {
  return pretty::PxToString(px);
}
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstdint`
- `databento/pretty.hpp`
- `string`


## Related Files

Based on includes and dependencies:
- `cstdint` (external)
- [databento/pretty.hpp](../include/databento/pretty.hpp_docs.md)
- `string` (external)

## Testing and Usage

Potential test file: `tests/include/databento/fixed_price_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```