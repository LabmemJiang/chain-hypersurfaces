# The Hodge conjecture for chain hypersurfaces and explicit cycles on septic fourfolds

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/chain-hypersurfaces)

For even $s\ge 2$ and degree $d\ge 3$, the paper computes the full middle Hodge rank and constructs a cycle basis for the hypersurface

$$
\sum_{i=0}^{s}x_i^{d-1}x_{i+1}+x_{s+1}^d=0.
$$

The rank is $d$, with four extra classes for $d\equiv 3\pmod 8$ and eight extra classes for $d\equiv 7\pmod{24}$. In degree seven and dimension four, Section 6 computes the intersection matrix of seven planes and eight differences of surfaces. Section 7 gives a good reduction criterion for the same fifteen classes to form a basis on a deformation.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
