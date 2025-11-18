# Documentation: include/databento/live_subscription.hpp

## File Metadata

- **Path**: `include/databento/live_subscription.hpp`
- **Extension**: `.hpp`
- **Size**: 492 bytes
- **Lines**: 24
- **Generated**: 2025-11-18T22:25:25.486718Z

## Original Source

```hpp
#pragma once

#include <cstdint>
#include <string>
#include <variant>
#include <vector>

#include "databento/datetime.hpp"  // UnixNanos
#include "databento/enums.hpp"     // Schema, SType

namespace databento {
struct LiveSubscription {
  struct Snapshot {};
  struct NoStart {};
  using Start = std::variant<Snapshot, UnixNanos, std::string, NoStart>;

  std::vector<std::string> symbols;
  Schema schema;
  SType stype_in;
  Start start;
  std::uint32_t id{};
};
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Structs**: Snapshot, NoStart, LiveSubscription

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstdint`
- `databento/datetime.hpp`
- `databento/enums.hpp`
- `string`
- `variant`
- `vector`


## Related Files

Based on includes and dependencies:
- `cstdint` (external)
- [databento/datetime.hpp](../include/databento/datetime.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)
- `string` (external)
- `variant` (external)
- `vector` (external)

## Testing and Usage

Potential test file: `tests/include/databento/live_subscription_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```