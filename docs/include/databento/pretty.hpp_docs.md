# Documentation: include/databento/pretty.hpp

## File Metadata

- **Path**: `include/databento/pretty.hpp`
- **Extension**: `.hpp`
- **Size**: 1101 bytes
- **Lines**: 44
- **Generated**: 2025-11-18T22:25:25.492465Z

## Original Source

```hpp
#pragma once

#include <cstdint>
#include <sstream>
#include <string>

#include "databento/constants.hpp"
#include "databento/datetime.hpp"

namespace databento::pretty {
// A helper type for formatting the fixed-precision prices used in DBN.
//
// Supports configurable fill, width, and precision [0, 6). By default
// will print all 9 decimal places of precision.
struct Px {
  bool IsUndefined() const { return val == databento::kUndefPrice; }

  std::int64_t val;
};

std::ostream& operator<<(std::ostream& stream, Px px);

// A helper type for formatting the nanosecond UNIX timestamps used in DBN to
// the canonical ISO 8601 format used by Databento.
//
// Supports configurable fill and width.
struct Ts {
  bool IsUndefined() const {
    return val.time_since_epoch().count() == databento::kUndefTimestamp;
  }

  UnixNanos val;
};

std::ostream& operator<<(std::ostream& stream, Ts ts);

// Convert a fixed-precision price to a formatted string.
inline std::string PxToString(std::int64_t px) {
  std::ostringstream ss;
  ss << Px{px};
  return ss.str();
}
}  // namespace databento::pretty

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Structs**: Px, Ts

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstdint`
- `databento/constants.hpp`
- `databento/datetime.hpp`
- `sstream`
- `string`


## Related Files

Based on includes and dependencies:
- `cstdint` (external)
- [databento/constants.hpp](../include/databento/constants.hpp_docs.md)
- [databento/datetime.hpp](../include/databento/datetime.hpp_docs.md)
- `sstream` (external)
- `string` (external)

## Testing and Usage

Potential test file: `tests/include/databento/pretty_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```