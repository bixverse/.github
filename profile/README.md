<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/bixverse-dark.png">
    <img alt="bixverse: Rust-accelerated tools for omics data in the life sciences" src="assets/bixverse-light.png" width="600">
  </picture>
</p>

<p align="center"><em><b>bix</b> as in bioinformatics, <b>verse</b> as in universe.</em></p>

Computational biology and bioinformatics methods, (re)written in Rust and served
to R and Python. Single cell, bulk transcriptomics, enrichment, networks,
embeddings, nearest neighbour search. Analyse a million cells on a laptop
(fast). Where a GPU pays off, the kernels are written in cubecl on top of
`wgpu`, so they run on Metal, Vulkan or DX12 alike.

## R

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

## Python and Rust.

| Crate | What it does |
|---|---|
| [bixverse-rs](https://github.com/GregorLueg/bixverse-rs) | The engine behind bixverse: single cell, bulk and graph numerics |
| [scbix](https://github.com/GregorLueg/scbix) | AnnData front end to bixverse-rs |
| [ann-search-rs](https://github.com/GregorLueg/ann-search-rs) | Approximate nearest neighbour indices |
| [manifolds-rs](https://github.com/GregorLueg/manifolds-rs) | 2D embeddings: UMAP, tSNE, diffusion maps |
| [edge-rs](https://github.com/GregorLueg/edge-rs) | edgeR, limma-voom and NEBULA, with GPU support for NEBULA |
| [bonsai-rs](https://github.com/GregorLueg/bonsai-rs) | Bonsai tree-based visualisation |
| [cnv-sc-rs](https://github.com/GregorLueg/cnv-sc-rs) | Copy number variation calling in single cell tumour data |
| [evoc-rs](https://github.com/GregorLueg/evoc-rs) | EVoC clustering |
| [node2vec-rs](https://github.com/GregorLueg/node2vec-rs) | node2vec on CPU or via Burn |

```
uv pip install scbix   # or bixverse, ann-search, manifolds-rs
```

## Rust

| Crate | What it does |
|---|---|
| [milk-rs](https://github.com/GregorLueg/milk-rs) | Port of MILK |
| [sanity-sc-rs](https://github.com/GregorLueg/sanity-sc-rs) | Clean room port of Sanity |
| [splatter-sc](https://github.com/GregorLueg/splatter-sc) | Splatter as a small binary, for simulating single cell data |
| [bxatlas-rs](https://github.com/GregorLueg/bxatlas-rs) | Building single cell atlases in the cloud |
| [cubecl-utils-rs](https://github.com/GregorLueg/cubecl-utils-rs) | Utilities for cubecl kernel development |

Benchmarks against other single cell suites live in
[single-cell-benchmark](https://github.com/GregorLueg/single-cell-benchmark).

Questions, ideas, or something you built with it? Head to
[Discussions](https://github.com/orgs/bixverse/discussions). Maintained by
[Gregor Lueg](https://github.com/GregorLueg).
