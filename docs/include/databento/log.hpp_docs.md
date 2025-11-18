# Documentation: include/databento/log.hpp

## File Metadata

- **Path**: `include/databento/log.hpp`
- **Extension**: `.hpp`
- **Size**: 1328 bytes
- **Lines**: 54
- **Generated**: 2025-11-18T22:25:25.489520Z

## Original Source

```hpp
#pragma once

#include <cstdint>
#include <iosfwd>  // ostream
#include <string>

namespace databento {
enum class LogLevel : std::uint8_t {
  Debug,
  Info,
  Warning,
  Error,
};

class ILogReceiver {
 public:
  static ILogReceiver* Default();

  virtual ~ILogReceiver() = default;

  virtual void Receive(databento::LogLevel level, const std::string& msg) = 0;
  virtual bool ShouldLog(databento::LogLevel) const { return true; }
};

class NullLogReceiver : public ILogReceiver {
 public:
  void Receive(databento::LogLevel, const std::string&) override {}
  bool ShouldLog(databento::LogLevel) const override { return false; }
};

class ConsoleLogReceiver : public ILogReceiver {
 public:
  ConsoleLogReceiver();
  explicit ConsoleLogReceiver(LogLevel min_level);
  explicit ConsoleLogReceiver(std::ostream& stream);
  ConsoleLogReceiver(LogLevel min_level, std::ostream& stream);

  void Receive(LogLevel level, const std::string& msg) override;
  bool ShouldLog(databento::LogLevel level) const override {
    return level >= min_level_;
  }

 private:
  std::ostream& stream_;
  const databento::LogLevel min_level_;
};

std::ostream& operator<<(std::ostream& out, LogLevel level);
const char* ToString(LogLevel level);

void LogPlatformInfo();
void LogPlatformInfo(ILogReceiver* log_receiver);
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: ConsoleLogReceiver, ILogReceiver, LogLevel, NullLogReceiver

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstdint`
- `iosfwd`
- `string`

### Class: LogLevel

### Class: ILogReceiver
**Methods**: Receive, Default, ILogReceiver, ShouldLog

### Class: NullLogReceiver
**Methods**: Receive, ShouldLog

### Class: ConsoleLogReceiver
**Methods**: Receive, ConsoleLogReceiver, ShouldLog


## Related Files

Based on includes and dependencies:
- `cstdint` (external)
- `iosfwd` (external)
- `string` (external)

## Testing and Usage

Potential test file: `tests/include/databento/log_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```