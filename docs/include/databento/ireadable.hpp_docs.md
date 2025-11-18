# Documentation: include/databento/ireadable.hpp

## File Metadata

- **Path**: `include/databento/ireadable.hpp`
- **Extension**: `.hpp`
- **Size**: 589 bytes
- **Lines**: 19
- **Generated**: 2025-11-18T22:25:25.480054Z

## Original Source

```hpp
#pragma once

#include <cstddef>  // byte, size_t

namespace databento {
// An abstract class for readable objects to allow for runtime polymorphism
// around DBN decoding.
class IReadable {
 public:
  virtual ~IReadable() = default;

  // Read exactly `length` bytes into `buffer`.
  virtual void ReadExact(std::byte* buffer, std::size_t length) = 0;
  // Read at most `length` bytes. Returns the number of bytes read. Will only
  // return 0 if the end of the stream is reached.
  virtual std::size_t ReadSome(std::byte* buffer, std::size_t max_length) = 0;
};
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: for, IReadable

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstddef`

### Class: for
**Methods**: ReadExact, ReadSome, IReadable


## Related Files

Based on includes and dependencies:
- `cstddef` (external)

## Testing and Usage

Potential test file: `tests/include/databento/ireadable_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```