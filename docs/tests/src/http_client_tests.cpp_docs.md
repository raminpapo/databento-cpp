# Documentation: tests/src/http_client_tests.cpp

## File Metadata

- **Path**: `tests/src/http_client_tests.cpp`
- **Extension**: `.cpp`
- **Size**: 1449 bytes
- **Lines**: 40
- **Generated**: 2025-11-18T22:25:25.635778Z

## Original Source

```cpp
#include <gmock/gmock.h>
#include <gtest/gtest.h>
#include <nlohmann/json.hpp>

#include "databento/detail/http_client.hpp"
#include "databento/log.hpp"
#include "mock/mock_http_server.hpp"
#include "mock/mock_log_receiver.hpp"

namespace databento::detail::tests {
class HttpClientTests : public ::testing::Test {
 protected:
  static constexpr auto kApiKey = "HIST_SECRET";

  databento::tests::mock::MockHttpServer mock_server_{kApiKey};
};

TEST_F(HttpClientTests, TestLogWarnings) {
  const nlohmann::json warnings{"DeprecationWarning: stype product_id is deprecated",
                                "Warning: Large request"};
  mock_server_.MockGetJson("/warn", {}, {}, warnings);
  const auto port = mock_server_.ListenOnThread();
  databento::tests::mock::MockLogReceiver mock_logger{
      [](auto call_count, databento::LogLevel level, const std::string& msg) {
        EXPECT_EQ(level, LogLevel::Warning);
        if (call_count == 0) {
          EXPECT_THAT(msg,
                      testing::EndsWith(
                          "Server DeprecationWarning: stype product_id is deprecated"));
        } else {
          EXPECT_THAT(msg, testing::EndsWith("Server Warning: Large request"));
        }
      }};
  HttpClient target{&mock_logger, kApiKey, "localhost",
                    static_cast<std::uint16_t>(port)};
  target.GetJson("/warn", {});
  ASSERT_EQ(mock_logger.CallCount(), 2);
}
}  // namespace databento::detail::tests

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 1

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/detail/http_client.hpp`
- `databento/log.hpp`
- `gmock/gmock.h`
- `gtest/gtest.h`
- `mock/mock_http_server.hpp`
- `mock/mock_log_receiver.hpp`
- `nlohmann/json.hpp`

### Class: HttpClientTests


## Related Files

Based on includes and dependencies:
- [databento/detail/http_client.hpp](../include/databento/detail/http_client.hpp_docs.md)
- [databento/log.hpp](../include/databento/log.hpp_docs.md)
- `gmock/gmock.h` (external)
- `gtest/gtest.h` (external)
- `mock/mock_http_server.hpp` (external)
- `mock/mock_log_receiver.hpp` (external)
- `nlohmann/json.hpp` (external)

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```