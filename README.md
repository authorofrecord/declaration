# Author of Record Declaration

The Author of Record Declaration is a standard text for software written with AI
tools. A project includes it to state that a named author builds the software with
professional practices and answers for the result.

- Current version: [0.1 (draft)](version/0/1/AUTHOR-OF-RECORD.txt)
- Website: [authorofrecord.org](https://authorofrecord.org/)
- [Why it exists](https://authorofrecord.org/why/)

Version 0.1 is a draft. Every version is a fixed text, and a change to the wording is
released under a new number. See [releases](https://github.com/authorofrecord/declaration/releases)
for what changed in each one.

## Adopt it

Adopt the declaration only if every statement in it is true for your project.

1. Download the declaration into the root of your repository:

   ```sh
   curl -O https://authorofrecord.org/version/0/1/AUTHOR-OF-RECORD.txt
   ```

2. Complete the Author of Record line in the file. Change nothing else.

3. Link the file from your README, with the badge or with a sentence:

   ```markdown
   [![Author of Record](https://authorofrecord.org/version/0/1/badge.svg)](AUTHOR-OF-RECORD.txt)
   ```

   ```markdown
   This project has an [author of record](AUTHOR-OF-RECORD.txt).
   ```

The [adoption guide](https://authorofrecord.org/adopt/) explains how to name the author
for one developer, a company, and a project with several maintainers.

## Propose a change

Open an issue. [CONTRIBUTING.md](CONTRIBUTING.md) explains what to include and how
versions work. [RELEASING.md](RELEASING.md) lists the steps to release a version.

## This repository

| Path | Contents |
|---|---|
| `version/<major>/<minor>/AUTHOR-OF-RECORD.txt` | The declaration text for one version. |
| `version/<major>/<minor>/badge.svg` | The README badge for that version. |

authorofrecord.org serves these files at the same paths.

## License

The declaration may be copied verbatim. The one permitted change is completing the
Author of Record line. See [LICENSE](LICENSE).
