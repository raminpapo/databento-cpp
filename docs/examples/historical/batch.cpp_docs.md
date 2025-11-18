# Documentation: examples/historical/batch.cpp

## File Metadata

- **Path**: `examples/historical/batch.cpp`
- **Extension**: `.cpp`
- **Size**: 850 bytes
- **Lines**: 31
- **Generated**: 2025-11-18T22:25:17.293283Z

## Original Source

```cpp
#include "databento/batch.hpp"

#include <algorithm>  // find_if
#include <iostream>

#include "databento/historical.hpp"
#include "databento/publishers.hpp"  // Dataset

namespace db = databento;

int main() {
  auto client = db::Historical::Builder().SetKeyFromEnv().Build();

  const auto job =
      client.BatchSubmitJob(db::ToString(db::Dataset::GlbxMdp3), {"GEZ2"},
                            db::Schema::Trades, {"2022-08-26", "2022-09-27"});
  const auto all_jobs = client.BatchListJobs();

  const auto all_job_it =
      std::find_if(all_jobs.begin(), all_jobs.end(),
                   [&job](const db::BatchJob& a_job) { return job.id == a_job.id; });

  if (all_job_it == all_jobs.end()) {
    std::cout << "Couldn't find submitted job\n";
  } else {
    std::cout << "Found submitted job: " << *all_job_it << '\n';
  }

  return 0;
}

```

## High-Level Overview

**Type**: C++ Implementation File

**Functions Implemented**: 3

This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

### Dependencies (Includes)
- `algorithm`
- `databento/batch.hpp`
- `databento/historical.hpp`
- `databento/publishers.hpp`
- `iostream`


## Related Files

Based on includes and dependencies:
- `algorithm` (external)
- [databento/batch.hpp](../include/databento/batch.hpp_docs.md)
- [databento/historical.hpp](../include/databento/historical.hpp_docs.md)
- [databento/publishers.hpp](../include/databento/publishers.hpp_docs.md)
- `iostream` (external)

## Testing and Usage

Potential test file: `examples/historical/batch_tests.cpp`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```