# Releasing a version

A release publishes one new version of the declaration. Released versions are never
edited, so check the text before tagging.

## Steps

Changes reach `main` through pull requests. Tags matching `v*` are permanent: GitHub
refuses to delete or move one.

1. Choose the number. A changed obligation raises MAJOR. Clarified wording raises MINOR.
2. Create a branch. Copy the newest version folder to `version/<major>/<minor>/`.
3. Apply the accepted changes to `AUTHOR-OF-RECORD.txt` in the new folder.
4. In that file, set the version line and the canonical address to the new number.
5. In `badge.svg`, set the version text, the `title`, and the `aria-label`.
6. Update the "Current version" line in `README.md`.
7. In `CHANGELOG.md`, list each change under `[Unreleased]`, grouped as Added,
   Changed, or Removed. Give the reason for each change to the declaration text.
8. Check the text: plain text, lines within 78 columns, no change to any older folder.
9. Open a pull request. Link the issues it resolves.
10. Before merging, rename `[Unreleased]` in `CHANGELOG.md` to
    `[<major>.<minor>] - <YYYY-MM-DD>`, add an empty `[Unreleased]` section above it,
    and update the comparison links at the bottom. Then merge.
11. Tag the merge commit `v<major>.<minor>` and push the tag. Check the commit first,
    since the tag cannot be moved afterwards.
12. Publish a GitHub release for the tag. Copy the version's `CHANGELOG.md` entry into
    the notes.
13. Deploy the website so it serves the new version.

## Rules

- Never edit a folder under `version/` after its tag exists.
- A release contains one new version folder. Older folders stay as they are.
- The file must stay verbatim-copyable: no project names, no dates, no author names.
