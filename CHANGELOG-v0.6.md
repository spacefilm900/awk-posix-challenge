# v0.6 change log (candidate freeze)

This note describes the v0.6 candidate as first imported. Later
housekeeping is in [CHANGELOG-v0.6-final.md](CHANGELOG-v0.6-final.md).
The current suite is documented in the [README](README.md).

- The 440-case v0.5 baseline was kept. The import reconstructed the
  v0.5.1 program correction in AWK-403 and metadata updates in AWK-415,
  AWK-416, AWK-417 and AWK-419. No earlier expected standard output or
  standard error was changed.
- AWK-441 to AWK-515 were added from 75 proposals made during interpreter
  work, after independent review and, where needed, a more cautious
  choice of kind.
- AWK-516 to AWK-528 were added: 13 scenarios written for the challenge,
  including one isolated-environment case (AWK-528).
- The runner gained `no_program_file`, so AWK-471 can test `-f -`. By
  default only portable failures make the process exit with status 1.
  Failures of every kind are still reported.
- No earlier case was removed. Where a case is observational, the
  expected output is a frozen hypothesis. It was not copied from a
  reference awk's output in order to force a pass.
- Known disagreements between a strict reading of POSIX and some
  reference interpreters are documented. Candidate runs and reference
  runs are stored separately.
- This import was built from a v0.5 archive, not from a byte-identical
  copy of the upstream v0.5.1 tag. The later final change log records the
  reconciliation: five `case.json` files were restored from tag v0.5.1.

v0.6 has 528 cases: 475 portable, 52 observational, and 1 nonportable.
