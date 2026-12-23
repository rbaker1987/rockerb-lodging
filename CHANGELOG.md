# Changelog

## Unreleased

### Changed

- On phones (640 px wide or less), every table shows each row as a card with its column names beside the values, so nothing scrolls sideways, and the source links are easier to tap (#7).
- `CLAUDE.md` no longer says the shared agents aren't installed on the PC: they are linked in from a local clone, and cloud sessions do each agent's step themselves.

### Fixed

- Table columns right-align only when every cell is a number, so long rule text no longer widens the page, and an empty table no longer stops the rest of the page from drawing (#2).

### Added

- PR hand-off rules in `CLAUDE.md`: every PR handed to Ralph is out of draft, up to date with the base branch, passing CI and linked; plus usage pacing early in the week (#4).
- CLAUDE.md with the agent map: which shared agent handles each kind of work, and a changelog entry inside every PR (#1).
- Rule in `CLAUDE.md` to resolve review comments before a PR is merged or handed back: address each comment, mark each addressed review conversation resolved, and reply under comments in the PR's main conversation (#5).

### Changed

- The tournament info source link now points to the Rocker B's own site (www.rockerb.com/tournament-info) instead of a Squarespace address (#3).
