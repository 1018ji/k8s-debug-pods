FROM apache/kafka:3.9.2@sha256:05b4616e0702ef2729327705d54ad6b50ea70b271c4b730fabd2320789fb7b02

USER root

# Alpine-based image: install a shell, HTTP clients and kcat
RUN apk add --no-cache bash curl wget kcat

ENV PATH="/opt/kafka/bin:${PATH}"

# Override the official image's kafka-server entrypoint; this is a client-only debug image
ENTRYPOINT []
CMD ["/bin/bash"]
