# Documentation: include/databento/file_stream.hpp

## File Metadata

- **Path**: `include/databento/file_stream.hpp`
- **Extension**: `.hpp`
- **Size**: 950 bytes
- **Lines**: 35
- **Generated**: 2025-11-18T22:25:25.473295Z

## Original Source

```hpp
#pragma once

#include <cstddef>     // byte, size_t
#include <filesystem>  // path
#include <fstream>     // ifstream, ofstream

#include "databento/ireadable.hpp"
#include "databento/iwritable.hpp"

namespace databento {
class InFileStream : public IReadable {
 public:
  explicit InFileStream(const std::filesystem::path& file_path);

  // Read exactly `length` bytes into `buffer`.
  void ReadExact(std::byte* buffer, std::size_t length) override;
  // Read at most `length` bytes. Returns the number of bytes read. Will only
  // return 0 if the end of the stream is reached.
  std::size_t ReadSome(std::byte* buffer, std::size_t max_length) override;

 private:
  std::ifstream stream_;
};

class OutFileStream : public IWritable {
 public:
  explicit OutFileStream(const std::filesystem::path& file_path);

  void WriteAll(const std::byte* buffer, std::size_t length) override;

 private:
  std::ofstream stream_;
};
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: InFileStream, OutFileStream

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstddef`
- `databento/ireadable.hpp`
- `databento/iwritable.hpp`
- `filesystem`
- `fstream`

### Class: InFileStream
**Methods**: InFileStream, ReadSome, ReadExact

### Class: OutFileStream
**Methods**: OutFileStream, WriteAll


## Related Files

Based on includes and dependencies:
- `cstddef` (external)
- [databento/ireadable.hpp](../include/databento/ireadable.hpp_docs.md)
- [databento/iwritable.hpp](../include/databento/iwritable.hpp_docs.md)
- `filesystem` (external)
- `fstream` (external)

## Testing and Usage

Potential test file: `tests/include/databento/file_stream_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```