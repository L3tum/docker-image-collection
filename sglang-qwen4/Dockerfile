# SGLang with Qwen4 day-0 support + fastsafetensors — a mirror of the stock
# sglang image setup pointed at lmsysorg's official "qwen4" build tag.
#
# lmsysorg/sglang:qwen4 is lmsysorg's own build of SGLang with the Qwen4
# day-0 support commit (the "qwen4" branch of sgl-project/sglang, PR
# #55182 — still open, so no release tag contains the commit). SGLang
# inside is installed editable from /sgl-workspace/sglang, the same layout
# as the release images. Its org.opencontainers.image.revision label
# (6df5d32) is lmsysorg's internal build identifier and does not resolve
# in sgl-project/sglang; verified 2026-12-04 that the in-image source tree
# is byte-identical to the qwen4 branch head b69214f3 on GitHub.
#
# Use this image to serve Qwen4 with stock SGLang, WITHOUT BasinKV —
# sglang-qwen4-basinkv/ is the BasinKV variant on the same base,
# sglang-basinkv/ is the self-contained source build of the same
# content, and sglang/ is the plain stock-release image (pre-Qwen4
# build, no BasinKV).

ARG SGLANG_VERSION=qwen4@sha256:a574b8c4d271459718a64f9dacd5ba373fcd4e75ee99770abeab4203557eccbd
FROM lmsysorg/sglang:${SGLANG_VERSION}

# Extra dependency for the custom image
RUN pip install --no-cache-dir fastsafetensors==0.4.0
