# scRNA-seq Annotation Benchmark Challenge

A benchmarking framework for evaluating automated cell type annotation methods on single-cell RNA sequencing (scRNA-seq) data.

## Overview

This repository provides the code and workflows used in the scRNA-seq Annotation Benchmark Challenge, designed to systematically compare and evaluate the performance of cell type annotation tools across diverse datasets and biological contexts.

## Features

- Preprocessing pipelines for `.h5ad` scRNA-seq datasets including feature filtering, and normalization
- Integration with leading annotation tools CellTypist
- Support for both per-cell and majority-voting annotation strategies
- Reproducible benchmarking scripts across multiple samples and datasets

## Requirements

- Python 3.11+
- `scanpy`
- `celltypist`
- `scimap`
- `anndata`
- `pandas`, `numpy`

## Usage

\```bash
# Clone the repository
git clone https://github.com/JianXing2/scRNA-seq-Annotation-Benchmark-Challenge.git
cd scRNA-seq-Annotation-Benchmark-Challenge
\```

## Output

Annotation results are saved as CSV files containing per-cell predicted labels and majority-voting consensus labels for downstream analysis.
