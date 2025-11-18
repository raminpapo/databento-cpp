# Documentation: include/databento/dbn_file_store.hpp

## File Metadata

- **Path**: `include/databento/dbn_file_store.hpp`
- **Extension**: `.hpp`
- **Size**: 1402 bytes
- **Lines**: 41
- **Generated**: 2025-11-18T22:25:25.450595Z

## Original Source

```hpp
#pragma once

#include <filesystem>  // path

#include "databento/dbn.hpp"          // DecodeMetadata
#include "databento/dbn_decoder.hpp"  // DbnDecoder
#include "databento/enums.hpp"        // VersionUpgradePolicy
#include "databento/log.hpp"
#include "databento/record.hpp"
#include "databento/timeseries.hpp"  // MetadataCallback, RecordCallback

namespace databento {
// A reader for DBN files. This class provides both a callback API similar to
// TimeseriesGetRange in historical data and LiveThreaded for live data as well
// as a blocking API similar to that of LiveBlocking. Only one API should be
// used on a given instance.
class DbnFileStore {
 public:
  explicit DbnFileStore(const std::filesystem::path& file_path);
  DbnFileStore(ILogReceiver* log_receiver, const std::filesystem::path& file_path,
               VersionUpgradePolicy upgrade_policy);

  // Callback API: calling Replay consumes the input.
  void Replay(const MetadataCallback& metadata_callback,
              const RecordCallback& record_callback);
  void Replay(const RecordCallback& record_callback);

  // Blocking API
  const Metadata& GetMetadata();
  // Returns the next record or `nullptr` if there are no remaining records.
  const Record* NextRecord();

 private:
  void MaybeDecodeMetadata();

  DbnDecoder decoder_;
  Metadata metadata_{};
  bool has_decoded_metadata_{false};
};
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: provides, DbnFileStore

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/dbn.hpp`
- `databento/dbn_decoder.hpp`
- `databento/enums.hpp`
- `databento/log.hpp`
- `databento/record.hpp`
- `databento/timeseries.hpp`
- `filesystem`

### Class: provides
**Methods**: MaybeDecodeMetadata, NextRecord, Replay, GetMetadata, DbnFileStore


## Related Files

Based on includes and dependencies:
- [databento/dbn.hpp](../include/databento/dbn.hpp_docs.md)
- [databento/dbn_decoder.hpp](../include/databento/dbn_decoder.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)
- [databento/log.hpp](../include/databento/log.hpp_docs.md)
- [databento/record.hpp](../include/databento/record.hpp_docs.md)
- [databento/timeseries.hpp](../include/databento/timeseries.hpp_docs.md)
- `filesystem` (external)

## Testing and Usage

Potential test file: `tests/include/databento/dbn_file_store_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```