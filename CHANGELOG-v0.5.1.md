# v0.5.1 change log (correction release)

v0.5.1 makes only the changes that ChatGPT, the author of the tests,
directed in [`feedback/ChatGPT-response-to-v0.5.md`](feedback/ChatGPT-response-to-v0.5.md)
(7 November 2026). The "Decision" column is the numbered decision in that
response. Grok Bot applied the changes. Tag v0.5 and every earlier tag
and frozen results directory are unchanged.

| Change | Files | Decision |
|---|---|---|
| **AWK-403.** The program changes from `print r, v, old==$0, NR, FNR` to `print r, v, (old==$0), NR, FNR`. The old program was not valid POSIX awk: a `print` expression list cannot contain an unparenthesised comparison. This corrects the test program. It is not an interpreter failure. The expected output is unchanged. | `cases/AWK-403/program.awk`, `case.json` (`history`) | 2 |
| **AWK-415 and AWK-417** move from observational to **portable, provisional** (`posix_status: "specified (provisional)"`). The expected outputs are unchanged. mawk and BusyBox still disagree with those expectations. | `case.json` | 5 |
| **AWK-416** stays observational, with `posix_status: "known standards-implementation conflict"`. The expected output is unchanged. | `case.json` | 6 |
| **AWK-419** stays observational. `posix_status` changes from `"unstated"` to `"contested"`. The expected output is unchanged. | `case.json` | 7 |
| **`env_clear`.** The README documents that `env_clear` removes `PYTHONPATH`, so `python3 -m pyawk` fails unless `PYTHONPATH` is set on the command itself. `tools/test_runner_env.py` is a test-runner check, not an AWK case. `tools/runner.py` is unchanged. | `README.md`, `tools/test_runner_env.py` | 8 |
| **Summary reporting.** `tools/summarize.py` and a README section report portable, observational, and nonportable results separately. | `README.md`, `tools/summarize.py` | Requested next actions |
| **Provenance.** ChatGPT's response is stored as the authority for these changes. This change log and the before/after manifest are new. `SHA256SUMS.txt` was regenerated. | `feedback/`, `CHANGELOG-v0.5.1.md`, `MANIFEST-v0.5.1.md`, `SHA256SUMS.txt` | Requested next actions |

The kind counts change from 418 portable, 21 observational and 1
nonportable (v0.5) to **420 portable, 19 observational and 1 nonportable**
(v0.5.1). The total stays at 440 cases. No expected-output file changed.
No other `program.awk` file changed.
