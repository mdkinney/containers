# Copyright (c) 2023-2025 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
# Copyright (c) 2025 Yuki Kurosawa. All rights reserved.
# SPDX-License-Identifier: BSD-2-Clause-Patent

# Build ubuntu24-based container images for use when building EDK2:
# - build.  This image has the basic set of tools required to build EDK2.  It's
# appropriate for use in CI pipelines and other automation.
# - dev.  This image is the build image, plus a few developer-friendly
# additions.  It adds more packages and sets an entrypoint to run as the
# development user.


# Build Image
# This image is intended for jobs that compile the source code and as a general
# purpose image. It contains the toolchains for all supported architectures, and
# all build dependencies.
FROM ubuntu:24.04 AS build

ENV GCC_MAJOR_VERSION=13

# Install and update the package list
RUN \
    --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    userdel -r ubuntu && \
    dpkg --add-architecture i386 && \
    apt-get update && \
    apt-get install --yes --no-install-recommends \
        software-properties-common apt-utils wget gnupg ca-certificates && \
    add-apt-repository --yes --no-update ppa:deadsnakes/ppa && \
    add-apt-repository --yes --no-update ppa:ubuntu-toolchain-r/test && \
    wget -qO /usr/share/keyrings/apt.llvm.org.asc https://apt.llvm.org/llvm-snapshot.gpg.key && \
    if [ "$(gpg --batch --show-keys --with-colons /usr/share/keyrings/apt.llvm.org.asc | \
        awk -F: '$1 == "fpr" { print $10; exit }')" != "6084F3CF814B57C1CF12EFD515CF4D18AF4F7421" ]; then \
        echo "Unexpected LLVM repository signing key" >&2; exit 1; \
    fi && \
    printf '%s\n' \
        'deb [signed-by=/usr/share/keyrings/apt.llvm.org.asc] https://apt.llvm.org/noble/ llvm-toolchain-noble-22 main' \
        'deb [signed-by=/usr/share/keyrings/apt.llvm.org.asc] https://apt.llvm.org/noble/ llvm-toolchain-noble-23 main' \
        > /etc/apt/sources.list.d/llvm.list && \
    apt-get update && \
    apt-get install --yes \
        clang-22 clangd-22 lld-22 \
        clang-23 clangd-23 lld-23 lldb-23 && \
    apt-get install --yes --no-install-recommends \
        cryptsetup \
        apt-transport-https \
        sudo \
        build-essential \
        uuid-dev \
        git \
        lcov \
        nasm \
        acpica-tools \
        virtualenv \
        device-tree-compiler \
        mono-devel \
        locales \
        python3.12 python3-pip python3-venv python3-dev virtualenv \
        python3.13 python3.13-dev python3.13-venv \
        python3.14 python3.14-dev python3.14-venv \
        python3.15 python3.15-dev python3.15-venv \
        g++-${GCC_MAJOR_VERSION} gcc-${GCC_MAJOR_VERSION} \
        g++-${GCC_MAJOR_VERSION}-x86-64-linux-gnux32 gcc-${GCC_MAJOR_VERSION}-x86-64-linux-gnux32 \
        gcc-${GCC_MAJOR_VERSION}-multilib g++-${GCC_MAJOR_VERSION}-multilib \
        libx11-dev libx11-6 libxext6 libxext-dev \
        libc6-i386 libc6-dev-i386 libxext6:i386 libxext-dev:i386 linux-libc-dev:i386 \
        g++-${GCC_MAJOR_VERSION}-aarch64-linux-gnu gcc-${GCC_MAJOR_VERSION}-aarch64-linux-gnu \
        g++-${GCC_MAJOR_VERSION}-riscv64-linux-gnu gcc-${GCC_MAJOR_VERSION}-riscv64-linux-gnu \
        g++-${GCC_MAJOR_VERSION}-loongarch64-linux-gnu gcc-${GCC_MAJOR_VERSION}-loongarch64-linux-gnu \
        gcc-14 g++-14 gcc-14-multilib g++-14-multilib \
        gcc-14-x86-64-linux-gnux32 g++-14-x86-64-linux-gnux32 \
        gcc-14-aarch64-linux-gnu g++-14-aarch64-linux-gnu \
        gcc-14-riscv64-linux-gnu g++-14-riscv64-linux-gnu \
        gcc-14-loongarch64-linux-gnu g++-14-loongarch64-linux-gnu \
        gcc-15 g++-15 gcc-15-multilib g++-15-multilib \
        clang-20 clang-tools-20 clangd-20 lld-20 llvm-20 llvm-20-dev libclang-rt-20-dev \
        clang-22 clang-tools-22 clangd-22 lld-22 llvm-22 llvm-22-dev libclang-rt-22-dev \
        clang-23 clang-tools-23 clangd-23 lld-23 llvm-23 llvm-23-dev libclang-rt-23-dev && \
    rm -rf /var/lib/apt/lists/*

RUN \
    update-alternatives \
      --install /usr/bin/python python /usr/bin/python3.12 1 && \
    for version in 13 14 15; do \
      if [ "$version" = "$GCC_MAJOR_VERSION" ]; then priority=100; else priority=50; fi; \
      update-alternatives \
        --install /usr/bin/gcc gcc /usr/bin/gcc-${version} ${priority} \
        --slave /usr/bin/g++ g++ /usr/bin/g++-${version} \
        --slave /usr/bin/cpp gcc-cpp /usr/bin/cpp-${version} \
        --slave /usr/bin/gcc-ar gcc-ar /usr/bin/gcc-ar-${version} \
        --slave /usr/bin/gcc-nm gcc-nm /usr/bin/gcc-nm-${version} \
        --slave /usr/bin/gcc-ranlib gcc-ranlib /usr/bin/gcc-ranlib-${version} \
        --slave /usr/bin/gcov gcov /usr/bin/gcov-${version} || exit 1; \
    done && \
    for target in x86_64-linux-gnux32 aarch64-linux-gnu riscv64-linux-gnu loongarch64-linux-gnu; do \
      for version in 13 14; do \
        if [ "$version" = "$GCC_MAJOR_VERSION" ]; then priority=100; else priority=50; fi; \
        update-alternatives \
          --install /usr/bin/${target}-gcc ${target}-gcc /usr/bin/${target}-gcc-${version} ${priority} \
          --slave /usr/bin/${target}-g++ ${target}-g++ /usr/bin/${target}-g++-${version} \
          --slave /usr/bin/${target}-gcc-ar ${target}-gcc-ar /usr/bin/${target}-gcc-ar-${version} \
          --slave /usr/bin/${target}-gcc-nm ${target}-gcc-nm /usr/bin/${target}-gcc-nm-${version} \
          --slave /usr/bin/${target}-gcc-ranlib ${target}-gcc-ranlib /usr/bin/${target}-gcc-ranlib-${version} || exit 1; \
      done; \
    done

# Add clang/llvm to PATH
ENV PATH=/usr/lib/llvm-22/bin:$PATH

# Set toolchains prefix
ENV GCC_AARCH64_PREFIX=/usr/bin/aarch64-linux-gnu-
ENV GCC_RISCV64_PREFIX=/usr/bin/riscv64-linux-gnu-
ENV GCC_LOONGARCH64_PREFIX=/usr/bin/loongarch64-linux-gnu-
ENV GCCNOLTO_AARCH64_PREFIX=/usr/bin/aarch64-linux-gnu-
ENV GCCNOLTO_RISCV64_PREFIX=/usr/bin/riscv64-linux-gnu-
ENV GCCNOLTO_LOONGARCH64_PREFIX=/usr/bin/loongarch64-linux-gnu-

# Set the locale
RUN sed -i '/en_US.UTF-8/s/^# //g' /etc/locale.gen && \
    locale-gen
ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US:en
ENV LC_ALL=en_US.UTF-8

# Test Image
# This image is intended for jobs that run tests (and possibly also build)
# firmware images. It is based on the build image and adds Qemu for the
# architectures under test.

#Building qemu from source:
FROM build AS test
ARG QEMU_URL="https://download.qemu.org/qemu-9.1.1.tar.xz"
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install --yes --no-install-recommends \
        autoconf \
        automake \
        autotools-dev \
        build-essential \
        gcc \
        libpixman-1-dev \
        libglib2.0-dev \
        libsdl2-dev \
        ninja-build \
        bc \
        tar && \
    mkdir -p qemu-build && cd qemu-build && \
    wget  "${QEMU_URL}" && \
    tar -xf qemu-9.1.1.tar.xz --strip-components=1 && \
    ./configure --target-list=x86_64-softmmu,aarch64-softmmu,riscv64-linux-user,riscv64-softmmu,loongarch64-linux-user,loongarch64-softmmu && \
    make install -j $(nproc) && \
    cd .. && \
    rm -rf qemu-build && \
    apt remove --yes --purge \
        ninja-build

#####################################################################
# Dev Image
#
FROM test AS dev

# Install convenience tools.  Things we like having around, but aren't
# required.
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && \
    apt-get install --yes --no-install-recommends \
        bear \
        clang \
        less \
        lld \
        llvm \
        nano \
        vim \
        cmake

# Setup the entry point
COPY ubuntu24_dev_entrypoint.sh /usr/libexec/entrypoint
ENTRYPOINT ["/usr/libexec/entrypoint"]
