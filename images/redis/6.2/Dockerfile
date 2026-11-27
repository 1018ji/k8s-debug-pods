FROM redis:6.2-bookworm@sha256:25e5c748e65892d29c2682a0f42d3b12765f9406cbe8eabe7acdc569f4708542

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
