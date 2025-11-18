# Documentation: scripts/test.sh

## File Metadata

- **Path**: `scripts/test.sh`
- **Extension**: `.sh`
- **Size**: 110 bytes
- **Lines**: 4
- **Generated**: 2025-11-18T22:25:25.523428Z

## Original Source

```sh
#! /usr/bin/env bash
cd build
ctest --timeout 300 --output-on-failure --exclude-regex 'cmake_fetch_content.*'

```

## High-Level Overview

**Type**: Shell Script


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

**This is a test file.**

Run tests using:
```bash
cd build && ctest
```