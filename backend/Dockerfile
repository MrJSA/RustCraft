# Same Debian release as the runtime stage — a newer builder links against a glibc the runtime doesn't have.
# Exact Rust version on purpose: a new Rust release must not change or break the build unannounced. Raise it deliberately.
FROM rust:1.100-bookworm AS builder

# Build context is the repository root (see .dockerignore): the workspace Cargo.lock fixes every dependency version,
# and --locked fails the build instead of resolving newer versions.
WORKDIR /usr/src/rustcraft

# Pre-fetch and cache dependencies (the workspace needs both members; the updater is only a placeholder here)
COPY Cargo.toml Cargo.lock ./
COPY backend/Cargo.toml backend/
COPY updater/Cargo.toml updater/
RUN mkdir backend/src updater/src \
    && echo "fn main() {}" > backend/src/main.rs \
    && echo "fn main() {}" > updater/src/main.rs
RUN cargo build --release --locked -p backend || true
RUN rm -rf backend/src

# Copy real source code and migrations
COPY backend/src backend/src
COPY backend/migrations backend/migrations
COPY backend/assets backend/assets
RUN touch backend/src/main.rs
RUN cargo build --release --locked -p backend

# Runtime stage
FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    libssl3 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# pg_dump for the automatic backups — its major version must match the db image (postgres:16)
RUN install -d /usr/share/postgresql-common/pgdg \
    && curl -fsSL -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc https://www.postgresql.org/media/keys/ACCC4CF8.asc \
    && echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt bookworm-pgdg main" > /etc/apt/sources.list.d/pgdg.list \
    && apt-get update && apt-get install -y --no-install-recommends postgresql-client-16 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY --from=builder /usr/src/rustcraft/target/release/backend /app/backend
COPY --from=builder /usr/src/rustcraft/backend/migrations /app/migrations
COPY backend/entrypoint.sh /app/entrypoint.sh

# Unprivileged account the backend runs as (entrypoint.sh drops root after fixing the uploads volume)
RUN groupadd --system --gid 10001 shop \
    && useradd --system --uid 10001 --gid shop --home-dir /app --shell /usr/sbin/nologin shop \
    && mkdir -p /app/uploads && chown shop:shop /app/uploads \
    && chmod 0755 /app/entrypoint.sh

ENV PORT=8000
ENV RUST_LOG=info

EXPOSE 8000

ENTRYPOINT ["/app/entrypoint.sh"]
