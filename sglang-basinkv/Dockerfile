# BasinKV (sparse KV offloading) + SGLang on a plain CUDA base image.
#
# Replaces the previous image, which layered on top of
# lmsysorg/sglang:v0.5.x-runtime (preinstalling SGLang at the release
# commit, which forced an uninstall + source reinstall to get the commit
# BasinKV's wiring requires). Instead this starts from the plain base
# image that the official lmsysorg/sglang image itself is built from
# (nvidia/cuda:13.0.3-cudnn-devel-ubuntu24.04 — the "-cudnn-devel"
# variant because FlashInfer JIT-compiles kernels at server startup) and
# installs SGLang + BasinKV from source at pinned revisions.
#
# SGLANG_VERSION is a git revision of sgl-project/sglang (a tag like
# v0.5.23 or a commit SHA), set from
# .forgejo/workflows/sglang-basinkv.yaml (BUILD_ARGS_JSON). The default is
# the head of PR sgl-project/sglang#55182 ("Qwen4 day-0 support"), which
# adds support for Qwen4-35B-A3B. Note: BasinKV's docs validate its SGLang
# wiring against a3f0bff5 (main, 2026-11-25), not this commit — the
# wiring is known to apply cleanly to the default (its exact-anchor
# patching fails the build otherwise), but is not officially validated by
# BasinKV against it.
# BasinKV itself needs no change for Qwen4: it only attaches to the
# global full-attention (QSA) layers of hybrid models; the recurrent
# (GDN) layers stay native SGLang.
#
# SGLang is installed EDITABLE from the /opt/sglang checkout because
# BasinKV's apply_wiring.py rewrites files inside python/sglang/srt in
# place (exact-anchor patching that fails the build loudly on upstream
# drift); an editable install guarantees the wired checkout is the code
# that gets imported.
#
# Building SGLang from source at recent commits requires a Rust toolchain
# and protoc: setup.py discovers PyO3 extension modules from the rust/
# Cargo workspace via `cargo metadata` (hard error without cargo) and
# builds sglang-grpc (tonic/prost) + sglang-radix-tree (links libtorch;
# torch comes from the pyproject's [build-system] requires into pip's
# build env). Same install as SGLang's official Dockerfile.
ARG SGLANG_VERSION=b69214f35e86050e9e7663fefb0836c2b630b323
ARG BASINKV_SHA=969cc6be3157846f7784e06975ce58b487b8e935

FROM nvidia/cuda:13.5.1-cudnn-devel-ubuntu24.04@sha256:4911635169eb95f61de7336c29d8cef4990505b423491c45c0a6c3518d8c37ef

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        python3 python3-pip python3-dev git build-essential curl \
        libprotobuf-dev protobuf-compiler protobuf-compiler-grpc \
        cmake nasm \
    && rm -rf /var/lib/apt/lists/*
#
# python3-dev provides /usr/include/python3.12/Python.h, which torch-sys
# (tch) needs to compile libtch/torch_python.cpp when building the
# sglang-radix-tree extension against the system Python.
#
# cmake is required by turbojpeg-sys, which builds libjpeg-turbo from
# source as part of SGLang's Rust extension build (build script fails
# outright without it). nasm enables libjpeg-turbo's SIMD extensions;
# without it the build succeeds with a "Performance will suffer" warning.

# Rust toolchain for SGLang's setuptools-rust extension modules
# (sglang-grpc, sglang-mm, sglang-radix-tree); requires >= 1.85
# (edition 2024).
ENV PATH="/root/.cargo/bin:${PATH}"
RUN curl --proto '=https' --tlsv1.2 --retry 3 --retry-delay 2 -sSf https://sh.rustup.rs \
        | sh -s -- -y --no-modify-path --profile minimal \
    && rustc --version && cargo --version

# SGLang at ${SGLANG_VERSION}: editable install from the source checkout;
# dependencies are resolved from python/pyproject.toml (same set as the
# PyPI wheel of the matching release). The Rust extensions are built as
# part of this install (cargo + protoc installed above; torch is pulled
# into pip's build env by the pyproject's build-system requires).
RUN git clone --quiet https://github.com/sgl-project/sglang.git /opt/sglang \
    && git -C /opt/sglang checkout --quiet ${SGLANG_VERSION} \
    && pip3 install --no-cache-dir --break-system-packages -e /opt/sglang/python

# BasinKV at the pinned commit (pure Python; its torch/numpy dependencies
# are already satisfied by the SGLang install above).
RUN git clone --quiet https://github.com/zellige-ai/basinkv.git /opt/basinkv \
    && git -C /opt/basinkv checkout --quiet ${BASINKV_SHA} \
    && pip3 install --no-cache-dir --break-system-packages -e /opt/basinkv

# Wire BasinKV into the SGLang source tree (exact-anchor edits; fails the
# build if its anchor code is missing, so a stale wiring never ships
# silently).
RUN python3 /opt/basinkv/integrations/sglang/apply_wiring.py /opt/sglang /opt/basinkv/integrations/sglang

# Extra dependency for the custom image
RUN pip3 install --no-cache-dir --break-system-packages fastsafetensors==0.4.0

# Enable at server startup with:
#   --enable-oasiskv --attention-backend oasiskv \
#   --disable-radix-cache --page-size 16
#
# Sibling variants (same branch):
#   sglang/                — stock lmsysorg/sglang release tag + fastsafetensors
#                            (no BasinKV, not the Qwen4-specific build)
#   sglang-qwen4/          — lmsysorg's official qwen4 SGLang tag + fastsafetensors, no BasinKV
#   sglang-qwen4-basinkv/  — lmsysorg's official qwen4 SGLang tag + BasinKV wired into the
#                           in-image checkout (same content, official base instead of this
#                           self-contained source build)
