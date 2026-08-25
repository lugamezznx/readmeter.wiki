Welcome to the readmeter wiki!
# readmeter

## Conventions

- branch off `main`, PR everything, even trivial fixes
- commit messages: imperative mood, no trailing period
- public functions get docstrings; private ones get a comment if clever

## Testing

Unit tests live next to the code they cover. Integration tests go in
their own folder. Run everything before tagging a release.

## Releases

Version numbers follow semver-ish rules: patch for fixes, minor for
features, and we bump major only when something actually breaks.

## Contact

Open an issue — that's the fastest way to reach me.
