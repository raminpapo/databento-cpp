# Documentation: tests/cmake_import/project/main.cpp

## File Metadata

- **Path**: `tests/cmake_import/project/main.cpp`
- **Extension**: `.cpp`
- **Size**: 156 bytes
- **Lines**: 9
- **Generated**: 2025-11-18T22:25:25.601898Z

## Original Source

```cpp
#include <databento/record.hpp>

int main(int argc, char** argv) {
  databento::RecordHeader header{};
  std::cout << header.Size() << '\n';

  return 0;
}

```

## High-Level Overview

**Type**: C++ Implementation File


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/record.hpp`


## Related Files

Based on includes and dependencies:
- [databento/record.hpp](../include/databento/record.hpp_docs.md)

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```