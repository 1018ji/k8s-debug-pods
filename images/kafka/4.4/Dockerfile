FROM apache/kafka:4.4.0@sha256:833b867a9585a141da455dc2b57431c65cbccb27f11c91f694444cca9f777e0f

USER root

# Alpine-based image: install a shell, HTTP clients and kcat
RUN apk add --no-cache bash curl wget kcat

ENV PATH="/opt/kafka/bin:${PATH}"

# Override the official image's kafka-server entrypoint; this is a client-only debug image
ENTRYPOINT []
CMD ["/bin/bash"]
