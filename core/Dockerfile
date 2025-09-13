# Start from Debian Slim - Bookworm (12.1)
FROM debian:bookworm-slim

# Install system dependencies (Debian/apt equivalents)
RUN apt-get update && apt-get install -y --no-install-recommends \
        git \
        git-lfs \
        curl \
        bash \
        build-essential \
        libstdc++6 \
        ca-certificates \
        pandoc \
        unzip \
        texlive \
        texlive-xetex \
        texlive-luatex \
        cmake \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/*

# Install Quarto
RUN QUARTO_VERSION=1.7.34 && \
    curl -LO -k "https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_VERSION}/quarto-${QUARTO_VERSION}-linux-amd64.tar.gz" && \
    tar -C /opt -xvzf "quarto-${QUARTO_VERSION}-linux-amd64.tar.gz" && \
    ln -s "/opt/quarto-${QUARTO_VERSION}/bin/quarto" /usr/local/bin/quarto && \
    rm -rf "quarto-${QUARTO_VERSION}-linux-amd64.tar.gz"

# Set default shell
SHELL ["/bin/bash", "-c"]

# Default command
CMD ["bash"]