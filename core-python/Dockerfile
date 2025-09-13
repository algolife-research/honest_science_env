# Start from core image
ARG REGISTRY=ghcr.io
ARG OWNER=algolife-research
ARG IMAGE=honest_science
FROM ${REGISTRY}/${OWNER}/${IMAGE}:core

# Install Python and Python dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
        python3 \
        python3-pip \
        python3-venv \
        libffi-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/*

# Create a virtual environment to avoid system-managed Python (PEP 668) and install Python packages there
RUN python3 -m venv /opt/venv && \
    /opt/venv/bin/pip install --upgrade pip setuptools wheel && \
    /opt/venv/bin/pip install numpy pandas matplotlib jupyterlab && \
    # ensure venv binaries are on PATH for later image usage
    ln -s /opt/venv/bin/python /usr/local/bin/python3-venv || true && \
    ln -s /opt/venv/bin/pip /usr/local/bin/pip3-venv || true

ENV PATH="/opt/venv/bin:${PATH}"

# Set default shell
SHELL ["/bin/bash", "-c"]

# Default command
CMD ["bash"]