# Documentation: src/dbn_file_store.cpp

## File Metadata

- **Path**: `src/dbn_file_store.cpp`
- **Extension**: `.cpp`
- **Size**: 1545 bytes
- **Lines**: 54
- **Generated**: 2025-11-18T22:25:25.535633Z

## Original Source

```cpp
#include "databento/dbn_file_store.hpp"

#include <memory>   // unique_ptr
#include <utility>  // move

#include "databento/file_stream.hpp"
#include "databento/record.hpp"

using databento::DbnFileStore;

DbnFileStore::DbnFileStore(const std::filesystem::path& file_path)
    : decoder_{ILogReceiver::Default(), InFileStream{file_path}} {}

DbnFileStore::DbnFileStore(ILogReceiver* log_receiver,
                           const std::filesystem::path& file_path,
                           VersionUpgradePolicy upgrade_policy)
    : decoder_{log_receiver, std::make_unique<InFileStream>(file_path),
               upgrade_policy} {}

void DbnFileStore::Replay(const MetadataCallback& metadata_callback,
                          const RecordCallback& record_callback) {
  auto metadata = decoder_.DecodeMetadata();
  if (metadata_callback) {
    metadata_callback(std::move(metadata));
  }
  const databento::Record* record;
  while ((record = decoder_.DecodeRecord()) != nullptr) {
    if (record_callback(*record) == KeepGoing::Stop) {
      break;
    }
  }
}

void DbnFileStore::Replay(const RecordCallback& record_callback) {
  Replay({}, record_callback);
}

const databento::Metadata& DbnFileStore::GetMetadata() {
  MaybeDecodeMetadata();
  return metadata_;
}

const databento::Record* DbnFileStore::NextRecord() {
  MaybeDecodeMetadata();
  return decoder_.DecodeRecord();
}

void DbnFileStore::MaybeDecodeMetadata() {
  if (!has_decoded_metadata_) {
    metadata_ = decoder_.DecodeMetadata();
    has_decoded_metadata_ = true;
  }
}

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 7

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/dbn_file_store.hpp`
- `databento/file_stream.hpp`
- `databento/record.hpp`
- `memory`
- `utility`


## Related Files

Based on includes and dependencies:
- [databento/dbn_file_store.hpp](../include/databento/dbn_file_store.hpp_docs.md)
- [databento/file_stream.hpp](../include/databento/file_stream.hpp_docs.md)
- [databento/record.hpp](../include/databento/record.hpp_docs.md)
- `memory` (external)
- `utility` (external)

## Testing and Usage

Potential test file: `tests/src/dbn_file_store_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```