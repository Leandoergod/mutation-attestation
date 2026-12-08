---
name: mutation-attestation
description: Use when you need to check whether a Python test battery can catch a defect at all - mutation testing of a script against hand-written mutants (an anchor and its replacement). Runs mutate_check.py from this plugin on a temporary copy of the script folder.
---

# mutation-attestation

`mutate_check.py` breaks one line of a copy of a script at a time (a "mutant"), runs the test
battery against it and reports whether the battery turned red. The original files are never
opened for writing.

## Run

```
python3 "${CLAUDE_PLUGIN_ROOT}/mutate_check.py" <script> <battery> <corpus>
```

- `<script>` - the Python script under test.
- `<battery>` - its test battery, a Python script that exits non-zero when a check fails. It must
  lie in the same folder as the script.
- `<corpus>` - the mutation corpus, a JSON file. Its format is described in the section
  "How it works" of the README: https://github.com/Leandoergod/mutation-attestation#how-it-works

`python3 "${CLAUDE_PLUGIN_ROOT}/mutate_check.py" --help` prints the full reference (flags
`--timeout`, `--save`, `--out`, `--anchors-only`, `--only`).

## Outcomes and exit codes

As printed by `mutate_check.py --help`:

```text
Hence five distinguishable outcomes per mutant:
  COVERED      - the battery exit code became non-zero WITHOUT a traceback, stdout is not
                 empty: the defect was caught. Any red test counts, old or new; the tool
                 does not filter by a "list of new tests".
  NOT COUNTED (crash)
               - a `Traceback` was found in the battery stderr (an unhandled exception took
                 down the battery process itself, not one of its deliberate checks), or the
                 battery hit the timeout. Neither a hole nor coverage.
  NOT COUNTED (no start)
               - non-zero exit, no `Traceback`, and the battery stdout is EMPTY (not a single
                 non-whitespace character) while the same battery prints something on the
                 baseline. A battery that speaks on the clean subject and prints nothing here
                 executed no check at all: the typical case is a mutation like `sys.exit(2)`
                 in module-level code - the battery dies importing the subject, and
                 `SystemExit` prints no traceback.
                 The sign is the presence of output at all, NOT the names of checks
                 (`[FAIL]` and the like): conventions differ between batteries.
                 Limits of the sign, named in advance:
                 (1) a subject that manages to PRINT to stdout before dying on import is not
                     caught by this sign;
                 (2) a battery that is SILENT already on the baseline (empty stdout on the
                     clean subject) is beyond the sign: its start cannot be told from its
                     output, its non-zero exit stays COVERED, and `detail` carries the note
                     "battery silent on baseline too - start not verified by output";
                 (3) a battery that printed some checks and was then killed by the subject
                     (`sys.exit` inside a function the battery calls without a guard) stays
                     COVERED, although death stopped it, not a check;
                 (4) the reverse false alarm: a battery that speaks on the baseline but stays
                     silent in stdout when it catches a defect (result only via exit code or
                     stderr; output lost in a buffer on `os._exit`) lands here with the wrong
                     detail "no check executed".
                 This outcome gives exit code 1, like the crash.
  HOLE         - the battery exit code stayed zero (as on the baseline): nobody noticed.
  SKIPPED (anchor)
               - the mutation anchor is not unique (0 or 2+ occurrences) in the copy - the
                 mutation was not applied at all, there is nothing to restore; this is "not
                 checked", NOT "clean".
```

```text
EXIT CODES: 0 - all mutants COVERED - 1 - there is a HOLE, a NOT COUNTED (either kind) or a
SKIPPED - 2 - could not check (baseline battery not green, files not found, broken JSON, OR the
result could not be written: a silent loss of the evidence is not allowed).
```

## Toy example

The plugin carries a toy example with five mutants, one for each outcome:

```
python3 "${CLAUDE_PLUGIN_ROOT}/mutate_check.py" "${CLAUDE_PLUGIN_ROOT}/examples/textstats.py" "${CLAUDE_PLUGIN_ROOT}/examples/test_textstats.py" "${CLAUDE_PLUGIN_ROOT}/examples/mutations.json"
```
