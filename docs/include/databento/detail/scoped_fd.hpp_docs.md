# Documentation: include/databento/detail/scoped_fd.hpp

## File Metadata

- **Path**: `include/databento/detail/scoped_fd.hpp`
- **Extension**: `.hpp`
- **Size**: 758 bytes
- **Lines**: 38
- **Generated**: 2025-11-18T22:25:25.458662Z

## Original Source

```hpp
#pragma once

#ifdef _WIN32
#include <winsock2.h>  // SOCKET
#endif

namespace databento::detail {
#ifdef _WIN32
using Socket = SOCKET;
#else
using Socket = int;
#endif

// RAII wrapper that closes the file descriptor on destruction
class ScopedFd {
 public:
#ifdef _WIN32
  static constexpr Socket kUnset = INVALID_SOCKET;
#else
  static constexpr Socket kUnset = -1;
#endif

  ScopedFd() = default;
  explicit ScopedFd(Socket fd) : fd_{fd} {}
  ScopedFd(const ScopedFd&) = delete;
  ScopedFd& operator=(const ScopedFd&) = delete;
  ScopedFd(ScopedFd&& other) noexcept;
  ScopedFd& operator=(ScopedFd&& rhs) noexcept;
  ~ScopedFd();

  Socket Get() const { return fd_; }
  void Close();

 private:
  Socket fd_{kUnset};
};
}  // namespace databento::detail

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: ScopedFd

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `winsock2.h`

### Class: ScopedFd
**Methods**: ScopedFd, Get, Close


## Related Files

Based on includes and dependencies:
- `winsock2.h` (external)

## Testing and Usage

Potential test file: `tests/include/databento/detail/scoped_fd_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```