# Changelog

This file lists the changes in each version of the Author of Record Declaration, and
the reason for each change to the text. The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Version numbers follow the MAJOR.MINOR scheme in [CONTRIBUTING.md](CONTRIBUTING.md).

## [Unreleased]

## [0.2] - 2026-12-18

Version 0.2 (draft), in `version/0/2/`.

Version 0.2 clarifies the declaration's legal effect. It removes an undefined quality
standard, ties the Author's responsibility to the Software's license, and states that
the publisher of the text has no role in any adopter's software.

### Removed

- DISCLOSURE: removed "applies professional software development practices".
  "Professional" is undefined, and an undefined standard leaves room to dispute what
  the Author promised. The six declarations already describe the practice in concrete
  terms.

### Changed

- ACCOUNTABILITY: "hold the Software to the standard of any professionally engineered
  software" became "hold the Author to this declaration".
  The old sentence invited readers to apply an outside quality standard that nobody
  defined. That reads close to a quality warranty. Readers now measure the Author
  against the statements in the declaration, which is its purpose.
- Point 6: added "under the terms of the Software's license".
  "The Author answers for the defects…" was unlimited, while software licenses
  usually cap liability. Without the qualifier, the declaration could be read to widen
  what the license limits. Responsibility stays with the Author, within the license
  the Author chose.
- Version line and canonical address set to 0.2.
- README.md: the intro now says a named author "directs the work, reviews it, and
  answers for the result", without "professional". The current version, download
  command, and badge now point to 0.2.
- CONTRIBUTING.md: the core principle now reads "directs the work, understands it, and
  answers for the result", matching the declaration.

### Added

- SCOPE: added that the declaration states practice, not a promise about quality,
  fitness, or behavior, and creates no rights or remedies beyond the Software's
  license.
  Version 0.1 only said the declaration "is not a warranty". Version 0.2 also says
  what it is: a description of how the Software is built. It adds no legal claims, so
  the license remains the only source of warranty and liability terms.
- ABOUT THIS TEXT: added that GXP Software Solutions, LLC publishes the text only and
  does not endorse, certify, authorize, or verify any Software or Author. Adopting the
  declaration creates no relationship with GXP.
  A standard text from a named publisher could be read as that publisher vouching for
  adopters. This sentence rules that out.
- `version/0/2/badge.svg`: a new badge for 0.2.

## [0.1] - 2026-12-12

Version 0.1 (draft), in `version/0/1/`.

### Added

- First draft of the declaration.

[Unreleased]: https://github.com/authorofrecord/declaration/compare/v0.2...HEAD
[0.2]: https://github.com/authorofrecord/declaration/compare/v0.1...v0.2
[0.1]: https://github.com/authorofrecord/declaration/releases/tag/v0.1
