# Reflection of attainable maxima about a Fibonacci number

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · Verification package v1.0.0 · 24 December 2026

[Hexagon preprint 2612.07134v1](https://hexagonmath.org/2612.07134v1). Build the submitted main.tex with two passes of pdflatex -no-shell-escape main.tex. Run sha256sum -c SHA256SUMS in the extracted directory before running the checks.

Separate verification materials for Section 9. Manuscript source SHA-256 55f270592ddc5b39afa14f136f3bf5fbb099a0359f1ee238ad919f354bf9880a

Run `bash check/run.sh` with GNU g++ (C++17 with GNU extensions), Python 3.10+, SymPy and cmp. Keep assertions enabled. No downloads are required. The script compiles to a temporary directory. The C++ enumeration is intended only for orders 10–12, apart from base.cpp for orders 7–8.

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
