# Documentation: include/databento/with_ts_out.hpp

## File Metadata

- **Path**: `include/databento/with_ts_out.hpp`
- **Extension**: `.hpp`
- **Size**: 977 bytes
- **Lines**: 34
- **Generated**: 2025-11-18T22:25:25.511788Z

## Original Source

```hpp
#pragma once

#include "databento/constants.hpp"  // kRecordHeaderLengthMultiplier
#include "databento/datetime.hpp"   // UnixNanos
#include "databento/enums.hpp"      // RType

namespace databento {
// Record wrapper to read records with their live gateway send
// timestamp (ts_out).
template <typename R>
struct WithTsOut {
  static bool HasRType(RType rtype) { return R::HasRType(rtype); }

  WithTsOut(R r, UnixNanos ts) : rec{r}, ts_out{ts} {
    // Adjust length for `ts_out`
    this->rec.hd.length = sizeof(*this) / kRecordHeaderLengthMultiplier;
  }

  // The base record.
  R rec;
  // The end timestamp from the Databento live gateway.
  UnixNanos ts_out;
};

template <typename R>
inline bool operator==(const WithTsOut<R>& lhs, const WithTsOut<R>& rhs) {
  return lhs.rec == rhs.rec && lhs.ts_out == rhs.ts_out;
}
template <typename R>
inline bool operator!=(const WithTsOut<R>& lhs, const WithTsOut<R>& rhs) {
  return !(lhs == rhs);
}
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Structs**: WithTsOut

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/constants.hpp`
- `databento/datetime.hpp`
- `databento/enums.hpp`


## Related Files

Based on includes and dependencies:
- [databento/constants.hpp](../include/databento/constants.hpp_docs.md)
- [databento/datetime.hpp](../include/databento/datetime.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)

## Testing and Usage

Potential test file: `tests/include/databento/with_ts_out_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```