# Documentation: include/databento/timeseries.hpp

## File Metadata

- **Path**: `include/databento/timeseries.hpp`
- **Extension**: `.hpp`
- **Size**: 365 bytes
- **Lines**: 17
- **Generated**: 2025-11-18T22:25:25.505000Z

## Original Source

```hpp
#pragma once

#include <functional>  // function

#include "databento/dbn.hpp"     // Metadata
#include "databento/record.hpp"  // Record

namespace databento {
enum KeepGoing : std::uint8_t {
  Continue,
  Stop,
};

using MetadataCallback = std::function<void(Metadata&&)>;
using RecordCallback = std::function<KeepGoing(const Record&)>;
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/dbn.hpp`
- `databento/record.hpp`
- `functional`


## Related Files

Based on includes and dependencies:
- [databento/dbn.hpp](../include/databento/dbn.hpp_docs.md)
- [databento/record.hpp](../include/databento/record.hpp_docs.md)
- `functional` (external)

## Testing and Usage

Potential test file: `tests/include/databento/timeseries_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```