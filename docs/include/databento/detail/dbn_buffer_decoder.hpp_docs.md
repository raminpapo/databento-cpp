# Documentation: include/databento/detail/dbn_buffer_decoder.hpp

## File Metadata

- **Path**: `include/databento/detail/dbn_buffer_decoder.hpp`
- **Extension**: `.hpp`
- **Size**: 2018 bytes
- **Lines**: 67
- **Generated**: 2025-11-18T22:25:25.453515Z

## Original Source

```hpp
#pragma once

#include <cstddef>
#include <cstdint>
#include <memory>
#include <ostream>

#include "databento/detail/buffer.hpp"
#include "databento/detail/zstd_stream.hpp"
#include "databento/enums.hpp"
#include "databento/record.hpp"
#include "databento/timeseries.hpp"

namespace databento::detail {
class DbnBufferDecoder {
 public:
  // The instance cannot outlive the lifetime of these references.
  DbnBufferDecoder(VersionUpgradePolicy upgrade_policy,
                   const MetadataCallback& metadata_callback,
                   const RecordCallback& record_callback)
      : upgrade_policy_{upgrade_policy},
        metadata_callback_{metadata_callback},
        record_callback_{record_callback},
        zstd_stream_{std::make_unique<Buffer>()},
        zstd_buffer_{static_cast<Buffer*>(zstd_stream_.Input())} {}

  KeepGoing Process(const char* data, std::size_t length);

  std::size_t UnreadBytes() const { return dbn_buffer_.ReadCapacity(); }
  friend std::ostream& operator<<(std::ostream& stream, const DbnBufferDecoder& buffer);

 private:
  enum class DecoderState : std::uint8_t {
    Init,
    Metadata,
    Records,
  };

  friend std::ostream& operator<<(std::ostream& stream, DecoderState state) {
    switch (state) {
      case DbnBufferDecoder::DecoderState::Init:
        stream << "init";
        break;
      case DbnBufferDecoder::DecoderState::Metadata:
        stream << "metadata";
        break;
      case DbnBufferDecoder::DecoderState::Records:
        stream << "records";
        break;
    }
    return stream;
  }

  const VersionUpgradePolicy upgrade_policy_;
  const MetadataCallback& metadata_callback_;
  const RecordCallback& record_callback_;
  ZstdDecodeStream zstd_stream_;
  Buffer* zstd_buffer_;
  Buffer dbn_buffer_{};
  std::size_t bytes_needed_{};
  alignas(RecordHeader) std::array<std::byte, kMaxRecordLen> compat_buffer_{};
  std::uint8_t input_version_{};
  bool ts_out_{};
  DecoderState state_{DecoderState::Init};
};
}  // namespace databento::detail

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: DecoderState, DbnBufferDecoder

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstddef`
- `cstdint`
- `databento/detail/buffer.hpp`
- `databento/detail/zstd_stream.hpp`
- `databento/enums.hpp`
- `databento/record.hpp`
- `databento/timeseries.hpp`
- `memory`
- `ostream`

### Class: DbnBufferDecoder
**Methods**: UnreadBytes, Process, DbnBufferDecoder, ReadCapacity, Input


## Related Files

Based on includes and dependencies:
- `cstddef` (external)
- `cstdint` (external)
- [databento/detail/buffer.hpp](../include/databento/detail/buffer.hpp_docs.md)
- [databento/detail/zstd_stream.hpp](../include/databento/detail/zstd_stream.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)
- [databento/record.hpp](../include/databento/record.hpp_docs.md)
- [databento/timeseries.hpp](../include/databento/timeseries.hpp_docs.md)
- `memory` (external)
- `ostream` (external)

## Testing and Usage

Potential test file: `tests/include/databento/detail/dbn_buffer_decoder_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```