# Documentation: examples/live/readme.cpp

## File Metadata

- **Path**: `examples/live/readme.cpp`
- **Extension**: `.cpp`
- **Size**: 988 bytes
- **Lines**: 33
- **Generated**: 2025-11-18T22:25:17.302322Z

## Original Source

```cpp
// Duplicate of the example usage code from the README.md to ensure
// it compiles and to be able to clang-format it.
#include <chrono>
#include <databento/live.hpp>
#include <databento/symbol_map.hpp>
#include <iostream>
#include <thread>

namespace db = databento;

int main() {
  db::PitSymbolMap symbol_mappings;

  auto client = db::LiveThreaded::Builder()
                    .SetKeyFromEnv()
                    .SetDataset(db::Dataset::GlbxMdp3)
                    .BuildThreaded();

  auto handler = [&symbol_mappings](const db::Record& rec) {
    symbol_mappings.OnRecord(rec);
    if (const auto* trade = rec.GetIf<db::TradeMsg>()) {
      std::cout << "Received trade for " << symbol_mappings[trade->hd.instrument_id]
                << ':' << *trade << '\n';
    }
    return db::KeepGoing::Continue;
  };

  client.Subscribe({"ES.FUT"}, db::Schema::Trades, db::SType::Parent);
  client.Start(handler);
  std::this_thread::sleep_for(std::chrono::seconds{10});
  return 0;
}

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 2

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `chrono`
- `databento/live.hpp`
- `databento/symbol_map.hpp`
- `iostream`
- `thread`


## Related Files

Based on includes and dependencies:
- `chrono` (external)
- [databento/live.hpp](../include/databento/live.hpp_docs.md)
- [databento/symbol_map.hpp](../include/databento/symbol_map.hpp_docs.md)
- `iostream` (external)
- `thread` (external)

## Testing and Usage

Potential test file: `examples/live/readme_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```