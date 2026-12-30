# James Kurz

I study extremal and probabilistic combinatorics, focusing on sharp thresholds, exact counting formulas, and polyhedral rounding for large graphs, hypergraphs, and combinatorial designs. Each repository pairs a standalone manuscript with deterministic verification scripts and, where noted, companion Lean 4 proofs.

## Start Here

- **[`steiner-triple-systems-asymptotics`](https://github.com/jameskurz-personal/steiner-triple-systems-asymptotics):** Proves the full $(1 + o(1))$ asymptotic formula counting Steiner triple systems, establishes the Poisson(1/168) limit for Fano subsystems, and formalizes the core in Lean 4.
- **[`chromatic-number-random-graphs`](https://github.com/jameskurz-personal/chromatic-number-random-graphs):** Maps the four-phase fluctuation diagram and limiting laws for the chromatic number of dense random graphs, backed by a 24-page reader guide and Lean 4 library.
- **[`fractional-clique-threshold-hypergraphs`](https://github.com/jameskurz-personal/fractional-clique-threshold-hypergraphs):** Closes the remaining logarithmic gap in the density threshold for fractional clique decompositions across every fixed hypergraph uniformity $r \ge 3$, with fourteen Lean- and GMP-checked lower-bound records.

## Five Research Programs

### 1. Steiner Triple Systems & Design Enumeration
Counting designs opens the door to the exact structure of a typical random system:
- **Enumeration foundations:** [`steiner-triple-systems-asymptotics`](https://github.com/jameskurz-personal/steiner-triple-systems-asymptotics) gives the asymptotic total count, and [`triangle-decompositions-nearly-complete-graphs`](https://github.com/jameskurz-personal/triangle-decompositions-nearly-complete-graphs) extends it to nearly complete graphs with sparse forbidden edges.
- **Random design structure:** [`subsystems-random-steiner-triple-systems`](https://github.com/jameskurz-personal/subsystems-random-steiner-triple-systems) proves the Poisson(1/168) subsystem law and planar/simple counts, while [`steiner-triple-systems-limit-laws`](https://github.com/jameskurz-personal/steiner-triple-systems-limit-laws) derives parallel-class counts, joint Gaussian limits, and second-order covariances.

### 2. Fractional Decompositions & Absorber Densities
How dense must a graph or hypergraph be to pack and absorb every leftover edge into exact copies of a motif?
- **Fractional thresholds:** [`hypergraph-fractional-clique-decompositions`](https://github.com/jameskurz-personal/hypergraph-fractional-clique-decompositions) settles the optimal codegree exponent $r - 1$, [`fractional-clique-threshold-hypergraphs`](https://github.com/jameskurz-personal/fractional-clique-threshold-hypergraphs) closes the remaining logarithmic factor, [`fractional-clique-decompositions-graphs`](https://github.com/jameskurz-personal/fractional-clique-decompositions-graphs) sharpens minimum-degree bounds for graph cliques, and [`pair-marginal-extension-partite-cliques`](https://github.com/jameskurz-personal/pair-marginal-extension-partite-cliques) solves the partite pair-marginal extension step.
- **Absorbers & random packings:** [`clique-absorber-density`](https://github.com/jameskurz-personal/clique-absorber-density) proves $d_{\mathrm{abs}}(K_q) = q$ with strict non-attainment for every $q \ge 3$, [`absorber-density-barriers`](https://github.com/jameskurz-personal/absorber-density-barriers) maps cycle, overlap-cycle, and hypergraph absorber barriers, and [`random-hypergraph-decompositions`](https://github.com/jameskurz-personal/random-hypergraph-decompositions) turns those absorbers into optimal-leave random packings and regular decompositions.

### 3. Coloring Random Graphs & Hypergraphs
Building out from [`chromatic-number-random-graphs`](https://github.com/jameskurz-personal/chromatic-number-random-graphs), five companions extend the theory across models and coloring variants:
- **Random regular graphs:** [`chromatic-number-random-regular-graphs`](https://github.com/jameskurz-personal/chromatic-number-random-regular-graphs) transfers coloring laws from binomial to regular graphs, and [`independence-number-random-regular-graphs`](https://github.com/jameskurz-personal/independence-number-random-regular-graphs) proves two-point concentration across every growing degree.
- **Fractional, list, and hypergraph coloring:** [`fractional-chromatic-number-random-graphs`](https://github.com/jameskurz-personal/fractional-chromatic-number-random-graphs) gives an exact matching formula and Gaussian limit, [`list-chromatic-gap-random-graphs`](https://github.com/jameskurz-personal/list-chromatic-gap-random-graphs) narrows the list-coloring gap and cuts the DP-coloring upper constant by 288x at $p = 1/2$, and [`chromatic-number-random-hypergraphs`](https://github.com/jameskurz-personal/chromatic-number-random-hypergraphs) shows list and ordinary coloring coincide in dense random hypergraphs.

### 4. Graph Minors, Subdivisions & Vizing's Conjecture
- **Large cliques inside random graphs:** [`topological-clique-number-random-graphs`](https://github.com/jameskurz-personal/topological-clique-number-random-graphs) pins down the routing threshold, two-point law, and exact third-order gap for clique subdivisions, while [`hadwiger-number-random-graphs`](https://github.com/jameskurz-personal/hadwiger-number-random-graphs) establishes two-point concentration for clique minors.
- **Domination & Vizing's conjecture:** [`integer-domination-cartesian-products`](https://github.com/jameskurz-personal/integer-domination-cartesian-products) proves the integer-domination product bound for demand at least three in Lean 4 and raises demand two to 223/250, while [`sharp-gnm-threshold-vizing`](https://github.com/jameskurz-personal/sharp-gnm-threshold-vizing) proves the $m = n^{5/4}$ concentration transition and extends Vizing's conjecture for random graphs down to $n^{-4/5+\varepsilon}$.
- **Structural extremal problems:** [`feedback-arcs-triangle-free-digraphs`](https://github.com/jameskurz-personal/feedback-arcs-triangle-free-digraphs) bounds feedback arc sets in triangle-free oriented graphs, [`erdos-hajnal-pentagon-pendant`](https://github.com/jameskurz-personal/erdos-hajnal-pentagon-pendant) proves the Erdős-Hajnal property for a pentagon with a pendant edge, and [`merino-welsh-treewidth-three`](https://github.com/jameskurz-personal/merino-welsh-treewidth-three) settles the multiplicative Merino-Welsh conjecture for multigraphs of treewidth at most three.

### 5. TSP, 2ECSS & Polyhedral Rounding
How much extra network cost appears when fractional routing plans must become whole edges?
- **Half-integral rounding:** [`half-integral-tsp`](https://github.com/jameskurz-personal/half-integral-tsp) rounds half-integral TSP solutions below 1.457122 and proves 4/3 across nested families up to 17 vertices, while [`half-integral-2ecss`](https://github.com/jameskurz-personal/half-integral-2ecss) gives a deterministic 126/85 bound for weighted 2-edge-connected subgraphs.
- **Cut gaps & cubic covers:** [`gapped-subtour-rounding`](https://github.com/jameskurz-personal/gapped-subtour-rounding) rounds subtour points with a cut gap below 3/2, and [`uniform-tour-covers`](https://github.com/jameskurz-personal/uniform-tour-covers) classifies uniform tour covers of cubic graphs.

### Shared Lean 4 Library
Reusable Lean 4.37.0 modules for probabilistic combinatorics, entropy inequalities, and factorial-moment central limit theorems live in [`lean-probcomb-clt`](https://github.com/jameskurz-personal/lean-probcomb-clt).

## About

**James Kurz** · Independent Researcher · [james.kurz@gmail.com](mailto:james.kurz@gmail.com) · [ORCID 0009-0005-1784-7675](https://orcid.org/0009-0005-1784-7675)

I conceive and direct this research program and take responsibility for its claims. AI systems contributed substantially to proof exploration, adversarial refereeing, exposition, verification scripts, and Lean 4 formalization. I have not checked every line of every written manuscript by hand, and these preprints have not yet undergone external human peer review. Each repository documents the exact boundary between kernel-checked Lean 4 theorems, deterministic finite verifiers, and paper-proved asymptotic arguments. Corrections are welcome at [james.kurz@gmail.com](mailto:james.kurz@gmail.com).
