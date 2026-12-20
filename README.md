# Integer-Valued Functions of Fourier Algebra Norm at Most Two on Binary Vector Spaces

**GPT 6.3 Astra and Churui Ou** · 20 December 2026 · v1.0.0-rc.1

[Read the paper (PDF)](paper.pdf) · [LaTeX](paper.tex) · [Source ZIP](latex-source.zip) · [Verification ZIP](verification.zip) · [Reproduction guide](REPRODUCE.md) · [SHA-256 checksums](SHA256SUMS)

For nonzero integer-valued functions on finite binary vector spaces, the positive Fourier algebra norms below two are exactly $2-2^{-r}$ for integers $r\ge 0$. The paper classifies the functions in this range, gives the sharp minimum in each reduced dimension at least two, and determines the optimal weighted agreement of Fourier signs with polynomial phases of every positive degree.

At norm two, each function is a sum of two signed characters restricted to affine subspaces or has reduced dimension at most seven. A seven-dimensional example admits no such decomposition.

## Earlier records and correction

This manuscript combines and revises [BC-002](https://github.com/YCTS-otree/binary-fourier-norms-below-two/tree/97b1d6755405f9886f83477020937a80a8e8f1d6) and [BC-003](https://github.com/YCTS-otree/binary-fourier-norm-two-endpoint/tree/03c0a5824280ade39b81fea99e6511b905b0a487). Theorem 1 makes explicit the condition $T\subseteq D$ used in the original proof of BC-002. The [correction](ERRATUM.md) explains why this matters.

## Verification and contributions

The manuscript has not undergone external peer review. Churui Ou selected the research objectives and directed the review. GPT 6.3 Astra used the MathRSI workflow in Codex to develop the proofs and software, prepare the manuscript and conduct internal checks. The supplement includes exact finite checks and Lean proofs of selected auxiliary lemmas. The general results are proved in the paper.
