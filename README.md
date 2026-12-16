# Long induced paths in C₄-free graphs

Alexander J. D. Russell · [ORCID 0009-0005-1759-4460](https://orcid.org/0009-0005-1759-4460) · Version 1.0.0

[Read the paper](paper/induced-paths-c4-free.pdf) · [LaTeX source](paper/induced-paths-c4-free.tex) · [Citation metadata](ZENODO_METADATA.json)

For every integer k ≥ 2²⁵⁶, every finite C₄-free graph of average degree at least 2k + 4 contains an induced path on at least ⌊k log k / 40⌋ vertices. This gives a lower bound of order d log d in terms of average degree d. The proof combines a degeneracy argument, a non-backtracking random walk across an unbalanced cut and a random greedy process with additional deletions. Consequences include a bound of order χ log χ for graphs of girth at least five and a restricted case of Conjecture 133 of Written on the Wall II.

## Scope

The number of vertices is the measure of path size. A copy of a four-cycle is excluded even if it has a chord. The explicit threshold and constants appear in the main theorem, with the numerical inequalities collected in the appendix.

The argument is analytic. It does not require Lean, external data or a computational certificate. The corollary on Written on the Wall II, Conjecture 133, requires a connected four-cycle-free graph and sufficiently large average local independence. The full conjecture remains outside the scope of the paper.

## Typesetting

With Tectonic 0.17.0 and its standard resources, run the following from the package root. All bibliography entries are in the TeX file.

```sh
tectonic --untrusted -r 2 paper/induced-paths-c4-free.tex
```

## Licence

© 2026 Alexander J. D. Russell. The manuscript and explanatory text are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
