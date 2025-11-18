# Documentation: vcpkg.json

## File Metadata

- **Path**: `vcpkg.json`
- **Extension**: `.json`
- **Size**: 242 bytes
- **Lines**: 10
- **Generated**: 2025-11-18T22:25:25.663399Z

## Original Source

```json
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "databento",
  "dependencies": [
    "openssl",
    "zstd"
  ],
  "builtin-baseline": "d1e11918f5c88c1dd364b93e1452fea69bacd479"
}

```

## High-Level Overview


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `vcpkg.json`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```