# Documentation: include/databento/live_threaded.hpp

## File Metadata

- **Path**: `include/databento/live_threaded.hpp`
- **Extension**: `.hpp`
- **Size**: 4912 bytes
- **Lines**: 122
- **Generated**: 2025-11-18T22:25:25.487808Z

## Original Source

```hpp
#pragma once

#include <chrono>
#include <cstdint>
#include <functional>  // function
#include <memory>      // unique_ptr
#include <optional>
#include <string>
#include <string_view>
#include <vector>

#include "databento/datetime.hpp"              // UnixNanos
#include "databento/detail/scoped_thread.hpp"  // ScopedThread
#include "databento/enums.hpp"                 // Schema, SType
#include "databento/live_subscription.hpp"
#include "databento/timeseries.hpp"  // MetadataCallback, RecordCallback

namespace databento {
// Forward declaration
class ILogReceiver;
class LiveBuilder;

// A client for interfacing with Databento's real-time and intraday replay
// market data API. This client provides a threaded event-driven API for
// receiving the next record. Unlike Historical, each instance of LiveThreaded
// is associated with a particular dataset.
class LiveThreaded {
 public:
  enum class ExceptionAction : std::uint8_t {
    // Start a new session. Return this instead of calling `Start`, which would
    // cause a deadlock.
    Restart,
    // Close the connection and stop the callback thread.
    Stop,
  };
  using ExceptionCallback = std::function<ExceptionAction(const std::exception&)>;

  static LiveBuilder Builder();

  LiveThreaded(const LiveThreaded&) = delete;
  LiveThreaded& operator=(const LiveThreaded&) = delete;
  LiveThreaded(LiveThreaded&& other) noexcept;
  LiveThreaded& operator=(LiveThreaded&& rhs) noexcept;
  ~LiveThreaded();

  /*
   * Getters
   */

  const std::string& Key() const;
  const std::string& Dataset() const;
  const std::string& Gateway() const;
  std::uint16_t Port() const;
  bool SendTsOut() const;
  VersionUpgradePolicy UpgradePolicy() const;
  std::optional<std::chrono::seconds> HeartbeatInterval() const;
  const std::vector<LiveSubscription>& Subscriptions() const;
  std::vector<LiveSubscription>& Subscriptions();

  /*
   * Methods
   */

  // Add a new subscription. A single client instance supports multiple
  // subscriptions. Note there is no unsubscribe method. Subscriptions end
  // when the client disconnects when it's destroyed.
  void Subscribe(const std::vector<std::string>& symbols, Schema schema,
                 SType stype_in);
  void Subscribe(const std::vector<std::string>& symbols, Schema schema, SType stype_in,
                 UnixNanos start);
  void Subscribe(const std::vector<std::string>& symbols, Schema schema, SType stype_in,
                 const std::string& start);
  void SubscribeWithSnapshot(const std::vector<std::string>& symbols, Schema schema,
                             SType stype_in);
  // Notifies the gateway to start sending messages for all subscriptions.
  // `metadata_callback` will be called exactly once, before any calls to
  // `record_callback`. `record_callback` will be called for records from all
  // subscriptions.
  //
  // This method should only be called once per instance.
  void Start(RecordCallback record_callback);
  void Start(MetadataCallback metadata_callback, RecordCallback record_callback);
  void Start(MetadataCallback metadata_callback, RecordCallback record_callback,
             ExceptionCallback exception_callback);
  // Closes the current connection, and attempts to reconnect to the gateway.
  void Reconnect();
  void Resubscribe();
  // Blocking wait with an optional timeout for the session to close when the
  // record_callback or the exception_callback return Stop.
  void BlockForStop();
  KeepGoing BlockForStop(std::chrono::milliseconds timeout);

 private:
  friend LiveBuilder;

  struct Impl;

  static void ProcessingThread(Impl* impl, MetadataCallback&& metadata_callback,
                               RecordCallback&& record_callback,
                               ExceptionCallback&& exception_callback);
  static ExceptionAction ExceptionHandler(Impl* impl,
                                          const ExceptionCallback& exception_callback,
                                          const std::exception& exc,
                                          std::string_view pretty_function_name,
                                          std::string_view message);

  LiveThreaded(ILogReceiver* log_receiver, std::string key, std::string dataset,
               bool send_ts_out, VersionUpgradePolicy upgrade_policy,
               std::optional<std::chrono::seconds> heartbeat_interval,
               std::size_t buffer_size, std::string user_agent_ext);
  LiveThreaded(ILogReceiver* log_receiver, std::string key, std::string dataset,
               std::string gateway, std::uint16_t port, bool send_ts_out,
               VersionUpgradePolicy upgrade_policy,
               std::optional<std::chrono::seconds> heartbeat_interval,
               std::size_t buffer_size, std::string user_agent_ext);

  // unique_ptr to be movable
  std::unique_ptr<Impl> impl_;
  detail::ScopedThread thread_;
};
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: ExceptionAction, LiveBuilder, LiveThreaded, ILogReceiver
**Structs**: Impl

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `chrono`
- `cstdint`
- `databento/datetime.hpp`
- `databento/detail/scoped_thread.hpp`
- `databento/enums.hpp`
- `databento/live_subscription.hpp`
- `databento/timeseries.hpp`
- `functional`
- `memory`
- `optional`
- `string`
- `string_view`
- `vector`

### Class: ILogReceiver


## Related Files

Based on includes and dependencies:
- `chrono` (external)
- `cstdint` (external)
- [databento/datetime.hpp](../include/databento/datetime.hpp_docs.md)
- [databento/detail/scoped_thread.hpp](../include/databento/detail/scoped_thread.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)
- [databento/live_subscription.hpp](../include/databento/live_subscription.hpp_docs.md)
- [databento/timeseries.hpp](../include/databento/timeseries.hpp_docs.md)
- `functional` (external)
- `memory` (external)
- `optional` (external)

## Testing and Usage

Potential test file: `tests/include/databento/live_threaded_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```