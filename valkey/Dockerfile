# --- Build stage ---
FROM cgr.dev/chainguard/wolfi-base:latest AS build

ARG TARGETOS
ARG TARGETARCH
ARG VERSION="9.2.1"

RUN apk add --no-cache \
  automake \
  autoconf \
  build-base \
  openssl-4.0-dev \
  systemd-dev \
  zstd-dev \
  zstd-static

ADD https://github.com/valkey-io/valkey.git#${VERSION} /build

WORKDIR /build

# Disable protected mode by default
# https://github.com/valkey-io/valkey-container/blob/mainline/9.1/debian/Dockerfile#L37
RUN sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' src/config.c

# Build options
ENV BUILD_TLS=yes
ENV BUILD_ZSTD=yes
ENV USE_SYSTEMD=yes

RUN set -ex ; \
  make -j "$(nproc)" all ; \
  make INSTALL_BIN="${PWD}/dist" install ; \
  strip ${PWD}/dist/valkey-*

# --- Final stage ---
FROM cgr.dev/chainguard/wolfi-base:latest

COPY --from=build /build/dist/ /usr/bin/

RUN set -ex ; \
  addgroup -S -g 999 valkey ; \
  adduser -S -D -H -s /bin/false -u 999 -G valkey valkey

RUN set -ex ; \
  install -d -o valkey -g valkey -m 0750 /etc/valkey ; \
  install -d -o valkey -g valkey -m 0700 /var/lib/valkey

COPY --from=build --chown=valkey:valkey \
  /build/valkey.conf /etc/valkey/valkey.conf
COPY --from=build --chown=valkey:valkey \
  /build/sentinel.conf /etc/valkey/sentinel.conf

RUN apk add --no-cache \
  libsystemd \
  openssl-4.0-libssl \
  openssl-4.0-libcrypto

WORKDIR /var/lib/valkey

USER valkey

EXPOSE 6379/tcp

VOLUME [ "/var/lib/valkey" ]

ENTRYPOINT [ "/usr/bin/valkey-server" ]
