# Reflection of attainable maxima about a Fibonacci number

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · Verification package v2.0.0 · 29 December 2026

[Hexagon manuscript 2612.07134](https://hexagonmath.org/2612.07134) · [Zenodo, all versions](https://doi.org/10.5281/zenodo.25598195) · [Repository](https://github.com/atsuosadahiro-gif/fibonacci-reflection-companion)

## Changes in version 2

Section 7 corrects the sign in the projection argument for the 448 case. The theorem and proposition remain unchanged. Sections 2–8 clarify the induction, connectivity, basis selection, collisions and final restriction tests.

## Reproduction

Run `bash verify.sh` in the extracted directory. Use Bash, GNU coreutils (including sha256sum), cmp, GNU g++ with C++17, Python 3.10+ and SymPy. Leave assertions enabled. The wrapper works in a temporary directory, compares four logs and two regenerated CSV files byte for byte, and verifies checksums before and after the run. The success message is `UNIT-P5 v2.0.0 PASS`.

Build the paper separately by running `pdflatex -no-shell-escape main.tex` twice in a writable copy with the required TeX packages installed. The manuscript SHA-256 is `cee14c407783d502289065a1ad050d008f6a7ade75df318c2a3bc89bd6ab2abd`.

## Additional checks

- check_v2.py runs check_local.py and checks the determinant 28 branches, the 424 case and the three signed coefficients at D, Y and Z.
- coverage.py generates coverage.csv for the 32 restrictions at each stage and the subsequent tests. Signed column indices 5 and 6 denote x and y. Indices 7 through 9 denote b, u2 and u3. The collision is recorded at stage 3.
- audit3.py checks induction inequalities, separation margins and both signs of the collision transition.
- baseline.log, local.log, coverage.log and audit3.log are the reference outputs. The two terminal searches share prefix generation. Finite checks do not establish the general theorem on their own.

## Baseline checks in check/

- base.cpp, base.csv and small.py reproduce the base cases and two-step extensions.
- limits.py checks the deletion estimates and the uniform threshold. contact.py covers the first rows and the 28 case. audit.py covers the 31 case. base.py, chain.py and core.py support these checks.
- audit201.py adapts the second local implementation to c = 0.48786. It tests the 1077 branch, the two orders of selecting the competing continuation and other Gram borders by exact inversion. QSPACE-UNIT-U201-Contacts.csv is regenerated. Its tail count includes formal contact vectors before imposing all label restrictions.
- paths.py checks extensions of known families only. Its two counts can overlap.
- run.py uses a deliberately relaxed prefix bound 0.4878 for both supplementary searches. ranked.cpp uses the rank and coverage filters. scan.cpp omits both and checks every terminal determinant and vector identity. ranked.log and expected.log are their respective reference outputs.
- order.py checks the path inequalities and all six orders of the three final borders for each row of the regenerated CSV. Two of the eight rows are formal only.
- checks.log records the internal run. These checks do not replace independent review.

SHA256SUMS covers the other files in this archive.

ChatGPT generated the arguments, text and verification programs under the author’s direction.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
