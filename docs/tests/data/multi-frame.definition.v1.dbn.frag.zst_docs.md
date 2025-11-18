# Binary File: tests/data/multi-frame.definition.v1.dbn.frag.zst

## File Metadata

- **Path**: `tests/data/multi-frame.definition.v1.dbn.frag.zst`
- **Type**: Binary Data File
- **Size**: 1891 bytes
- **Extension**: `.zst`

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
