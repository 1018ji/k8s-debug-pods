FROM redis:7.4-bookworm@sha256:6b645a37f49b0546582468706b32e71a8b7fbb5ba4583d0f9e27a8004716b738

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    procps \
    curl \
    wget && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* \
           /tmp/* \
           /var/tmp/* \
           /var/cache/debconf/* \
           /var/lib/dpkg/status-old \
           /var/cache/apt/*.bin

# Override the official image's redis-server entrypoint; this is a client-only debug image
ENTRYPOINT []
CMD ["/bin/bash"]
