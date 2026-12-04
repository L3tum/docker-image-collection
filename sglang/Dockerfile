# Plain SGLang (stock release image) + fastsafetensors — no BasinKV.
#
# The original image in this repo, kept alive alongside the Qwen4/BasinKV
# variants on this branch:
#   sglang-qwen4/          — lmsysorg's official "qwen4" tag + fastsafetensors
#   sglang-qwen4-basinkv/  — lmsysorg's official "qwen4" tag + BasinKV
#   sglang-basinkv/        — SGLang + BasinKV built from source on a plain
#                            CUDA base
#
# SGLANG_VERSION is the lmsysorg/sglang release image tag to use as the
# base (set from .forgejo/workflows/sglang.yaml via BUILD_ARGS_JSON); the
# default is digest-pinned so a local `docker build` without args stays
# reproducible.

ARG SGLANG_VERSION=v1.0.0-runtime@sha256:3770a68e212566200004d4f526fc1d518762a59f281e83817b8e1220a61ebec0
FROM lmsysorg/sglang:${SGLANG_VERSION}

# Extra dependency for the custom image
RUN pip install --no-cache-dir fastsafetensors==0.4.0
