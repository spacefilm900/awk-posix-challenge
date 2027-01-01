# v0.5 change log

v0.5 grew the corpus from 390 cases to 440. This note records what
changed. It is not a guide to running the current suite; see the
[README](README.md).

- Cases AWK-001–330, AWK-336–381 and AWK-386–390 stayed byte-for-byte the
  same as in v0.4.
- AWK-331–335 were repaired so that they actually observe `$0` before and
  after a field assignment that follows an `OFS` change. The program,
  input, expected output, metadata, and checksums changed.
- AWK-382–385 had been exact duplicate programs. They were replaced with
  distinct longest-match regular-expression scenarios. The program,
  expected output, metadata, and checksums changed.
- AWK-391–440 were added: 50 new cases. Two of them were designed to
  detect a `FILENAME` bug on standard input in the pyawk and hawk builds
  of that time.
- The runner gained optional `env_clear` handling for later
  environment-variable tests. The default, with `env_clear` absent, stayed
  the same.
- `SHA256SUMS.txt` then covered `tools/runner.py`, `README.md`, and
  `CHANGELOG-v0.5.md` as well as the cases.
- The runner does not rewrite expected outputs. New classifications were
  provisional pending a later clause-by-clause audit.
- The v0.4 tag and its archived results stay as they were.

v0.5 had 440 cases: 418 portable, 21 observational, and 1 nonportable.
