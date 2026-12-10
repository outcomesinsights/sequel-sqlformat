---
id: sequel-sqlformat-7ur
title: Sequel 5.110 Kernel.require stops loading extension gems outside Bundler
status: captured
type: question
created_at: 2026-12-10T13:56:19.985542+00:00
updated_at: 2026-12-10T13:56:19.985542+00:00
---

## What happened

Sequel 5.110.0 (released 2026-11-01) changed `Sequel.extension` to load files with
`Kernel.require` instead of `orig_require` (Sequel commit 34b4fb05d5, 2026-10-19). The
module function `Kernel.require` does not activate installed gems, so outside Bundler
`DB.extension :sqlformat` raises `LoadError`. Bundler users (jigsaw) are not affected.

This made `package-check` fail in CI from 2026-12-01. Commit 1d9850e (2026-12-10) added
`gem "sequel-sqlformat"` before `require "sequel"` in `package-check` and in the
`release.yml` installed-gem check, and added a README note for users without Bundler.

Checked: Sequel 5.109.0 loads the extension; 5.110.0 and 5.111.1 do not. Model plugins
and adapters still load with plain `require`. No Sequel issue or discussion existed.

## Asked upstream

Ryan chose GitHub Discussions before an issue: "Historically, when I submit bugs to
Jeremy, it turns out there is an explanation for the bug." Posted 2026-12-10:

https://github.com/jeremyevans/sequel/discussions/2408

## Open

- If Jeremy calls it a bug and Sequel fixes it, the README note can say which Sequel
  versions need the `gem` line. The `gem` line in the checks is harmless either way.
- If he says it is intended, the workaround is already the recommended use. Resolve.
