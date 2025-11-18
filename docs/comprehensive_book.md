# databento-cpp: Complete Repository Documentation

*A comprehensive guide to the databento-cpp library*

---

## Table of Contents

1. [Introduction](#introduction)
2. [Architecture Overview](#architecture-overview)
3. [Core Components](#core-components)
4. [Examples](#examples)
5. [Testing](#testing)
6. [Build System](#build-system)

---

## Introduction

databento-cpp is a C++ client library for Databento market data services.
It provides APIs for both historical and live/streaming market data.

## Architecture Overview

The library is organized into several key areas:

- **Public API** (`include/databento/`): Header files defining the client interface
- **Implementation** (`src/`): Source files implementing the API
- **Examples** (`examples/`): Sample code demonstrating usage
- **Tests** (`tests/`): Comprehensive test suite


## include/databento

# Folder Documentation: include/databento

## Purpose

Main databento API headers

## Overview

This folder is part of the databento-cpp repository structure.

### Role

Contains header files that define the public API and internal interfaces.
Users of the library will primarily interact with these headers.



### Key Files in include/databento

- [batch.hpp](./include/databento/batch.hpp_docs.md)
- [compat.hpp](./include/databento/compat.hpp_docs.md)
- [constants.hpp](./include/databento/constants.hpp_docs.md)
- [datetime.hpp](./include/databento/datetime.hpp_docs.md)
- [dbn.hpp](./include/databento/dbn.hpp_docs.md)
- [dbn_decoder.hpp](./include/databento/dbn_decoder.hpp_docs.md)
- [dbn_encoder.hpp](./include/databento/dbn_encoder.hpp_docs.md)
- [dbn_file_store.hpp](./include/databento/dbn_file_store.hpp_docs.md)
- [enums.hpp](./include/databento/enums.hpp_docs.md)
- [exceptions.hpp](./include/databento/exceptions.hpp_docs.md)



## src

# Folder Documentation: src

## Purpose

Implementation source files

## Overview

This folder is part of the databento-cpp repository structure.

### Role

Contains implementation files (.cpp) that provide the actual functionality
defined in the corresponding header files.



### Key Files in src

- [batch.cpp](./src/batch.cpp_docs.md)
- [datetime.cpp](./src/datetime.cpp_docs.md)
- [dbn.cpp](./src/dbn.cpp_docs.md)
- [dbn_constants.hpp](./src/dbn_constants.hpp_docs.md)
- [dbn_decoder.cpp](./src/dbn_decoder.cpp_docs.md)
- [dbn_encoder.cpp](./src/dbn_encoder.cpp_docs.md)
- [dbn_file_store.cpp](./src/dbn_file_store.cpp_docs.md)
- [enums.cpp](./src/enums.cpp_docs.md)
- [exceptions.cpp](./src/exceptions.cpp_docs.md)
- [file_stream.cpp](./src/file_stream.cpp_docs.md)



## examples

# Folder Documentation: examples

## Purpose

Example code demonstrating library usage

## Overview

This folder is part of the databento-cpp repository structure.

### Role

Contains example programs demonstrating how to use the databento-cpp library.
These serve as both documentation and starting points for new users.



### Key Files in examples

- [CMakeLists.txt](./examples/CMakeLists.txt_docs.md)



## tests

# Folder Documentation: tests

## Purpose

Test suite and test data

## Overview

This folder is part of the databento-cpp repository structure.

### Role

Contains test files and test data for validating library functionality.
Tests are built using a standard C++ testing framework.



### Key Files in tests

- [CMakeLists.txt](./tests/CMakeLists.txt_docs.md)

