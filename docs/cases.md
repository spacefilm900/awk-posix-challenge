# How cases are written and classified

This note is for someone reading or running the tests. It describes the
files as they are. It is not an invitation to edit them.

**Do not modify any case files.**

## One directory per case

Every case lives in `cases/AWK-NNN/`. A typical directory contains:

| File | Role |
|---|---|
| `program.awk` | The AWK program under test |
| `stdin.txt` | Bytes fed to the interpreter on standard input. Some cases set `"stdin": null` and send no input. |
| `expected.stdout` | The exact standard output the case expects, unless `case.json` says otherwise. Standard output is the text a program writes as its normal result. |
| `expected.stderr` | The exact standard error the case expects, unless `case.json` says otherwise. Standard error is the text a program writes for errors and diagnostics. |
| `case.json` | Identifier, kind, and any extra run settings |

Some cases also include extra input files (`fixtures`) that the runner
copies into the temporary working directory, or extra expected output
files named by `expected_files`.

Example: [`cases/AWK-001/`](../cases/AWK-001/) tests default field
splitting. The program is:

```awk
{ print NF, "[" $1 "]", "[" $NF "]" }
```

The expected output is `3 [red] [blue]` and a newline.

## Kinds of case

Every `case.json` has a `classification` field. That field stores the
kind of the case. v0.6 has:

- 475 `portable`
- 52 `observational`
- 1 `nonportable` (AWK-105)

**Portable** means the POSIX awk text is treated as specifying the
expected result. A mismatch is a candidate violation. It still has to be
checked against the specification:
[POSIX.1-2024 awk](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/awk.html).

**Observational** means the expected output is a recorded hypothesis or a
description of common practice. POSIX may be silent, contested, or
dependent on a locale the standard does not require. A mismatch is
information. It is not, by itself, a POSIX defect, and it must not
automatically trigger a change to an interpreter.

**Nonportable** means POSIX leaves the behaviour unspecified or
implementation-defined. AWK-105 sets `FS` to the empty string. `FS` is
the field separator: the character or pattern awk uses to split a record
into fields. POSIX says that an empty `FS` is unspecified. The recorded
expectation is one observed behaviour (split into characters), not a
requirement.

Always report the three kinds separately.

## Usual `case.json` fields

Every case has at least `id`, `name`, `group`, `section`, `classification`,
`locale`, `expected_exit`, and `note`.

Other fields you will meet:

| Field | Meaning |
|---|---|
| `options` | Extra arguments placed before the program, for example `-v` or `-F` |
| `operands` | Arguments placed after the program, often `name=value` assignments or input file names |
| `fixtures` | Extra files copied into the working directory |
| `env` | Environment variables set for that case |
| `env_clear` | If true, the runner starts from a nearly empty environment. Only AWK-528 uses this. |
| `no_program_file` | If true, the runner does not add `-f program.awk`. AWK-471 uses this so that `-f -` can read the program from standard input. |
| `requires` | External utilities the case needs. If one is missing, the runner records `SKIP`, prints no `PASS`/`FAIL` line, and does not change the exit status. Eleven cases require `sh`. |
| `stdout_check` / `stderr_check` | `exact` (default), `empty`, `nonempty`, or `ignore` |
| `expected_exit` | A number, or the string `nonzero` |
| `expected_files` | Output files the case expects in the working directory |
| `expected_absent` | Names that must not exist after the run |
| `timeout` | Per-case time limit in seconds. The runner default is 5. |
| `specification_url` | Link to the POSIX awk page, when present |
| `posix_clause` / `posix_status` | Notes on the standards reading. These notes do not change how the runner scores the case. |
| `requires_locale` | Present on AWK-483 and AWK-489. The runner does not read this field. It does set `LC_ALL` and `LANG` from `locale`. |

The runner's command line is documented in the [README](../README.md).

## Cases that often surprise readers

These kinds are easy to misread. The expected outputs have not been
changed to force a particular interpreter to pass.

Paragraph mode means `RS` is set to the empty string. `RS` is the record
separator. In paragraph mode, awk treats a blank line as the end of a
record.

- **AWK-415 and AWK-417** are `portable`, marked provisional. They test
  paragraph mode with a non-space field separator (`FS`). mawk
  disagrees with the expected output. gawk and One True Awk agreed in the
  frozen v0.6 runs.
- **AWK-416** is `observational`. Same paragraph-mode area, with a regular
  expression as `FS`. POSIX wording and historical awk practice conflict.
- **AWK-419** is `observational`. It tests a whitespace-only line in
  paragraph mode.
- **AWK-475 and AWK-476** are `observational`. They compare an empty or missing field with zero. POSIX doesn't clearly require one result here.
- **AWK-470** checks a file named `-` used by `getline`. **AWK-482** checks `substr` when the starting position is 0. Both are `observational`, because POSIX does not settle what the output should be.
- **AWK-483 and AWK-489** are `observational` UTF-8 tests. See the locale
  section of the README.

A longer review table for the 75 scenarios added in v0.6 is in
[`V06_CASE_AUDIT.md`](../V06_CASE_AUDIT.md). That table was written during
the freeze, and some of its wording is terse.

## What the runner compares

For each executed case the runner checks standard output, standard error,
exit status, timeout, expected files, and names that must stay absent. A
case passes only if every check succeeds. A case whose required utility
is missing is skipped rather than executed.

The runner never updates `expected.stdout` or any other case file.
