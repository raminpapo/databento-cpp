# Documentation: src/file_stream.cpp

## File Metadata

- **Path**: `src/file_stream.cpp`
- **Extension**: `.cpp`
- **Size**: 1497 bytes
- **Lines**: 47
- **Generated**: 2025-11-18T22:25:25.552690Z

## Original Source

```cpp
#include "databento/file_stream.hpp"

#include <ios>  // ios, streamsize
#include <sstream>

#include "databento/exceptions.hpp"

using databento::InFileStream;

InFileStream::InFileStream(const std::filesystem::path& file_path)
    : stream_{file_path, std::ios::binary} {
  if (stream_.fail()) {
    throw InvalidArgumentError{"InFileStream", "file_path",
                               "Non-existent or invalid file at " + file_path.string()};
  }
}

void InFileStream::ReadExact(std::byte* buffer, std::size_t length) {
  const auto size = ReadSome(buffer, length);
  if (size != length) {
    std::ostringstream err_msg;
    err_msg << "Unexpected end of file, expected " << length << " bytes, got " << size;
    throw DbnResponseError{err_msg.str()};
  }
}

std::size_t InFileStream::ReadSome(std::byte* buffer, std::size_t max_length) {
  stream_.read(reinterpret_cast<char*>(buffer),
               static_cast<std::streamsize>(max_length));
  return static_cast<std::size_t>(stream_.gcount());
}

using databento::OutFileStream;

OutFileStream::OutFileStream(const std::filesystem::path& file_path)
    : stream_{file_path, std::ios::binary} {
  if (stream_.fail()) {
    throw InvalidArgumentError{"OutFileStream", "file_path",
                               "Non-existent or invalid file"};
  }
}

void OutFileStream::WriteAll(const std::byte* buffer, std::size_t length) {
  stream_.write(reinterpret_cast<const char*>(buffer),
                static_cast<std::streamsize>(length));
}

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 5

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/exceptions.hpp`
- `databento/file_stream.hpp`
- `ios`
- `sstream`


## Related Files

Based on includes and dependencies:
- [databento/exceptions.hpp](../include/databento/exceptions.hpp_docs.md)
- [databento/file_stream.hpp](../include/databento/file_stream.hpp_docs.md)
- `ios` (external)
- `sstream` (external)

## Testing and Usage

Potential test file: `tests/src/file_stream_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```