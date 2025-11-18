# Documentation: include/databento/iwritable.hpp

## File Metadata

- **Path**: `include/databento/iwritable.hpp`
- **Extension**: `.hpp`
- **Size**: 338 bytes
- **Lines**: 15
- **Generated**: 2025-11-18T22:25:25.481093Z

## Original Source

```hpp
#pragma once

#include <cstddef>  // byte, size_t

namespace databento {
// An abstract class for writable objects to allow for runtime polymorphism
// around DBN encoding.
class IWritable {
 public:
  virtual ~IWritable() = default;

  virtual void WriteAll(const std::byte* buffer, std::size_t length) = 0;
};
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: for, IWritable

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstddef`

### Class: for
**Methods**: IWritable, WriteAll


## Related Files

Based on includes and dependencies:
- `cstddef` (external)

## Testing and Usage

Potential test file: `tests/include/databento/iwritable_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```