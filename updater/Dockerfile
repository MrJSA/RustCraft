# Build context is the repository root (see .dockerignore): the workspace Cargo.lock fixes every dependency version,
# and --locked fails the build instead of resolving newer versions.
# Exact Rust version on purpose (same as the backend): raise it deliberately, not with every Rust release.
FROM rust:1.100-alpine AS builder
RUN apk add --no-cache musl-dev
WORKDIR /usr/src/rustcraft
# Pre-fetch and cache dependencies (the workspace needs both members; the backend is only a placeholder here)
COPY Cargo.toml Cargo.lock ./
COPY backend/Cargo.toml backend/
COPY updater/Cargo.toml updater/
RUN mkdir backend/src updater/src \
    && echo "fn main() {}" > backend/src/main.rs \
    && echo "fn main() {}" > updater/src/main.rs \
    && (cargo build --release --locked -p updater || true) \
    && rm -rf updater/src
COPY updater/src updater/src
RUN touch updater/src/main.rs && cargo build --release --locked -p updater

# Docker CLI (incl. compose plugin) + git to update the checkout and rebuild the shop
FROM docker:27-cli
# ssh-keygen verifies the signatures of release tags
RUN apk add --no-cache git openssh-keygen
COPY --from=builder /usr/src/rustcraft/target/release/updater /usr/local/bin/updater
ENV REPO_DIR=/repo SECRETS_DIR=/secrets RUST_LOG=info
CMD ["updater"]
