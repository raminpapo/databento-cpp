# Documentation: src/flag_set.cpp

## File Metadata

- **Path**: `src/flag_set.cpp`
- **Extension**: `.cpp`
- **Size**: 1204 bytes
- **Lines**: 43
- **Generated**: 2025-11-18T22:25:25.553805Z

## Original Source

```cpp
#include "databento/flag_set.hpp"

#include <array>

#include "stream_op_helper.hpp"

namespace databento {
std::ostream& operator<<(std::ostream& stream, FlagSet flag_set) {
  const std::array<std::pair<bool (FlagSet::*)() const, const char*>, 7>
      kFlagsAndNames = {{
          {&FlagSet::IsLast, "LAST"},
          {&FlagSet::IsTob, "TOB"},
          {&FlagSet::IsSnapshot, "SNAPSHOT"},
          {&FlagSet::IsMbp, "MBP"},
          {&FlagSet::IsBadTsRecv, "BAD_TS_RECV"},
          {&FlagSet::IsMaybeBadBook, "MAYBE_BAD_BOOK"},
          {&FlagSet::IsPublisherSpecific, "PUBLISHER_SPECIFIC"},
      }};

  bool has_written_flag = false;
  for (const auto& [flag, name] : kFlagsAndNames) {
    if ((flag_set.*flag)()) {
      if (has_written_flag) {
        stream << " | " << name;
      } else {
        stream << name;
        has_written_flag = true;
      }
    }
  }
  // Cast to uint16_t to avoid being formatted as char
  const auto raw = static_cast<std::uint16_t>(flag_set.Raw());
  if (has_written_flag) {
    stream << " (" << raw << ')';
  } else {
    stream << raw;
  }
  return stream;
}

std::string ToString(FlagSet flags) { return MakeString(flags); }
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Implementation File


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `array`
- `databento/flag_set.hpp`
- `stream_op_helper.hpp`


## Related Files

Based on includes and dependencies:
- `array` (external)
- [databento/flag_set.hpp](../include/databento/flag_set.hpp_docs.md)
- `stream_op_helper.hpp` (external)

## Testing and Usage

Potential test file: `tests/src/flag_set_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```