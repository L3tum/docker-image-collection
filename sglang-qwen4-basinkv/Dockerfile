# SGLang (Qwen4 day-0 support) + BasinKV (sparse KV offloading) +
# fastsafetensors, on top of lmsysorg's official "qwen4" SGLang build.
#
# Same base as sglang-qwen4/ (lmsysorg/sglang:qwen4 — SGLang with the
# Qwen4 day-0 support commit, PR sgl-project/sglang#55182, installed
# editable from /sgl-workspace/sglang), plus BasinKV at a pinned commit
# wired into the in-image SGLang checkout by BasinKV's apply_wiring.py.
# Because SGLang is already installed editable from that checkout, the
# wiring patches the very code that gets imported — no second SGLang
# checkout needed.
#
# The wiring is exact-anchor patching that fails the build loudly if its
# anchor code is missing, so a stale wiring never ships silently. It was
# verified 2026-12-04 against the actual source tree inside
# lmsysorg/sglang:qwen4 (byte-identical to the qwen4 branch head
# b69214f3 on GitHub): apply_wiring.py applies cleanly.
#
# Enable at server startup with:
#   --enable-oasiskv --attention-backend oasiskv \
#   --disable-radix-cache --page-size 16

ARG SGLANG_VERSION=qwen4@sha256:a574b8c4d271459718a64f9dacd5ba373fcd4e75ee99770abeab4203557eccbd
ARG BASINKV_SHA=969cc6be3157846f7784e06975ce58b487b8e935
FROM lmsysorg/sglang:${SGLANG_VERSION}

# Extra dependency for the custom image
RUN pip install --no-cache-dir fastsafetensors==0.4.0

# BasinKV at the pinned commit (pure Python; its torch/numpy dependencies
# are already satisfied by the base image's SGLang install).
RUN git clone --quiet https://github.com/zellige-ai/basinkv.git /opt/basinkv \
    && git -C /opt/basinkv checkout --quiet ${BASINKV_SHA} \
    && pip install --no-cache-dir -e /opt/basinkv

# Wire BasinKV into the SGLang checkout the base image installed editable
# from (/sgl-workspace/sglang).
RUN python3 /opt/basinkv/integrations/sglang/apply_wiring.py /sgl-workspace/sglang /opt/basinkv/integrations/sglang
