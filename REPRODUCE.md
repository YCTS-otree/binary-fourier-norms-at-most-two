# Reproducing version 1.1.0

Check the downloaded files before building. Use `sha256sum -c SHA256SUMS` with the original line endings. Extract the source and verification archives into separate clean directories.

## Manuscript

The only source file in latex-source.zip is identical to paper.tex. It includes the bibliography. Run `tectonic --only-cached paper.tex` with a populated cache, or `tectonic paper.tex` to fetch standard resources on first use. The supplied PDF uses Tectonic 0.17.0+20260731. Timestamps and PDF identifiers may differ across builds.

## Exact programs

From the verification extraction root run the following with Python 3.10 or newer, without optimization.

~~~sh
sha256sum -c VERIFICATION_SHA256SUMS
python -B -S verification/replay.py
~~~

The replay uses the Python standard library and writes eight logs to verification/logs. Each command should exit with status zero. It verifies the original two manifests and nine historical payloads, then runs the original four programs, the independent checker and three endpoint programs. The last three are in verification/r47.

* cubic.py checks the four-bit example, three-bit ternary tables, small four-bit indicators and arithmetic in the proof.
* dimensions.py constructs the examples in Theorem 5 and uses a fast transform and binary elimination. Its output must match dimensions.txt.
* direct.py reads the stored data and uses direct character sums. It checks degree-three sign matching, each parity obstruction to a quadratic and both affine spans, independently of the transform and elimination code.

In dimensions 4, 5, 6 and 7 the sums of absolute raw coefficients are 32, 64, 128 and 256. The examples are separate from the earlier seven-dimensional example in Theorem 3. The five-bit counts for the strict range sum to 2,226 normalized tables. See ERRATUM.md for the interpretation of the historical four-bit output.

## Lean scope

Run Lean 4.33.1. For the first three commands, use a prebuilt Mathlib checkout at commit `0df444a360eaa60ab8c11dca51a86af692955474` as working directory. Replace VERIFY with the absolute path to the extracted verification directory.

~~~sh
lake env lean VERIFY/r36/lean/Budget.lean
lake env lean VERIFY/r36/lean/Signs.lean
lake env lean VERIFY/r38/lean/OddPlane.lean
lean VERIFY/r47/Cubic.lean
~~~

The last file needs only Lean's standard library. The original axiom reports are in the two lean folders and r47/AXIOMS.txt. The new checks cover mass, signs and impossibility of a quadratic restriction at four bits. The general classification, the lattice and dimension arguments and the universal cubic bound rely on written proofs. The archive preserves the original records and their digests under r36, r38 and origins.json.
