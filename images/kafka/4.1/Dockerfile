FROM apache/kafka:4.1.2@sha256:5cc2a2fd93fa2687b44015eee04fb2c3edd9e526bd64bf8bec5ff1e268772e0e

USER root

# Alpine-based image: install a shell, HTTP clients and kcat
RUN apk add --no-cache bash curl wget kcat

ENV PATH="/opt/kafka/bin:${PATH}"

# Override the official image's kafka-server entrypoint; this is a client-only debug image
ENTRYPOINT []
CMD ["/bin/bash"]
