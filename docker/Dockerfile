FROM rust:alpine AS build

ARG CHECKSUM=c59b1f1c3d5029979f0093438c6844909cce660badcf25f1420fdf7d334ef949
ARG VERSION=0.4.3

RUN mkdir /build
WORKDIR /build

ADD --checksum=sha256:${CHECKSUM} \
	https://github.com/lonewolf-im/lonewolf/archive/refs/tags/v${VERSION}.tar.gz /build/lonewolf.tar.gz
RUN tar -xzf lonewolf.tar.gz
RUN mv lonewolf-${VERSION} lonewolf
WORKDIR /build/lonewolf
RUN mkdir /build/bin
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/usr/local/cargo/git \
    --mount=type=cache,target=/build/lonewolf/target \
	cargo build --release --locked -p lonewolf -p lonewolfctl && \
	cp /build/lonewolf/target/release/lonewolf /build/bin/ && \
	cp /build/lonewolf/target/release/lonewolfctl /build/bin/

FROM alpine:latest AS release

RUN mkdir /app
WORKDIR /app

COPY --from=build /build/bin/lonewolf /app/
COPY --from=build /build/bin/lonewolfctl /app/

ENV UID=1000
ENV GID=1000
RUN addgroup --gid ${GID} app && \
	adduser -H -D -u ${UID} -G app -s /bin/sh app
# Create and chown before mounting volumes to keep ownership
RUN mkdir /app/data /app/run /app/certs
RUN chown -R app:app /app
USER app

VOLUME /app/data
VOLUME /app/run
VOLUME /app/certs

EXPOSE 5280
EXPOSE 5222
EXPOSE 5269

CMD ./lonewolf --config ./lonewolf.toml
