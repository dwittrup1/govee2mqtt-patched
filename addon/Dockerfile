FROM ghcr.io/home-assistant/amd64-base-debian:bookworm

# Built by .github/workflows/release.yml from the source in this repository
ARG BUNDLE_URL=https://github.com/dwittrup1/govee2mqtt-patched/releases/download/2026.03.25-patched1/govee-amd64.tar.gz
ARG BUNDLE_SHA256=df8b85e70f4127de87b2d7bcc88cd8671df6ff17430b8d39e143c4ea48bc9a97

RUN set -eux; \
    curl -fsSL -o /tmp/govee.tar.gz "$BUNDLE_URL"; \
    echo "$BUNDLE_SHA256  /tmp/govee.tar.gz" | sha256sum -c -; \
    mkdir -p /app; \
    tar -xzf /tmp/govee.tar.gz -C /app; \
    rm /tmp/govee.tar.gz

COPY run.sh /run.sh
RUN chmod a+x /run.sh
CMD [ "/run.sh" ]
