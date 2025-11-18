# Documentation: include/databento/live_blocking.hpp

## File Metadata

- **Path**: `include/databento/live_blocking.hpp`
- **Extension**: `.hpp`
- **Size**: 5301 bytes
- **Lines**: 137
- **Generated**: 2025-11-18T22:25:25.484606Z

## Original Source

```hpp
#pragma once

#include <array>
#include <chrono>  // milliseconds
#include <cstddef>
#include <cstdint>
#include <optional>
#include <string>
#include <string_view>
#include <vector>

#include "databento/datetime.hpp"  // UnixNanos
#include "databento/dbn.hpp"       // Metadata
#include "databento/detail/buffer.hpp"
#include "databento/detail/tcp_client.hpp"  // TcpClient
#include "databento/enums.hpp"              // Schema, SType, VersionUpgradePolicy
#include "databento/live_subscription.hpp"
#include "databento/record.hpp"  // Record, RecordHeader

namespace databento {
// Forward declaration
class ILogReceiver;
class LiveBuilder;
class LiveThreaded;

// A client for interfacing with Databento's real-time and intraday replay
// market data API. This client provides a blocking API for getting the next
// record. Unlike Historical, each instance of LiveBlocking is associated with a
// particular dataset.
class LiveBlocking {
 public:
  static LiveBuilder Builder();

  /*
   * Getters
   */

  const std::string& Key() const { return key_; }
  const std::string& Dataset() const { return dataset_; }
  const std::string& Gateway() const { return gateway_; }
  std::uint16_t Port() const { return port_; }
  bool SendTsOut() const { return send_ts_out_; }
  VersionUpgradePolicy UpgradePolicy() const { return upgrade_policy_; }
  std::optional<std::chrono::seconds> HeartbeatInterval() const {
    return heartbeat_interval_;
  }
  const std::vector<LiveSubscription>& Subscriptions() const { return subscriptions_; }
  std::vector<LiveSubscription>& Subscriptions() { return subscriptions_; }

  /*
   * Methods
   */

  // Add a new subscription. A single client instance supports multiple
  // subscriptions. Note there is no unsubscribe method. Subscriptions end
  // when the client disconnects in its destructor.
  void Subscribe(const std::vector<std::string>& symbols, Schema schema,
                 SType stype_in);
  void Subscribe(const std::vector<std::string>& symbols, Schema schema, SType stype_in,
                 UnixNanos start);
  void Subscribe(const std::vector<std::string>& symbols, Schema schema, SType stype_in,
                 const std::string& start);
  void SubscribeWithSnapshot(const std::vector<std::string>& symbols, Schema schema,
                             SType stype_in);
  // Notifies the gateway to start sending messages for all subscriptions.
  //
  // This method should only be called once per instance.
  Metadata Start();
  // Block on getting the next record. The returned reference is valid until
  // this method is called again.
  //
  // This method should only be called after `Start`.
  const Record& NextRecord();
  // Block on getting the next record. The returned pointer is valid until
  // this method is called again. Will return `nullptr` if the `timeout` is
  // reached.
  //
  // This method should only be called after `Start`.
  const Record* NextRecord(std::chrono::milliseconds timeout);
  // Stops the session with the gateway. Once stopped, the session cannot be
  // restarted.
  void Stop();
  // Closes the current connection and attempts to reconnect to the gateway.
  void Reconnect();
  // Resubscribes to all subscriptions, removing the original `start` time, if
  // any. Usually performed after a `Reconnect()`.
  void Resubscribe();

 private:
  friend LiveBuilder;
  friend LiveThreaded;

  LiveBlocking(ILogReceiver* log_receiver, std::string key, std::string dataset,
               bool send_ts_out, VersionUpgradePolicy upgrade_policy,
               std::optional<std::chrono::seconds> heartbeat_interval,
               std::size_t buffer_size, std::string user_agent_ext);
  LiveBlocking(ILogReceiver* log_receiver, std::string key, std::string dataset,
               std::string gateway, std::uint16_t port, bool send_ts_out,
               VersionUpgradePolicy upgrade_policy,
               std::optional<std::chrono::seconds> heartbeat_interval,
               std::size_t buffer_size, std::string user_agent_ext);

  std::string DetermineGateway() const;
  std::uint64_t Authenticate();
  std::string DecodeChallenge();
  std::string GenerateCramReply(std::string_view challenge_key);
  std::string EncodeAuthReq(std::string_view auth);
  std::uint64_t DecodeAuthResp();
  void IncrementSubCounter();
  void Subscribe(std::string_view sub_msg, const std::vector<std::string>& symbols,
                 bool use_snapshot);
  detail::TcpClient::Result FillBuffer(std::chrono::milliseconds timeout);
  RecordHeader* BufferRecordHeader();

  static constexpr std::size_t kMaxStrLen = 24L * 1024;

  ILogReceiver* log_receiver_;
  const std::string key_;
  const std::string dataset_;
  const std::string gateway_;
  const std::string user_agent_ext_;
  const std::uint16_t port_;
  const bool send_ts_out_;
  std::uint8_t version_{};
  const VersionUpgradePolicy upgrade_policy_;
  const std::optional<std::chrono::seconds> heartbeat_interval_;
  detail::TcpClient client_;
  std::uint32_t sub_counter_{};
  std::vector<LiveSubscription> subscriptions_;
  detail::Buffer buffer_;
  // Must be 8-byte aligned for records
  alignas(RecordHeader) std::array<std::byte, kMaxRecordLen> compat_buffer_{};
  std::uint64_t session_id_;
  Record current_record_{nullptr};
};
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: LiveBlocking, LiveBuilder, LiveThreaded, ILogReceiver

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `array`
- `chrono`
- `cstddef`
- `cstdint`
- `databento/datetime.hpp`
- `databento/dbn.hpp`
- `databento/detail/buffer.hpp`
- `databento/detail/tcp_client.hpp`
- `databento/enums.hpp`
- `databento/live_subscription.hpp`
- `databento/record.hpp`
- `optional`
- `string`
- `string_view`
- `vector`

### Class: ILogReceiver
**Methods**: NextRecord, Resubscribe, FillBuffer, Reconnect, DecodeAuthResp, HeartbeatInterval, Dataset, SendTsOut, EncodeAuthReq, Builder


## Related Files

Based on includes and dependencies:
- `array` (external)
- `chrono` (external)
- `cstddef` (external)
- `cstdint` (external)
- [databento/datetime.hpp](../include/databento/datetime.hpp_docs.md)
- [databento/dbn.hpp](../include/databento/dbn.hpp_docs.md)
- [databento/detail/buffer.hpp](../include/databento/detail/buffer.hpp_docs.md)
- [databento/detail/tcp_client.hpp](../include/databento/detail/tcp_client.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)
- [databento/live_subscription.hpp](../include/databento/live_subscription.hpp_docs.md)

## Testing and Usage

Potential test file: `tests/include/databento/live_blocking_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```