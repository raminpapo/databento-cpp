# Documentation: examples/historical/symbology_resolve.cpp

## File Metadata

- **Path**: `examples/historical/symbology_resolve.cpp`
- **Extension**: `.cpp`
- **Size**: 901 bytes
- **Lines**: 32
- **Generated**: 2025-11-18T22:25:17.296695Z

## Original Source

```cpp
#include <iostream>
#include <vector>

#include "databento/datetime.hpp"
#include "databento/enums.hpp"
#include "databento/historical.hpp"
#include "databento/symbology.hpp"

namespace db = databento;

int main(int argc, char* argv[]) {
  if (argc < 6) {
    std::cerr << "USAGE: symbology-resolve <DATASET> <STYPE_IN> <STYPE_OUT> "
                 "<DATE> <SYMBOLS...>\n";
    return 1;
  }
  const auto stype_in = db::FromString<db::SType>(argv[2]);
  const auto stype_out = db::FromString<db::SType>(argv[3]);

  std::vector<std::string> symbols;
  for (int i = 5; i < argc; ++i) {
    symbols.emplace_back(argv[i]);
  }

  auto client = db::Historical::Builder().SetKeyFromEnv().Build();
  const db::SymbologyResolution resolution = client.SymbologyResolve(
      argv[1], symbols, stype_in, stype_out, db::DateTimeRange<std::string>{argv[4]});
  std::cout << resolution << '\n';

  return 0;
}

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 1

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/datetime.hpp`
- `databento/enums.hpp`
- `databento/historical.hpp`
- `databento/symbology.hpp`
- `iostream`
- `vector`


## Related Files

Based on includes and dependencies:
- [databento/datetime.hpp](../include/databento/datetime.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)
- [databento/historical.hpp](../include/databento/historical.hpp_docs.md)
- [databento/symbology.hpp](../include/databento/symbology.hpp_docs.md)
- `iostream` (external)
- `vector` (external)

## Testing and Usage

Potential test file: `examples/historical/symbology_resolve_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```