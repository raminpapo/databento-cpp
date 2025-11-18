# Documentation: tests/include/mock/mock_http_server.hpp

## File Metadata

- **Path**: `tests/include/mock/mock_http_server.hpp`
- **Extension**: `.hpp`
- **Size**: 2880 bytes
- **Lines**: 69
- **Generated**: 2025-11-18T22:25:25.607096Z

## Original Source

```hpp
#pragma once

#include <httplib.h>
#include <nlohmann/json.hpp>

#include <cstddef>
#include <map>
#include <memory>
#include <string>

#include "databento/detail/buffer.hpp"
#include "databento/detail/scoped_thread.hpp"
#include "databento/record.hpp"

namespace databento::tests::mock {
class MockHttpServer {
 public:
  explicit MockHttpServer(std::string api_key)
      : port_{server_.bind_to_any_port("localhost")}, api_key_{std::move(api_key)} {}
  MockHttpServer(MockHttpServer&&) = delete;
  MockHttpServer& operator=(MockHttpServer&&) = delete;
  MockHttpServer(const MockHttpServer&) = delete;
  MockHttpServer& operator=(const MockHttpServer&) = delete;
  ~MockHttpServer() { server_.stop(); }

  int ListenOnThread();
  void MockBadPostRequest(const std::string& path, const nlohmann::json& json);
  void MockGetJson(const std::string& path, const nlohmann::json& json);
  void MockGetJson(const std::string& path,
                   const std::map<std::string, std::string>& params,
                   const nlohmann::json& json);
  void MockGetJson(const std::string& path,
                   const std::map<std::string, std::string>& params,
                   const nlohmann::json& json, const nlohmann::json& warnings);
  void MockPostJson(const std::string& path,
                    const std::map<std::string, std::string>& params,
                    const nlohmann::json& json);
  void MockGetDbn(const std::string& path,
                  const std::map<std::string, std::string>& params,
                  const std::string& dbn_path);
  void MockPostDbn(const std::string& path,
                   const std::map<std::string, std::string>& params,
                   const std::string& dbn_path);
  void MockPostDbn(const std::string& path,
                   const std::map<std::string, std::string>& params, Record record,
                   std::size_t count, std::size_t chunk_size);
  void MockPostDbn(const std::string& path,
                   const std::map<std::string, std::string>& params, Record record,
                   std::size_t count, std::size_t extra_bytes, std::size_t chunk_size);

 private:
  using SharedConstBuffer = std::shared_ptr<const detail::Buffer>;

  static void CheckParams(const std::map<std::string, std::string>& params,
                          const httplib::Request& req);
  static void CheckFormParams(const std::map<std::string, std::string>& params,
                              const httplib::Request& req);
  static SharedConstBuffer EncodeToBuffer(const std::string& dbn_path);
  static httplib::Server::Handler MakeDbnStreamHandler(
      const std::map<std::string, std::string>& params, SharedConstBuffer&& buffer,
      std::size_t chunk_size);

  httplib::Server server_{};
  const int port_{};
  detail::ScopedThread listen_thread_;
  std::string api_key_;
};
}  // namespace databento::tests::mock

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: MockHttpServer

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstddef`
- `databento/detail/buffer.hpp`
- `databento/detail/scoped_thread.hpp`
- `databento/record.hpp`
- `httplib.h`
- `map`
- `memory`
- `nlohmann/json.hpp`
- `string`

### Class: MockHttpServer
**Methods**: MockPostJson, MockBadPostRequest, EncodeToBuffer, MakeDbnStreamHandler, MockHttpServer, stop, MockPostDbn, move, MockGetJson, bind_to_any_port


## Related Files

Based on includes and dependencies:
- `cstddef` (external)
- [databento/detail/buffer.hpp](../include/databento/detail/buffer.hpp_docs.md)
- [databento/detail/scoped_thread.hpp](../include/databento/detail/scoped_thread.hpp_docs.md)
- [databento/record.hpp](../include/databento/record.hpp_docs.md)
- `httplib.h` (external)
- `map` (external)
- `memory` (external)
- `nlohmann/json.hpp` (external)
- `string` (external)

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```