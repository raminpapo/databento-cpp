# Documentation: include/databento/dbn_encoder.hpp

## File Metadata

- **Path**: `include/databento/dbn_encoder.hpp`
- **Extension**: `.hpp`
- **Size**: 1343 bytes
- **Lines**: 42
- **Generated**: 2025-11-18T22:25:25.449291Z

## Original Source

```hpp
#pragma once

#include <cstdint>  // uint32_t

#include "databento/dbn.hpp"  // Metadata
#include "databento/iwritable.hpp"
#include "databento/record.hpp"
#include "databento/with_ts_out.hpp"

namespace databento {
class DbnEncoder {
 public:
  explicit DbnEncoder(const Metadata& metadata, IWritable* output);

  static void EncodeMetadata(const Metadata& metadata, IWritable* output);
  static void EncodeRecord(const Record& record, IWritable* output);

  template <typename R>
  void EncodeRecord(const R& record) {
    static_assert(has_header<R>::value,
                  "must be a DBN record struct with an `hd` RecordHeader field");
    // Safe to cast away const as EncodeRecord will not modify data
    const Record rec{const_cast<RecordHeader*>(&record.hd)};
    EncodeRecord(rec);
  }
  template <typename R>
  void EncodeRecord(const WithTsOut<R> record) {
    static_assert(has_header<R>::value,
                  "must be a DBN record struct with an `hd` RecordHeader field");
    // Safe to cast away const as EncodeRecord will not modify data
    const Record rec{const_cast<RecordHeader*>(&record.hd)};
    EncodeRecord(rec);
  }
  void EncodeRecord(const Record& record);

 private:
  static std::pair<std::uint32_t, std::uint32_t> CalcLength(const Metadata& metadata);

  IWritable* output_;
};
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: DbnEncoder
**Structs**: with

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstdint`
- `databento/dbn.hpp`
- `databento/iwritable.hpp`
- `databento/record.hpp`
- `databento/with_ts_out.hpp`

### Class: DbnEncoder
**Methods**: EncodeMetadata, EncodeRecord, DbnEncoder, static_assert


## Related Files

Based on includes and dependencies:
- `cstdint` (external)
- [databento/dbn.hpp](../include/databento/dbn.hpp_docs.md)
- [databento/iwritable.hpp](../include/databento/iwritable.hpp_docs.md)
- [databento/record.hpp](../include/databento/record.hpp_docs.md)
- [databento/with_ts_out.hpp](../include/databento/with_ts_out.hpp_docs.md)

## Testing and Usage

Potential test file: `tests/include/databento/dbn_encoder_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```