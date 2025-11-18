# Documentation: .github/pull_request_template.md

## File Metadata

- **Path**: `.github/pull_request_template.md`
- **Extension**: `.md`
- **Size**: 1350 bytes
- **Lines**: 39
- **Generated**: 2025-11-18T22:25:17.265565Z

## Original Source

```md
# Pull request

Please include a summary of the changes.
Please also include relevant motivation and context.
List any dependencies that are required for this change.

Fixes # (issue)

## Type of change

Please delete options that are not relevant.

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] This change requires a documentation update

## How has this change been tested?

Please describe the tests that you ran to verify your changes.
Provide instructions so we can reproduce.
Please also list any relevant details for your test configuration.

- [ ] Test A
- [ ] Test B

## Checklist

- [ ] My code builds locally with no new warnings (`scripts/build.sh`)
- [ ] My code follows the [style guidelines](https://google.github.io/styleguide/cppguide.html)
- [ ] New and existing unit tests pass locally with my changes (`scripts/test.sh`)
- [ ] I have made corresponding changes to the documentation
- [ ] I have added tests that prove my fix is effective or that my feature works

## Declaration

I confirm this contribution is made under an Apache 2.0 license and that I have the authority
necessary to make this contribution on behalf of its copyright owner.

```

## High-Level Overview

**Type**: Documentation/Text File


This file is part of the databento-cpp repository, which provides C++ client libraries for Databento market data services.

## Detailed Analysis

Detailed analysis based on file content.

## Related Files

No explicit related files detected.

## Testing and Usage

Potential test file: `.github/pull_request_template.md`

Build and test:
```bash
mkdir -p build && cd build
cmake .. && make
ctest
```