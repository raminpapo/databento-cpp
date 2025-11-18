# Documentation: tests/include/mock/mock_log_receiver.hpp

## File Metadata

- **Path**: `tests/include/mock/mock_log_receiver.hpp`
- **Extension**: `.hpp`
- **Size**: 1455 bytes
- **Lines**: 49
- **Generated**: 2025-11-18T22:25:25.608970Z

## Original Source

```hpp
#pragma once

#include <gtest/gtest.h>

#include <cstddef>
#include <functional>
#include <utility>

#include "databento/log.hpp"

namespace databento::tests::mock {
class MockLogReceiver : public databento::ILogReceiver {
 public:
  using LogCallback =
      std::function<void(std::size_t, databento::LogLevel, const std::string&)>;

  explicit MockLogReceiver(LogCallback callback)
      : MockLogReceiver{LogLevel::Info, std::move(callback)} {}
  MockLogReceiver(LogLevel min_level, LogCallback callback)
      : callback_{std::move(callback)}, min_level_{min_level} {}

  static MockLogReceiver AssertNoLogs(databento::LogLevel min_level) {
    return MockLogReceiver{min_level, [min_level](auto, databento::LogLevel level,
                                                  const std::string& msg) {
                             FAIL() << "Received unexpected log message with level "
                                    << level << ": " << msg;
                           }};
  }

  void Receive(databento::LogLevel level, const std::string& msg) override {
    if (level >= min_level_) {
      callback_(call_count_, level, msg);
      ++call_count_;
    }
  }

  bool ShouldLog(databento::LogLevel level) const override {
    return level >= min_level_;
  }

  std::size_t CallCount() const { return call_count_; }

 private:
  LogCallback callback_;
  LogLevel min_level_{};
  std::size_t call_count_{};
};
}  // namespace databento::tests::mock

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: MockLogReceiver

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstddef`
- `databento/log.hpp`
- `functional`
- `gtest/gtest.h`
- `utility`

### Class: MockLogReceiver
**Methods**: move, FAIL, void, AssertNoLogs, MockLogReceiver


## Related Files

Based on includes and dependencies:
- `cstddef` (external)
- [databento/log.hpp](../include/databento/log.hpp_docs.md)
- `functional` (external)
- `gtest/gtest.h` (external)
- `utility` (external)

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```