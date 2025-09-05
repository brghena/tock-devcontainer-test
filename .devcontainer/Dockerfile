# Base image Ubuntu 24.04
FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# Install basic toolchain
RUN apt-get update && apt-get install -y gcc-arm-none-eabi gcc-riscv64-unknown-elf openocd

# Install QEMU
RUN apt-get install -y qemu-system-x86

# Install Graphics??
RUN apt-get install -y x11-apps

# Switch to "vscode" user
USER vscode

# Change to home directory
WORKDIR /home/vscode

# Clone Tock repo
RUN git clone https://github.com/tock/tock
