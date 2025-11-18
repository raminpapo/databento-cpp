# Documentation: include/databento/detail/json_helpers.hpp

## File Metadata

- **Path**: `include/databento/detail/json_helpers.hpp`
- **Extension**: `.hpp`
- **Size**: 3529 bytes
- **Lines**: 98
- **Generated**: 2025-11-18T22:25:25.456870Z

## Original Source

```hpp
#pragma once

#include <date/date.h>
#include <nlohmann/json.hpp>

#include <map>  // multimap
#include <optional>
#include <string>
#include <string_view>
#include <vector>

#include "databento/datetime.hpp"    // UnixNanos
#include "databento/enums.hpp"       // FromString
#include "databento/exceptions.hpp"  // JsonResponseError

namespace httplib {
using Params = std::multimap<std::string, std::string>;
}

namespace databento::detail {
void SetIfNotEmpty(httplib::Params* params, const std::string& key,
                   const std::string& value);
void SetIfNotEmpty(httplib::Params* params, const std::string& key,
                   const std::vector<databento::JobState>& states);

template <typename T>
void SetIfPositive(httplib::Params* params, std::string_view key, const T value) {
  if (value > 0) {
    params->emplace(key, std::to_string(value));
  }
}

template <>
inline void SetIfPositive<databento::UnixNanos>(httplib::Params* params,
                                                std::string_view key,
                                                const databento::UnixNanos value) {
  if (value.time_since_epoch().count()) {
    params->emplace(key, databento::ToString(value));
  }
}

const nlohmann::json& CheckedAt(std::string_view endpoint, const nlohmann::json& json,
                                std::string_view key);

template <typename T>
T FromCheckedAtString(std::string_view endpoint, const nlohmann::json& json,
                      std::string_view key) {
  const auto& val_json = CheckedAt(endpoint, json, key);
  if (!val_json.is_string()) {
    throw JsonResponseError::TypeMismatch(endpoint, std::string{key} + " string",
                                          val_json);
  }
  return databento::FromString<T>(val_json);
}

template <typename T>
T FromCheckedAtStringOrNull(std::string_view endpoint, const nlohmann::json& json,
                            std::string_view key, T null_value) {
  const auto& val_json = CheckedAt(endpoint, json, key);
  if (val_json.is_null()) {
    return null_value;
  }
  if (val_json.is_string()) {
    return databento::FromString<T>(val_json);
  }
  throw JsonResponseError::TypeMismatch(endpoint, std::string{key} + " null or string",
                                        val_json);
}

template <typename T>
T ParseAt(std::string_view endpoint, const nlohmann::json& json, std::string_view key);
template <>
bool ParseAt(std::string_view endpoint, const nlohmann::json& json,
             std::string_view key);
template <>
std::string ParseAt(std::string_view endpoint, const nlohmann::json& json,
                    std::string_view key);
template <>
std::optional<std::string> ParseAt(std::string_view endpoint,
                                   const nlohmann::json& json, std::string_view key);
template <>
std::uint64_t ParseAt(std::string_view endpoint, const nlohmann::json& json,
                      std::string_view key);
template <>
std::uint16_t ParseAt(std::string_view endpoint, const nlohmann::json& json,
                      std::string_view key);
template <>
double ParseAt(std::string_view endpoint, const nlohmann::json& json,
               std::string_view key);
template <>
std::vector<std::string> ParseAt(std::string_view endpoint, const nlohmann::json& json,
                                 std::string_view key);
template <>
date::year_month_day ParseAt(std::string_view endpoint, const nlohmann::json& json,
                             std::string_view key);

}  // namespace databento::detail

```

## High-Level Overview

**Type**: C++ Header File

**Namespaces**: httplib, databento

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `databento/datetime.hpp`
- `databento/enums.hpp`
- `databento/exceptions.hpp`
- `date/date.h`
- `map`
- `nlohmann/json.hpp`
- `optional`
- `string`
- `string_view`
- `vector`


## Related Files

Based on includes and dependencies:
- [databento/datetime.hpp](../include/databento/datetime.hpp_docs.md)
- [databento/enums.hpp](../include/databento/enums.hpp_docs.md)
- [databento/exceptions.hpp](../include/databento/exceptions.hpp_docs.md)
- `date/date.h` (external)
- `map` (external)
- `nlohmann/json.hpp` (external)
- `optional` (external)
- `string` (external)
- `string_view` (external)
- `vector` (external)

## Testing and Usage

Potential test file: `tests/include/databento/detail/json_helpers_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```