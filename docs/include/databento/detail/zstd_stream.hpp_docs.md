# Documentation: include/databento/detail/zstd_stream.hpp

## File Metadata

- **Path**: `include/databento/detail/zstd_stream.hpp`
- **Extension**: `.hpp`
- **Size**: 1912 bytes
- **Lines**: 58
- **Generated**: 2025-11-18T22:25:25.463057Z

## Original Source

```hpp
#pragma once

#include <zstd.h>

#include <cstddef>  // size_t
#include <memory>   // unique_ptr
#include <vector>

#include "databento/detail/buffer.hpp"
#include "databento/ireadable.hpp"
#include "databento/iwritable.hpp"
#include "databento/log.hpp"

namespace databento::detail {
class ZstdDecodeStream : public IReadable {
 public:
  explicit ZstdDecodeStream(std::unique_ptr<IReadable> input);
  ZstdDecodeStream(std::unique_ptr<IReadable> input, detail::Buffer& in_buffer);

  // Read exactly `length` bytes into `buffer`.
  void ReadExact(std::byte* buffer, std::size_t length) override;
  // Read at most `length` bytes. Returns the number of bytes read. Will only
  // return 0 if the end of the stream is reached.
  std::size_t ReadSome(std::byte* buffer, std::size_t max_length) override;

  IReadable* Input() const { return input_.get(); }

 private:
  std::unique_ptr<IReadable> input_;
  std::unique_ptr<ZSTD_DStream, std::size_t (*)(ZSTD_DStream*)> z_dstream_;
  std::size_t read_suggestion_;
  std::vector<std::byte> in_buffer_;
  ZSTD_inBuffer z_in_buffer_;
};

class ZstdCompressStream : public IWritable {
 public:
  explicit ZstdCompressStream(IWritable* output);
  ZstdCompressStream(ILogReceiver* log_receiver, IWritable* output);
  ZstdCompressStream(const ZstdCompressStream&) = delete;
  ZstdCompressStream& operator=(const ZstdCompressStream&) = delete;
  ZstdCompressStream(ZstdCompressStream&&) = delete;
  ZstdCompressStream& operator=(ZstdCompressStream&&) = delete;
  ~ZstdCompressStream() override;

  void WriteAll(const std::byte* buffer, std::size_t length) override;

 private:
  ILogReceiver* log_receiver_;
  IWritable* output_;
  std::unique_ptr<ZSTD_CStream, std::size_t (*)(ZSTD_CStream*)> z_cstream_;
  std::vector<std::byte> in_buffer_;
  ZSTD_inBuffer z_in_buffer_;
  std::size_t in_size_;
  std::vector<std::byte> out_buffer_;
};
}  // namespace databento::detail

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: ZstdDecodeStream, ZstdCompressStream

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstddef`
- `databento/detail/buffer.hpp`
- `databento/ireadable.hpp`
- `databento/iwritable.hpp`
- `databento/log.hpp`
- `memory`
- `vector`
- `zstd.h`

### Class: ZstdDecodeStream
**Methods**: ReadExact, ReadSome, ZstdDecodeStream, get, size_t, Input

### Class: ZstdCompressStream
**Methods**: size_t, WriteAll, ZstdCompressStream


## Related Files

Based on includes and dependencies:
- `cstddef` (external)
- [databento/detail/buffer.hpp](../include/databento/detail/buffer.hpp_docs.md)
- [databento/ireadable.hpp](../include/databento/ireadable.hpp_docs.md)
- [databento/iwritable.hpp](../include/databento/iwritable.hpp_docs.md)
- [databento/log.hpp](../include/databento/log.hpp_docs.md)
- `memory` (external)
- `vector` (external)
- `zstd.h` (external)

## Testing and Usage

Potential test file: `tests/include/databento/detail/zstd_stream_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```