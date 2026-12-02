FROM mcr.microsoft.com/devcontainers/rust:1-bookworm

RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends \
        openssl libssl-dev pkg-config \
        git sed curl wget ca-certificates \
        sd mkcert brotli minicom \
        build-essential clang libclang-dev cmake ninja-build \
        python3 python3-pip python3-venv \
        libusb-1.0-0-dev libudev-dev \
        flex bison gperf ccache dfu-util \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# dev.rs expects the toolchains under ~/.rustup (the user may be vscode or root)
RUN ln -s /usr/local/rustup /home/vscode/.rustup && ln -s /usr/local/rustup /root/.rustup

# System-wide so it applies to both root and vscode users
RUN git config --system --add safe.directory /workspaces/retro-clock

USER vscode

# Host toolchain for sim, webui and dev.rs (webui requires nightly)
RUN rustup toolchain install nightly --profile minimal -c rustfmt -c clippy \
    && rustup default nightly \
    && rustup target add wasm32-unknown-unknown

RUN curl -L --proto '=https' --tlsv1.2 -sSf \
        https://raw.githubusercontent.com/cargo-bins/cargo-binstall/main/install-from-binstall-release.sh | bash \
    && cargo binstall -y rust-script zellij leptosfmt espflash ldproxy espup eza

# Compiled from source: the prebuilt trunk binary requires a newer glibc than this image has
RUN cargo install --locked trunk --version 0.21.14

# ESP32-S3 (xtensa) toolchain, as described in retro-clock-esp/README.md.
# Provides the "esp" toolchain selected by retro-clock-esp/rust-toolchain.toml.
RUN espup install -v 1.84.0 -c 13.2.0_20230928 -f /home/vscode/export-esp.sh

# dev.rs calls exa, which is unmaintained; eza is a drop-in replacement
RUN ln -s /usr/local/cargo/bin/eza /usr/local/cargo/bin/exa
