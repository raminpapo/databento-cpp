# Documentation: tests/src/live_tests.cpp

## File Metadata

- **Path**: `tests/src/live_tests.cpp`
- **Extension**: `.cpp`
- **Size**: 1003 bytes
- **Lines**: 33
- **Generated**: 2025-11-18T22:25:25.640233Z

## Original Source

```cpp
#include <gtest/gtest.h>

#include "databento/constants.hpp"   // dataset
#include "databento/exceptions.hpp"  // Exception, InvalidArgumentError
#include "databento/live.hpp"
#include "mock/mock_tcp_server.hpp"  // MockTcpServer

namespace {
constexpr auto kKey = "32-character-with-lots-of-filler";
}

namespace databento::tests {
TEST(LiveBuilderTests, TestShortKey) {
  constexpr auto kKey = "SHORT_SECRET";
  ASSERT_THROW(databento::LiveBuilder().SetKey(kKey), InvalidArgumentError);
}

TEST(LiveBuilderTests, TestMissingKey) {
  ASSERT_THROW(databento::LiveBuilder()
                   .SetDataset(databento::dataset::kXnasItch)
                   .BuildThreaded(),
               Exception);
}

TEST(LiveBuilderTests, TestMissingDataset) {
  ASSERT_THROW(databento::LiveBuilder().SetKey(kKey).BuildThreaded(), Exception);
}

TEST(LiveBuilderTests, TestSetKeyFromEnvMissing) {
  ASSERT_THROW(databento::LiveBuilder().SetKeyFromEnv().BuildThreaded(), Exception);
}
}  // namespace databento::tests

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 1

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/constants.hpp`
- `databento/exceptions.hpp`
- `databento/live.hpp`
- `gtest/gtest.h`
- `mock/mock_tcp_server.hpp`


## Related Files

Based on includes and dependencies:
- [databento/constants.hpp](../include/databento/constants.hpp_docs.md)
- [databento/exceptions.hpp](../include/databento/exceptions.hpp_docs.md)
- [databento/live.hpp](../include/databento/live.hpp_docs.md)
- `gtest/gtest.h` (external)
- `mock/mock_tcp_server.hpp` (external)

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```