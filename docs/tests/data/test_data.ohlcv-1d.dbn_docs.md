# Binary File: tests/data/test_data.ohlcv-1d.dbn

## File Metadata

- **Path**: `tests/data/test_data.ohlcv-1d.dbn`
- **Type**: Binary Data File
- **Size**: 353 bytes
- **Extension**: `.dbn`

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
