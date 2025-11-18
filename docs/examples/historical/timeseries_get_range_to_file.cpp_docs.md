# Documentation: examples/historical/timeseries_get_range_to_file.cpp

## File Metadata

- **Path**: `examples/historical/timeseries_get_range_to_file.cpp`
- **Extension**: `.cpp`
- **Size**: 826 bytes
- **Lines**: 24
- **Generated**: 2025-11-18T22:25:17.298654Z

## Original Source

```cpp
#include "databento/constants.hpp"
#include "databento/datetime.hpp"
#include "databento/dbn_file_store.hpp"
#include "databento/enums.hpp"
#include "databento/historical.hpp"
#include "databento/record.hpp"

namespace db = databento;

int main() {
  auto client = db::Historical::Builder().SetKeyFromEnv().Build();
  const auto limit = 1000;
  db::DbnFileStore dbn_file_store = client.TimeseriesGetRangeToFile(
      db::dataset::kGlbxMdp3, {"2022-10-03T00:00", "2022-10-04T00:00"}, {"ESZ2"},
      db::Schema::Ohlcv1M, db::SType::RawSymbol, db::SType::InstrumentId, limit,
      "ESZ2-ohlcv1m-20201003-20201004.dbn.zst");
  dbn_file_store.Replay([](const db::Record record) {
    const auto& ohlcv_bar = record.Get<db::OhlcvMsg>();
    std::cout << ohlcv_bar << '\n';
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
- `databento/datetime.hpp`
- `databento/dbn_file_store.hpp`
- `databento/enums.hpp`
- `databento/historical.hpp`
- `databento/record.hpp`


## Related Files

Based on includes and dependencies:
- [databento/constants.hpp](../include/databento/constants.hpp_docs.md)
- [databento/datetime.hpp](../include/databento/datetime.hpp_docs.md)
- [databento/dbn_file_store.hpp](../include/databento/dbn_file_store.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)
- [databento/historical.hpp](../include/databento/historical.hpp_docs.md)
- [databento/record.hpp](../include/databento/record.hpp_docs.md)

## Testing and Usage

Potential test file: `examples/historical/timeseries_get_range_to_file_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```