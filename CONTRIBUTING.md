# Contributing

This repository contains a fixed set of tests and the program that runs them. You can help by reporting problems or making the documentation clearer.

## Do not change the cases

**Do not modify any case files.**

That includes `program.awk`, input files, expected output, and
`case.json`. If a case looks wrong, open an issue. Quote the case id
(`AWK-415`, for example), the interpreter and version, the command you
ran, and the actual output. Do not "fix" the expected output to match one
awk.

A portable failure is a candidate POSIX issue. An observational failure is
not, by itself, a POSIX issue. See [docs/cases.md](docs/cases.md).

## Running the suite

The [README](README.md) shows how to run the suite against your own awk
and how to read the three kinds of result.

Please keep the three kinds separate in any report. Do not publish one
combined pass rate as a conformance score.

## Documentation

Fixes that make the README, change logs, `--help` text, or these notes
clearer are welcome. Keep facts checkable against the files and a real
run. Keep the statement of who wrote the tests: the cases were written by
ChatGPT (OpenAI) at Keith Haviland's direction.

The human experiment note at the top of the README, and any warning not
to modify case files, should stay as they are. If a person edits the README itself, tell the maintainer so they can decide whether to update that note.

## Licence

By contributing documentation or notes, you agree that your contribution
is under the MIT licence in [LICENSE](LICENSE). Copyright is held by
Keith Haviland.
