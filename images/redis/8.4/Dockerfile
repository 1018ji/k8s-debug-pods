FROM redis:8.4-bookworm@sha256:c22af04bb576503bf16b3e34a1fd2fd82de0f765afd866d2e380145e0af30d78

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
