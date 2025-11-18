# Documentation: examples/historical/timeseries_get_range.cpp

## File Metadata

- **Path**: `examples/historical/timeseries_get_range.cpp`
- **Extension**: `.cpp`
- **Size**: 725 bytes
- **Lines**: 24
- **Generated**: 2025-11-18T22:25:17.297736Z

## Original Source

```cpp
#include <iostream>

#include "databento/constants.hpp"
#include "databento/enums.hpp"
#include "databento/historical.hpp"

namespace db = databento;

int main() {
  auto client = db::Historical::Builder().SetKeyFromEnv().Build();
  const auto limit = 1000;
  client.TimeseriesGetRange(
      db::dataset::kGlbxMdp3, db::DateTimeRange<std::string>{"2022-10-03"}, {"ESZ2"},
      db::Schema::Trades, db::SType::RawSymbol, db::SType::InstrumentId, limit,
      [](db::Metadata&& metadata) { std::cout << metadata << '\n'; },
      [](const db::Record& record) {
        const auto& trade_msg = record.Get<db::TradeMsg>();
        std::cout << trade_msg << '\n';
        return db::KeepGoing::Continue;
      });

  return 0;
}

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 1

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/constants.hpp`
- `databento/enums.hpp`
- `databento/historical.hpp`
- `iostream`


## Related Files

Based on includes and dependencies:
- [databento/constants.hpp](../include/databento/constants.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)
- [databento/historical.hpp](../include/databento/historical.hpp_docs.md)
- `iostream` (external)

## Testing and Usage

Potential test file: `examples/historical/timeseries_get_range_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```