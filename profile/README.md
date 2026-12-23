<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/bixverse-dark.png">
    <img alt="bixverse: Rust-accelerated tools for omics data in the life sciences" src="assets/bixverse-light.png" width="600">
  </picture>
</p>

<p align="center"><em><b>bix</b> as in bioinformatics, <b>verse</b> as in universe.</em></p>

Computational biology and bioinformatics methods, (re)written in Rust and served
to R and Python. Single cell, bulk transcriptomics, enrichment, networks,
embeddings, nearest neighbour search. Analyse millions of cells on a laptop
(fast). Where a GPU pays off, the kernels are written in cubecl on top of
`wgpu`, so they run on Metal, Vulkan or DX12 alike.

## Python and Rust.

Rust crates with Python wiring.

| Crate | What it does |
|---|---|
| [bixverse-rs](https://github.com/GregorLueg/bixverse-rs) | The numerical engine behind bixverse: single cell (also in Python), bulk and graph numerics. |
| [scbix](https://github.com/bixverse/scbix) | AnnData front end to bixverse-rs |
| [ann-search-rs](https://github.com/bixverse/ann-search-rs) | Approximate nearest neighbour indices |
| [manifolds-rs](https://github.com/bixverse/manifolds-rs) | 2D embeddings: UMAP, tSNE, diffusion maps |
| [edge-rs](https://github.com/bixverse/edge-rs) | edgeR, limma-voom and NEBULA, with GPU support for NEBULA |
| [bonsai-rs](https://github.com/bixverse/bonsai-rs) | Bonsai tree-based visualisation |
| [cnv-sc-rs](https://github.com/bixverse/cnv-sc-rs) | Copy number variation calling in single cell tumour data |
| [evoc-rs](https://github.com/bixverse/evoc-rs) | EVoC clustering |
| [node2vec-rs](https://github.com/bixverse/node2vec-rs) | node2vec on CPU or via Burn |
| [milk-rs](https://github.com/bixverse/milk-rs) | MILK: recursive greedy radius-cover clustering of cells into a tree |
| [bxatlas-rs](https://github.com/bixverse/bxatlas-rs) | Atlas-scale, cloud-first storage for single cell counts. Pre-release: API and on-disk layout can still change |

```
uv pip install bixverse # or scbix, ann-search, manifolds-rs, milk-rs
```

## R

R packages that use `rextendr` to wire up the Rust code into R.

| Package | What it does |
|---|---|
| [bixverse](https://github.com/GregorLueg/bixverse) | The main package: single cell suite, enrichment and GSEA, bulk DGE, co-expression, network diffusion, ontology similarity |
| [bixverse.gpu](https://github.com/GregorLueg/bixverse.gpu) | GPU-accelerated methods via cubecl/wgpu |
| [bixverse.plots](https://github.com/GregorLueg/bixverse.plots) | Plotting helpers |
| [manifoldsR](https://github.com/GregorLueg/manifoldsR) | UMAP, tSNE, diffusion maps and friends |
| [annsearchR](https://github.com/GregorLueg/annsearchR) | Fast approximate nearest neighbour search |
| [genewalkR](https://github.com/GregorLueg/genewalkR) | node2vec and graph-based methods |

```r
install.packages("bixverse", repos = c("https://gregorlueg.r-universe.dev", "https://cloud.r-project.org"))
```

## Rust

Pure Rust crates.

| Crate | What it does |
|---|---|
| [sanity-sc-rs](https://github.com/bixverse/sanity-sc-rs) | Clean room port of Sanity |
| [splatter-sc](https://github.com/bixverse/splatter-sc) | Splatter as a small binary, for simulating single cell data |
| [cubecl-utils-rs](https://github.com/bixverse/cubecl-utils-rs) | Utilities for cubecl kernel development |

## Agent skills

[skills](https://github.com/bixverse/skills) mirrors the agent skills that ship
with the packages, so Claude Code, Codex and friends use the real API instead of
guessing at it.

```sh
npx skills add bixverse/skills
```

Benchmarks against other single cell suites live in
[single-cell-benchmark](https://github.com/GregorLueg/single-cell-benchmark).

Questions, ideas, or something you built with it? Head to
[Discussions](https://github.com/orgs/bixverse/discussions). Maintained by
[Gregor Lueg](https://github.com/GregorLueg).
