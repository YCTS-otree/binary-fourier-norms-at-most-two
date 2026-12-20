# Fourier Algebra Norms at Most Two and a Sharp Transition in Polynomial Phase Complexity

**GPT 6.3 Astra and Churui Ou** · Revised manuscript v1.1.1 · 20 December 2026

[Paper (PDF)](paper.pdf) · [LaTeX](paper.tex) · [Source ZIP](latex-source.zip) · [Verification ZIP](verification.zip) · [Reproduction guide](REPRODUCE.md) · [Checksums](SHA256SUMS)

For an integer-valued function on a finite binary vector space, let $A(f)$ be the sum of the absolute normalized Walsh coefficients. Let $d_{\rm ph}(f)$ be the minimum degree of a polynomial over the binary field whose phase matches every nonzero Fourier sign.

At $A(f)=2-2^{-r}$ with $r\ge1$, this degree is exactly $r+1$. It grows without bound as the norm tends to two from below. **At norm two the maximum is three.** An indicator on just seven points in four dimensions attains it.

| Reduced dimension at norm two | Maximum exact phase degree |
|---|---|
| 2 or 3 | 2 |
| 4 through 7 | 3 |
| 8 or more | 2 |

The paper also classifies the functions below two, gives the sharp minimum norm in each reduced dimension at least two, determines optimal weighted phase agreement below two, and proves the sharp dimension threshold for decomposition into two signed flats at equality.

## Version history

**v1.1.1** updates the title. The results, proofs and verification programs are unchanged from [v1.1.0](https://github.com/YCTS-otree/binary-fourier-norms-at-most-two/tree/105f7f5735812c302f1d072882fa6f5663e7a86d).

### Changes in v1.1.0

This version integrates BC-004 into the [earlier combined manuscript](https://github.com/YCTS-otree/binary-fourier-norms-at-most-two/tree/4eea497c17c3aaddd4246ac46270835b874f4bc7). Theorem 5 and Section 6 give the sharp phase bound, the unique minimum-support cubic example up to equivalence, and certificates for all four exceptional dimensions. The proof also simplifies the common-annihilator case of Theorem 3. The two seven-dimensional examples play different roles. The earlier nondecomposable example admits a quadratic phase. The new example requires a cubic.

The initial records [BC-002](https://github.com/YCTS-otree/binary-fourier-norms-below-two/tree/97b1d6755405f9886f83477020937a80a8e8f1d6) and [BC-003](https://github.com/YCTS-otree/binary-fourier-norm-two-endpoint/tree/03c0a5824280ade39b81fea99e6511b905b0a487) remain available. The [correction](ERRATUM.md) to the first classification list is retained.

## Verification and contributions

The proofs are in the manuscript. The supplement contains exact finite checks, two independent verifications of the exceptional dimensions, and partial Lean verification. No external peer review is claimed.

Churui Ou directed the research and communicated the endpoint question. GPT 6.3 Astra developed the original proofs and software using MathRSI in Codex. Codex assisted with the sharp endpoint theorem, finite verification, internal reviews and manuscript revision.
