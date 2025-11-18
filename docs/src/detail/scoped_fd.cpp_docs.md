# Documentation: src/detail/scoped_fd.cpp

## File Metadata

- **Path**: `src/detail/scoped_fd.cpp`
- **Extension**: `.cpp`
- **Size**: 533 bytes
- **Lines**: 30
- **Generated**: 2025-11-18T22:25:25.543396Z

## Original Source

```cpp
#include "databento/detail/scoped_fd.hpp"

#ifndef _WIN32
#include <unistd.h>  // close
#endif

#include <utility>  // swap

using databento::detail::ScopedFd;

ScopedFd::ScopedFd(ScopedFd&& other) noexcept : fd_{other.fd_} { other.fd_ = kUnset; }

ScopedFd& ScopedFd::operator=(ScopedFd&& other) noexcept {
  std::swap(fd_, other.fd_);
  return *this;
}

ScopedFd::~ScopedFd() { Close(); }

void ScopedFd::Close() {
  if (fd_ != kUnset) {
#ifdef _WIN32
    ::closesocket(fd_);
#else
    ::close(fd_);
#endif
    fd_ = kUnset;
  }
}

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 3

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/detail/scoped_fd.hpp`
- `unistd.h`
- `utility`


## Related Files

Based on includes and dependencies:
- [databento/detail/scoped_fd.hpp](../include/databento/detail/scoped_fd.hpp_docs.md)
- `unistd.h` (external)
- `utility` (external)

## Testing and Usage

Potential test file: `tests/src/detail/scoped_fd_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```