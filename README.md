# LieAlgebraCohomology

SageMath scripts and Jupyter notebooks for constructing 2-step nilpotent Dani–Mainkar Lie algebras associated with finite simple graphs, computing their Chevalley–Eilenberg commutative differential graded algebras (CDGAs), and classifying cohomology classes.

> **Related Preprint:** Marco Aldi, Samuel Bevins, Eleftherios Chatzitheodoridis, Sergio Da Silva, Quincy Frias, and Tomás Mejía Gómez, *"Poincaré polynomials of nilmanifolds associated with path graphs,"* [`arXiv:2611.17014`](https://arxiv.org/abs/2611.17014) (2026).  
> **Interactive Walkthrough:** [7-Beat Path Graph Nilmanifold Cohomology Explainer](https://sjbevins.com/notes/explainers/path-graph-nilmanifolds) on [`sjbevins.com`](https://sjbevins.com).

## Repository Contents

| Path | Description |
| :--- | :--- |
| `LieAlgebraFromGraph` | Core SageMath helper constructing the 2-step nilpotent Lie algebra $\mathfrak{n}(G)$ associated with a graph $G$. |
| `Cohomology Functions/misc.ipynb` | Core utilities (`graph_to_CDGA`, `count_cocycles`, `classify_cocycles`) for building the Chevalley–Eilenberg CDGA and inspecting third-degree cohomology classes. |
| `Cocycle Classification.ipynb` | Notebook for classifying cocycle representatives in the graph Lie algebra cohomology complex. |
| `P4 Checker.ipynb` | Explicit verification notebook for the path graph $P_4$ nilmanifold cohomology structure. |

## Requirements

- [SageMath](https://www.sagemath.org/) 9.7+ (with Jupyter kernel enabled for `.ipynb` notebooks).

## Citation

```bibtex
@article{aldi2026pathnilmanifolds,
  title         = {Poincar{\'e} polynomials of nilmanifolds associated with path graphs},
  author        = {Aldi, Marco and Bevins, Samuel and Chatzitheodoridis, Eleftherios and Da Silva, Sergio and Frias, Quincy and Mej{\'i}a G{\'o}mez, Tom{\'a}s},
  year          = {2026},
  eprint        = {2611.17014},
  archivePrefix = {arXiv}
}
```