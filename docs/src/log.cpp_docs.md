# Documentation: src/log.cpp

## File Metadata

- **Path**: `src/log.cpp`
- **Extension**: `.cpp`
- **Size**: 2179 bytes
- **Lines**: 79
- **Generated**: 2025-11-18T22:25:25.570128Z

## Original Source

```cpp
#include "databento/log.hpp"

#include <iostream>
#include <memory>
#include <sstream>

#include "databento/system.hpp"
#include "databento/version.hpp"
#include "stream_op_helper.hpp"

databento::ILogReceiver* databento::ILogReceiver::Default() {
  static const std::unique_ptr<ILogReceiver> gDefaultLogger{
      std::make_unique<ConsoleLogReceiver>()};
  return gDefaultLogger.get();
}

using databento::ConsoleLogReceiver;

ConsoleLogReceiver::ConsoleLogReceiver()
    : ConsoleLogReceiver{LogLevel::Info, std::clog} {}
ConsoleLogReceiver::ConsoleLogReceiver(LogLevel min_level)
    : ConsoleLogReceiver{min_level, std::clog} {}
ConsoleLogReceiver::ConsoleLogReceiver(std::ostream& stream)
    : ConsoleLogReceiver{LogLevel::Info, stream} {}
ConsoleLogReceiver::ConsoleLogReceiver(LogLevel min_level, std::ostream& stream)
    : stream_{stream}, min_level_{min_level} {}

void ConsoleLogReceiver::Receive(LogLevel level, const std::string& msg) {
  if (ShouldLog(level)) {
    stream_ << level << ": " << msg;
    // Don't add a newline if `msg` ends in one
    if (msg.empty() || msg.back() != '\n') {
      stream_ << '\n';
    }
  }
}

namespace databento {
std::ostream& operator<<(std::ostream& out, LogLevel level) {
  out << ToString(level);
  return out;
}
const char* ToString(LogLevel level) {
  switch (level) {
    case LogLevel::Debug: {
      return "DEBUG";
    }
    case LogLevel::Info: {
      return "INFO";
    }
    case LogLevel::Warning: {
      return "WARN";
    }
    case LogLevel::Error: {
      return "ERROR";
    }
    default: {
      return "UNKNOWN";
    };
  }
}

void LogPlatformInfo() { LogPlatformInfo(ILogReceiver::Default()); }

void LogPlatformInfo(ILogReceiver* log_receiver) {
  std::ostringstream ss;
  StreamOpBuilder{ss}
      .SetSpacer(" ")
      .Build()
      .AddField("client_version", DATABENTO_VERSION)
      .AddField("compiler", DATABENTO_CXX_COMPILER_ID)
      .AddField("compiler_version", DATABENTO_CXX_COMPILER_VERSION)
      .AddField("os", DATABENTO_SYSTEM_ID)
      .AddField("os_version", DATABENTO_SYSTEM_VERSION)
      .Finish();
  log_receiver->Receive(LogLevel::Info, ss.str());
}
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 3

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/log.hpp`
- `databento/system.hpp`
- `databento/version.hpp`
- `iostream`
- `memory`
- `sstream`
- `stream_op_helper.hpp`


## Related Files

Based on includes and dependencies:
- [databento/log.hpp](../include/databento/log.hpp_docs.md)
- [databento/system.hpp](../include/databento/system.hpp_docs.md)
- [databento/version.hpp](../include/databento/version.hpp_docs.md)
- `iostream` (external)
- `memory` (external)
- `sstream` (external)
- `stream_op_helper.hpp` (external)

## Testing and Usage

Potential test file: `tests/src/log_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```