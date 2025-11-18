# Documentation: tests/src/datetime_tests.cpp

## File Metadata

- **Path**: `tests/src/datetime_tests.cpp`
- **Extension**: `.cpp`
- **Size**: 352 bytes
- **Lines**: 14
- **Generated**: 2025-11-18T22:25:25.616572Z

## Original Source

```cpp
#include <gtest/gtest.h>

#include "databento/datetime.hpp"

namespace databento::tests {
TEST(DateFromIso8601IntTests, TestValid) {
  ASSERT_EQ(databento::DateFromIso8601Int(20201110), "2020-11-10");
}

TEST(DateFromIso8601IntTests, TestPadding) {
  ASSERT_EQ(databento::DateFromIso8601Int(20190801), "2019-08-01");
}
}  // namespace databento::tests

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 1

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/datetime.hpp`
- `gtest/gtest.h`


## Related Files

Based on includes and dependencies:
- [databento/datetime.hpp](../include/databento/datetime.hpp_docs.md)
- `gtest/gtest.h` (external)

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```