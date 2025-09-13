# Honest Science Environments

Docker images for the honest science book.

## Overview

This repository contains multiple Docker images providing layered scientific computing environments:

- **core**: Base image with Quarto for document publishing, LaTeX for document generation, Git, and other development tools
- **core-r**: Extends core with R and tidyverse/common data analysis packages
- **core-python**: Extends core with Python 3 and scientific packages (numpy, pandas, matplotlib, jupyterlab)

## Docker Images

The Docker images are automatically built and pushed to GitHub Container Registry on every push to the main branch.

### Using the Images

Pull the images:
```bash
# Base image with Quarto
docker pull ghcr.io/algolife-research/honest_science:core

# With R support
docker pull ghcr.io/algolife-research/honest_science:core-r

# With Python support
docker pull ghcr.io/algolife-research/honest_science:core-python
```

Run an interactive container:
```bash
# Example with Python support
docker run -it ghcr.io/algolife-research/honest_science:core-python

# Example with R support
docker run -it ghcr.io/algolife-research/honest_science:core-r

# Base image
docker run -it ghcr.io/algolife-research/honest_science:core
```

### Building Locally

To build the images locally:
```bash
# Build base image
docker build -t honest_science:core ./core

# Build R image (depends on core)
docker build -t honest_science:core-r ./core-r

# Build Python image (depends on core)
docker build -t honest_science:core-python ./core-python
```