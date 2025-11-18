# Documentation: include/databento/detail/http_client.hpp

## File Metadata

- **Path**: `include/databento/detail/http_client.hpp`
- **Extension**: `.hpp`
- **Size**: 1750 bytes
- **Lines**: 49
- **Generated**: 2025-11-18T22:25:25.455357Z

## Original Source

```hpp
#pragma once

// Ensure proper compilation when used outside of CMake, such
// as when installed at the system level
#ifndef CPPHTTPLIB_OPENSSL_SUPPORT
#define CPPHTTPLIB_OPENSSL_SUPPORT
#endif
#include <httplib.h>
#include <nlohmann/json.hpp>

#include <cstdint>
#include <string>

namespace databento {
class ILogReceiver;
namespace detail {
class HttpClient {
 public:
  HttpClient(ILogReceiver* log_receiver, const std::string& key,
             const std::string& gateway);
  HttpClient(ILogReceiver* log_receiver, const std::string& key,
             const std::string& gateway, std::uint16_t port);

  nlohmann::json GetJson(const std::string& path, const httplib::Params& params);
  nlohmann::json PostJson(const std::string& path, const httplib::Params& form_params);
  void GetRawStream(const std::string& path, const httplib::Params& params,
                    const httplib::ContentReceiver& callback);
  void PostRawStream(const std::string& path, const httplib::Params& form_params,
                     const httplib::ContentReceiver& callback);

 private:
  static bool IsErrorStatus(int status_code);
  static void CheckStatusAndStreamRes(const std::string& path, int status_code,
                                      std::string&& err_body,
                                      const httplib::Result& res);

  httplib::ResponseHandler MakeStreamResponseHandler(int& out_status);
  nlohmann::json CheckAndParseResponse(const std::string& path,
                                       httplib::Result&& res) const;
  void CheckWarnings(const httplib::Response& response) const;

  static const httplib::Headers kHeaders;

  ILogReceiver* log_receiver_;
  httplib::Client client_;
};
}  // namespace detail
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: detail, databento
**Classes**: ILogReceiver, HttpClient

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstdint`
- `httplib.h`
- `nlohmann/json.hpp`
- `string`

### Class: ILogReceiver
**Methods**: IsErrorStatus, PostRawStream, GetJson, MakeStreamResponseHandler, CheckWarnings, PostJson, CheckStatusAndStreamRes, GetRawStream, HttpClient, CheckAndParseResponse


## Related Files

Based on includes and dependencies:
- `cstdint` (external)
- `httplib.h` (external)
- `nlohmann/json.hpp` (external)
- `string` (external)

## Testing and Usage

Potential test file: `tests/include/databento/detail/http_client_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```