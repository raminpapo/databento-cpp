# Documentation: include/databento/symbology.hpp

## File Metadata

- **Path**: `include/databento/symbology.hpp`
- **Extension**: `.hpp`
- **Size**: 1325 bytes
- **Lines**: 39
- **Generated**: 2025-11-18T22:25:25.503691Z

## Original Source

```hpp
#pragma once

#include <ostream>
#include <string>
#include <unordered_map>
#include <vector>

#include "databento/dbn.hpp"
#include "databento/enums.hpp"
#include "databento/symbol_map.hpp"

namespace databento {
// Sentinel value for requesting all symbols
static const std::vector<std::string> kAllSymbols{"ALL_SYMBOLS"};

struct SymbologyResolution {
  std::unordered_map<std::string, std::vector<MappingInterval>> mappings;
  std::vector<std::string> partial;
  std::vector<std::string> not_found;
  SType stype_in;
  SType stype_out;

  TsSymbolMap CreateSymbolMap() const;
};

// Converts a vector of symbols to a comma-delineated string for sending to
// Databento's historical and live APIs.
//
// Throws InvalidArgumentError if symbols is empty or the iterator range is
// empty.
std::string JoinSymbolStrings(const std::string& method_name,
                              std::vector<std::string>::const_iterator symbols_begin,
                              std::vector<std::string>::const_iterator symbols_end);
std::string JoinSymbolStrings(const std::string& method_name,
                              const std::vector<std::string>& symbols);
std::string ToString(const SymbologyResolution& sym_res);
std::ostream& operator<<(std::ostream& stream, const SymbologyResolution& sym_res);
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Structs**: SymbologyResolution

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/dbn.hpp`
- `databento/enums.hpp`
- `databento/symbol_map.hpp`
- `ostream`
- `string`
- `unordered_map`
- `vector`


## Related Files

Based on includes and dependencies:
- [databento/dbn.hpp](../include/databento/dbn.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)
- [databento/symbol_map.hpp](../include/databento/symbol_map.hpp_docs.md)
- `ostream` (external)
- `string` (external)
- `unordered_map` (external)
- `vector` (external)

## Testing and Usage

Potential test file: `tests/include/databento/symbology_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```