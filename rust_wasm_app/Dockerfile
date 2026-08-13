# Declare the automatic build platform variable
ARG BUILDPLATFORM

# Force the compiler stage to use your host's native Linux architecture
FROM --platform=$BUILDPLATFORM rust:1.82 AS builder

# Set up toolchain and compile
RUN rustup target add wasm32-wasip1
WORKDIR /app
COPY main.rs .
RUN rustc --target wasm32-wasip1 main.rs -o my-wasm-app.wasm

# The final empty runtime layer
FROM scratch
COPY --from=builder /app/my-wasm-app.wasm /my_app.wasm
ENTRYPOINT [ "/my_app.wasm" ]

