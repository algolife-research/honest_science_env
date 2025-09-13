# Start from core image
ARG REGISTRY=ghcr.io
ARG OWNER=algolife-research
ARG IMAGE=honest_science
FROM ${REGISTRY}/${OWNER}/${IMAGE}:core

# Install R and R dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
        r-base \
        r-base-dev \
        libcurl4-openssl-dev \
        libxml2-dev \
        libssl-dev \
        libfontconfig1-dev \
        libharfbuzz-dev \
        libfribidi-dev \
        libfreetype6-dev \
        libpng-dev \
        libtiff5-dev \
        libjpeg-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/*

# Install core R packages for scientific computing
RUN R -e "install.packages(c('tidyverse', 'ggplot2', 'dplyr', 'readr', 'tidyr', 'stringr', 'lubridate', 'knitr', 'rmarkdown', 'devtools', 'remotes'), repos='https://cloud.r-project.org/')"

# Set default shell
SHELL ["/bin/bash", "-c"]

# Default command
CMD ["bash"]