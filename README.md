# xmip-core-path-index

The `index` path technology, a technology of
[xmip-core-path](https://github.com/xmip-io/xmip-core-path). It carries
`IndexLanguage`, the `PathLanguage` for the language `index`. An index is
`record/field`, both counted from 1, or `field` alone for the first record:
`3/2` is the second field of the third record. Records are lines, and fields
are split on the delimiter the language is configured with, a comma unless
another is given; quoting is the CSV (comma-separated values) contract's
concern, not this one's. An index compiles once, a Stream's lines are found
once per Message for every index reading it, and a write edits the text in
place. Promote reads through it, demote writes through it to produce a new
Stream (ADR-0013), route and process read.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
