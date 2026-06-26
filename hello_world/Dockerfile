# Stage 1: Build the binary using official Rust image
FROM rust:1.85-slim AS builder

WORKDIR /usr/src/app

# Pre-compile dummy to cache dependencies
COPY Cargo.toml Cargo.lock ./
RUN mkdir src && echo "fn main() {}" > src/main.rs
RUN cargo build --release
RUN rm -rf src

# Copy actual source files and build
COPY src ./src
RUN touch src/main.rs
RUN cargo build --release

# Build debug target for local development/debugging
RUN cargo build

# Stage 2: Runtime image for execution (standard release)
FROM debian:bookworm-slim AS runtime
WORKDIR /app
COPY --from=builder /usr/src/app/target/release/hello_world .
CMD ["./hello_world"]

# Stage 3: Runtime image for debugging (with gdbserver)
FROM debian:bookworm-slim AS runtime-debug
RUN apt-get update && apt-get install -y gdbserver && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=builder /usr/src/app/target/debug/hello_world .
EXPOSE 9002
CMD ["gdbserver", "0.0.0.0:9002", "./hello_world"]
