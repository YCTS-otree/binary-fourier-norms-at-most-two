# Reproducing the paper and checks

## Download and verify

Download the repository as a ZIP or clone it. Run `sha256sum -c SHA256SUMS` at the repository root before building anything. A Git checkout must preserve the stored line endings for this step.

## Manuscript

Extract `latex-source.zip` into a fresh directory. Its single file is identical to the standalone `paper.tex` and includes the bibliography. Compile with `tectonic --only-cached paper.tex` using a populated Tectonic cache, or run `pdflatex -halt-on-error paper.tex` twice with a complete TeX Live installation. The supplied PDF was built with Tectonic 0.17.0+20260731. Timestamps and PDF identifiers can vary between builds.

## Finite checks

Extract `verification.zip` into a separate directory. From the extraction root run

```sh
sha256sum -c VERIFICATION_SHA256SUMS
python -B -S verification/replay.py
```

Use Python 3.10 or later with assertions enabled. The programs use the standard library and run offline. The replay checks both original manifests and all nine listed payloads, then runs four original programs and a separate implementation. Each should print `exit 0` in the replay. Outputs go to `verification/logs/`.

The checks include the 2,226 normalized five-bit tables of norm below two and the seven-dimensional example with support size 32 and 16 nonzero Fourier coefficients. See [the correction to BC-002](ERRATUM.md) when interpreting the historical four-bit checker. The finite checks supplement the written proofs.

## Optional Lean checks

Use Lean 4.33.1 and a prebuilt Mathlib checkout at commit `0df444a360eaa60ab8c11dca51a86af692955474`. In the checkout root, replace VERIFY with the absolute path of the extracted `verification` directory and run

```sh
lake env lean VERIFY/r36/lean/Budget.lean
lake env lean VERIFY/r36/lean/Signs.lean
lake env lean VERIFY/r38/lean/OddPlane.lean
```

The two Lean folders contain scope notes and the original axiom reports. These files cover selected auxiliary lemmas. The full theorems rely on written arguments.

## Provenance

The two original research records are preserved byte for byte under `verification/r36` and `verification/r38`. Their commit IDs and file digests are in `verification/origins.json`. The Lean folders and separate checker are supplements. The joint paper corrects the original statement as described in [ERRATUM.md](ERRATUM.md).
