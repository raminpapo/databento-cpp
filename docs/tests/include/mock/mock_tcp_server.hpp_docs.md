# Documentation: tests/include/mock/mock_tcp_server.hpp

## File Metadata

- **Path**: `tests/include/mock/mock_tcp_server.hpp`
- **Extension**: `.hpp`
- **Size**: 1226 bytes
- **Lines**: 46
- **Generated**: 2025-11-18T22:25:25.611675Z

## Original Source

```hpp
#pragma once

#include <cstdint>
#include <functional>  // function
#include <mutex>
#include <string>
#include <utility>  // move

#include "databento/detail/scoped_fd.hpp"      // ScopedFd
#include "databento/detail/scoped_thread.hpp"  // ScopedThread

namespace databento::tests::mock {
class MockTcpServer {
 public:
  MockTcpServer();
  explicit MockTcpServer(std::function<void(MockTcpServer&)> serve_fn);

  static std::pair<std::uint16_t, detail::Socket> InitSocket();
  static std::pair<std::uint16_t, detail::Socket> InitSocket(std::uint16_t port);

  std::uint16_t Port() const { return port_; }
  // Set the data the server will send to its client.
  void SetSend(std::string send);
  // Wait for the server to receive data. Returns the data the server receives.
  std::string AwaitReceived() const;

  void Accept();
  void Receive();
  void Send();
  void Close();

 private:
  void Serve();
  detail::Socket InitSocketAndSetPort();

  std::uint16_t port_{};
  detail::ScopedFd socket_{};
  detail::ScopedFd conn_fd_{};
  std::string received_;
  mutable std::mutex received_mutex_;
  std::string send_;
  mutable std::mutex send_mutex_;
  detail::ScopedThread thread_;
};
}  // namespace databento::tests::mock

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: MockTcpServer

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cstdint`
- `databento/detail/scoped_fd.hpp`
- `databento/detail/scoped_thread.hpp`
- `functional`
- `mutex`
- `string`
- `utility`

### Class: MockTcpServer
**Methods**: SetSend, MockTcpServer, Receive, InitSocketAndSetPort, InitSocket, Serve, Port, Close, Send, Accept


## Related Files

Based on includes and dependencies:
- `cstdint` (external)
- [databento/detail/scoped_fd.hpp](../include/databento/detail/scoped_fd.hpp_docs.md)
- [databento/detail/scoped_thread.hpp](../include/databento/detail/scoped_thread.hpp_docs.md)
- `functional` (external)
- `mutex` (external)
- `string` (external)
- `utility` (external)

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```