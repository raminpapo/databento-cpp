# Documentation: include/databento/detail/scoped_thread.hpp

## File Metadata

- **Path**: `include/databento/detail/scoped_thread.hpp`
- **Extension**: `.hpp`
- **Size**: 1053 bytes
- **Lines**: 39
- **Generated**: 2025-11-18T22:25:25.459915Z

## Original Source

```hpp
#pragma once

#include <thread>
#include <utility>  // forward, move

namespace databento::detail {
// An RAII thread that joins if necessary on destruction, like std::jthread in
// C++20.
class ScopedThread {
 public:
  ScopedThread() noexcept = default;
  template <typename F, typename... A>
  explicit ScopedThread(F&& func, A&&... args)
      : thread_{std::forward<F>(func), std::forward<A>(args)...} {}
  ScopedThread(ScopedThread&& other) noexcept : thread_{std::move(other.thread_)} {}
  ScopedThread& operator=(ScopedThread&& other) noexcept {
    if (Joinable()) {
      Join();
    }
    thread_ = std::move(other.thread_);
    return *this;
  }
  ScopedThread(const ScopedThread&) = delete;
  ScopedThread& operator=(const ScopedThread&) = delete;
  ~ScopedThread() {
    if (Joinable()) {
      Join();
    }
  }

  std::thread::id Id() const { return thread_.get_id(); }
  bool Joinable() const { return thread_.joinable(); }
  void Join() { return thread_.join(); }

 private:
  std::thread thread_;
};
}  // namespace databento::detail

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: ScopedThread

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `thread`
- `utility`

### Class: ScopedThread
**Methods**: if, ScopedThread, join, move, Join, Id, get_id, Joinable, joinable


## Related Files

Based on includes and dependencies:
- `thread` (external)
- `utility` (external)

## Testing and Usage

Potential test file: `tests/include/databento/detail/scoped_thread_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```