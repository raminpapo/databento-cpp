# Binary File: tests/data/test_data.mbo.dbz

## File Metadata

- **Path**: `tests/data/test_data.mbo.dbz`
- **Type**: Binary Data File
- **Size**: 245 bytes
- **Extension**: `.dbz`

## Description

This is a binary data file used for testing. 
It contains serialized market data in Databento's DBN format or compressed format.

## Handling

This file should be processed using the databento-cpp library's decoder functionality.

Example:
```cpp
#include <databento/dbn_decoder.hpp>
// Use DbnDecoder to read this file
```
