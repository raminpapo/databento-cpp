# Documentation: tests/include/temp_file.hpp

## File Metadata

- **Path**: `tests/include/temp_file.hpp`
- **Extension**: `.hpp`
- **Size**: 1170 bytes
- **Lines**: 46
- **Generated**: 2025-11-18T22:25:25.612844Z

## Original Source

```hpp
#pragma once

#include <gtest/gtest.h>  // EXPECT_EQ

#include <cassert>  // assert
#include <filesystem>
#include <fstream>  // ifstream
#include <string>
#include <utility>  // move

#include "databento/exceptions.hpp"

namespace databento {
// A RAII for creating a file on construction and removing it when the class
// goes out of scope.
class TempFile {
 public:
  explicit TempFile(std::filesystem::path path) : path_{std::move(path)} {
    std::ifstream f{path_};
    if (Exists()) {
      throw InvalidArgumentError{
          "TempFile::TempFile", "path",
          "File at path " + path_.string() + " shouldn't already exist"};
    }
  }
  TempFile(const TempFile&) = delete;
  TempFile& operator=(const TempFile&) = delete;
  TempFile(TempFile&&) = default;
  TempFile& operator=(TempFile&&) = default;
  ~TempFile() {
    const bool ret = std::filesystem::remove(path_);
    EXPECT_TRUE(ret) << "TempFile at " << path_ << " did not exist";
  }

  const std::filesystem::path& Path() const { return path_; }

  bool Exists() const {
    std::ifstream f{path_};
    return f.good();
  }

 private:
  std::filesystem::path path_;
};
}  // namespace databento

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: databento
**Classes**: TempFile

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `cassert`
- `databento/exceptions.hpp`
- `filesystem`
- `fstream`
- `gtest/gtest.h`
- `string`
- `utility`

### Class: TempFile
**Methods**: TempFile, move


## Related Files

Based on includes and dependencies:
- `cassert` (external)
- [databento/exceptions.hpp](../include/databento/exceptions.hpp_docs.md)
- `filesystem` (external)
- `fstream` (external)
- `gtest/gtest.h` (external)
- `string` (external)
- `utility` (external)

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```