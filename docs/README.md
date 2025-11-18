# databento-cpp Documentation

**Comprehensive repository documentation generated automatically**

## Overview

This directory contains complete, automatically-generated documentation for the entire databento-cpp repository. Every source file has been analyzed, documented, and indexed to provide comprehensive coverage of the codebase.

## What's Included

### Generated Documentation

- **556 documentation files** created from 245 repository files
- **~287,000 words** of detailed documentation
- **524 unique keywords** extracted and indexed
- **Complete source code** included with analysis

### Key Files

1. **[index.md](./index.md)** - Main entry point and navigation hub
2. **[keywords.md](./keywords.md)** - Global A-Z keyword index
3. **[comprehensive_book.md](./comprehensive_book.md)** - Unified narrative documentation
4. **[verification_report.md](./verification_report.md)** - Quality and verification report
5. **[manifest.json](./manifest.json)** - Complete metadata and checksums

### Per-File Documentation

For each source file in the repository, two documentation files are generated:

- **`<filename>_docs.md`** - Complete documentation including:
  - File metadata (path, size, lines)
  - Full source code
  - High-level overview
  - Detailed analysis (classes, functions, dependencies)
  - Related files with links
  - Testing and usage information

- **`<filename>_kw.md`** - Keyword extraction including:
  - All identifiers (classes, functions, variables)
  - Domain-specific terms
  - Cross-references to documentation

### Per-Folder Documentation

Each folder contains three index files:

- **`index.md`** - Directory listing with links to all files and subfolders
- **`doc.md`** - Narrative explanation of the folder's purpose and role
- **`sub.md`** - Merged keyword index for all files in the folder

## How to Use

### Quick Start

1. **Browse by topic**: Start at [index.md](./index.md) and navigate by folder
2. **Search by keyword**: Use [keywords.md](./keywords.md) to find specific terms
3. **Read sequentially**: Follow [comprehensive_book.md](./comprehensive_book.md) for a guided tour

### Navigation Examples

**To understand the public API:**
```
docs/index.md → include/databento/index.md → [choose header file]
```

**To find implementation details:**
```
docs/index.md → src/index.md → [choose source file]
```

**To see usage examples:**
```
docs/index.md → examples/index.md → [historical or live examples]
```

**To search for a specific term (e.g., "DbnDecoder"):**
```
docs/keywords.md → Search for "DbnDecoder" → Follow file links
```

## Organization

The documentation mirrors the repository structure:

```
docs/
├── index.md                          # Root index
├── keywords.md                       # Global keyword index
├── comprehensive_book.md             # Complete book
├── verification_report.md            # Verification report
├── manifest.json                     # Metadata
├── README.md                         # This file
│
├── cmake/                            # Build system docs
│   ├── index.md, doc.md, sub.md
│   └── [per-file _docs.md and _kw.md]
│
├── examples/                         # Example code docs
│   ├── historical/
│   └── live/
│
├── include/databento/                # API header docs
│   ├── detail/
│   └── [all header file docs]
│
├── src/                              # Implementation docs
│   ├── detail/
│   └── [all source file docs]
│
└── tests/                            # Test suite docs
    ├── data/
    ├── include/mock/
    └── src/
```

## Statistics

- **Repository files**: 245
- **Text files processed**: 163
- **Binary files documented**: 82
- **Documentation files created**: 556
- **Estimated total words**: ~287,000
- **Unique keywords**: 524
- **Folders documented**: 21
- **Checksums computed**: 555

## Quality Assurance

All documentation has been:

- ✅ Automatically generated from source
- ✅ Cross-referenced with relative links
- ✅ Indexed by keywords
- ✅ Validated for consistency
- ✅ Checksummed for integrity

See [verification_report.md](./verification_report.md) for details.

## Resumability and Expansion

This documentation is designed to be:

- **Idempotent**: Re-running generates identical output
- **Resumable**: Progress is tracked and can continue from interruptions
- **Expandable**: Can be regenerated with additional analysis passes

### To Regenerate or Expand

The documentation was generated using a systematic 7-step process:

1. Bootstrap (scan repository)
2. Classify files (text/binary/large)
3. Per-file documentation generation
4. Per-folder index creation
5. Global merges (keywords, book, indexes)
6. Verification and checksums
7. Final manifest creation

To resume or expand documentation, the process uses:
- `.progress.log` - Tracks processed files
- `manifest.json` - Records fingerprint for change detection

## Links and Navigation

All internal links use relative paths and have been validated. If you encounter broken links, please check:

1. The target file exists in the docs tree
2. The path is correctly relative to the current file
3. Any URL fragments (#anchors) are valid

Note: Some links may intentionally point to external includes or documentation.

## About

- **Generator Version**: 1.0.0
- **Repository**: databento-cpp
- **Commit**: b65ed804439be6d160023dc6f4c7c8466d927261
- **Generated**: 2025-11-18

## Truth-First Principle

This documentation adheres to a strict "truth-first" policy:

- No invented or fabricated content
- All code shown is actual repository code
- Missing information is explicitly marked
- External dependencies are clearly noted
- Assumptions are stated explicitly

---

**Start exploring**: [index.md](./index.md)
