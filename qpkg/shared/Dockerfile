# ComfyUI for QNAP Container Station with an NVIDIA GPU.
#
# The base is python slim rather than nvidia/cuda. The pip torch wheels already
# ship a complete CUDA runtime (site-packages/nvidia alone measured 2.7 GB), so
# stacking an nvidia/cuda base on top gives you two copies and 2 to 3 GB of
# waste. The driver side libcuda.so.1 is injected at runtime by nvidia-runtime.
FROM python:3.12-slim-bookworm

# Every ARG is declared right before the first step that needs it. A declared ARG
# is part of the environment of each RUN below it, so a new COMFY_REF at the top
# of the file used to invalidate the apt and torch layers and download several
# GB again on every upgrade.

# pip's default socket timeout is 15 seconds and the pip bundled with Python
# 3.12 cannot resume a download. A single CDN stall that long in the middle of
# a wheel used to fail the whole first start, even on a fast line. Allow longer
# stalls and let pip resume a broken download instead of giving up.
ENV DEBIAN_FRONTEND=noninteractive \
    PIP_NO_CACHE_DIR=1 \
    PIP_DEFAULT_TIMEOUT=60 \
    PIP_RETRIES=10 \
    PIP_RESUME_RETRIES=10 \
    PYTHONUNBUFFERED=1 \
    PATH=/opt/venv/bin:$PATH

# libgl1 and libglib2.0-0 are runtime dependencies of opencv and Pillow.
# libgomp1 provides the OpenMP runtime that scipy and spandrel need.
RUN apt-get update && apt-get install -y --no-install-recommends \
        git ca-certificates curl tini \
        libgl1 libglib2.0-0 libgomp1 \
    && rm -rf /var/lib/apt/lists/*

# pip 25.1 added resumable downloads; the venv starts with 25.0.1.
RUN python -m venv /opt/venv \
    && pip install --no-cache-dir "pip==25.3"

# All three have to be pinned together. Pinning only torch lets pip resolve an
# incompatible torchaudio, which fails at import with
#   undefined symbol: torch_library_impl
# That error does not surface during pip install. It surfaces much later, when
# ComfyUI imports comfy.ldm.lightricks.vae.audio_vae.
#
# The torch wheel index has to match the driver shipped by the NVIDIA_GPU_DRV
# package. Read the CUDA version out of nvidia-smi and pick wheels no newer
# than that. There is a table in the README.
ARG TORCH_INDEX=https://download.pytorch.org/whl/cu128
ARG TORCH_VERSION=2.9.1+cu128
ARG TORCHVISION_VERSION=0.24.1+cu128
ARG TORCHAUDIO_VERSION=2.9.1+cu128
RUN pip install --no-cache-dir --index-url "${TORCH_INDEX}" \
        "torch==${TORCH_VERSION}" \
        "torchvision==${TORCHVISION_VERSION}" \
        "torchaudio==${TORCHAUDIO_VERSION}"

# Only requirements.txt is baked in. The source tree itself is a bind mount so
# that upgrading ComfyUI does not mean rebuilding this image.
ARG COMFY_REF=v0.50.0
ADD https://raw.githubusercontent.com/comfyanonymous/ComfyUI/${COMFY_REF}/requirements.txt /tmp/requirements.txt

# Strip the torch trio, otherwise pip reinstalls them from the default index and
# silently replaces the pinned CUDA builds above.
# Keep comfy-aimdo and comfy-kitchen. They are genuine upstream dependencies,
# not optional extras: comfy-aimdo implements DynamicVRAM, which is what lets a
# model larger than your VRAM run at all.
RUN grep -vE '^(torch|torchvision|torchaudio)([=<>!~[]|$)' /tmp/requirements.txt > /tmp/req-notorch.txt \
    && pip install --no-cache-dir -r /tmp/req-notorch.txt \
    && python -c "import comfy_aimdo.control, comfy_kitchen; print('aimdo/kitchen import OK')"

# CPUs without AVX2 (some low-power parts stop at sse4_2) cannot execute the
# kornia_rs wheels from 0.1.13 to 0.1.15. The failure is
#   Fatal Python error: Illegal instruction
# reported against comfy_extras/nodes_post_processing.py, which merely imports
# kornia, and pip gives no hint at all. kornia_rs 0.2.0 runs on those CPUs
# again, and kornia 0.9.0 requires it, so pinning kornia_rs 0.1.10 on its own
# now breaks the import instead. Only a resolved 0.1.11 to 0.1.x is replaced,
# together with the last kornia that accepts 0.1.10.
# /proc/cpuinfo inside a container reflects the host CPU, so this check is
# accurate at build time. Downgrading on an AVX2 machine would be harmless but
# pointless, hence the conditional.
RUN if grep -qw avx2 /proc/cpuinfo; then \
        echo "CPU has AVX2, keeping resolved kornia_rs"; \
    elif python -c "import sys, importlib.metadata as m; v = tuple(int(x) for x in m.version('kornia_rs').split('.')[:3]); sys.exit(0 if (0, 1, 11) <= v < (0, 2, 0) else 1)"; then \
        echo "CPU lacks AVX2 and kornia_rs is in the 0.1.11 to 0.1.x range, pinning the last known-good pair"; \
        pip install --no-cache-dir "kornia==0.8.3" "kornia_rs==0.1.10"; \
    else \
        echo "CPU lacks AVX2, resolved kornia_rs is outside the 0.1.11 to 0.1.x range, keeping it"; \
    fi \
    && python -c "import kornia, kornia_rs; print('kornia', kornia.__version__, 'with kornia_rs', kornia_rs.__version__, 'OK')"

# ComfyUI-Manager installs node dependencies with uv by default and fails
# outright when uv is missing, so ship it rather than have everyone switch
# Manager to pip. It comes this late so that adding it did not invalidate the
# cached torch layers of existing installs.
RUN pip install --no-cache-dir "uv==0.13.1" && uv --version

# torch.compile, which some workflows enable through the TorchCompileModel
# node, generates kernels at run time with Triton, and Triton builds a small C
# launcher with whatever C compiler it finds. The slim base has none, so
# torch.compile fails there. Like uv this is a separate late layer, so adding
# it keeps the cached torch layers of existing installs.
RUN apt-get update && apt-get install -y --no-install-recommends gcc libc6-dev \
    && rm -rf /var/lib/apt/lists/* \
    && gcc --version | head -1

# Versions that custom node requirements must never move. A requirements.txt
# that says plain "torch" is satisfied by the pinned CUDA build, but one that
# asks for a newer torch would otherwise pull a CUDA 13 wheel from PyPI and
# break every node on a CUDA 12 driver. The entrypoint passes this file as a
# constraint, so such a node fails to install instead.
# ComfyUI's own requirement ranges are added, so a node cannot shadow, say,
# tokenizers with a release ComfyUI no longer accepts.
# image-packages.txt lets the entrypoint notice that the image changed.
RUN pip freeze > /opt/image-packages.txt \
    && grep -iE '^(torch|torchvision|torchaudio|comfy[-_]kitchen|comfy[-_]aimdo|kornia|kornia[-_]rs)==' /opt/image-packages.txt > /opt/constraints.txt \
    && grep -E '^[A-Za-z0-9]' /tmp/req-notorch.txt >> /opt/constraints.txt \
    && cat /opt/constraints.txt

# Dependencies for custom nodes live in the pip-extra bind mount, see the
# entrypoint. Set here rather than in the entrypoint so that docker exec and
# ComfyUI-Manager see the same path.
ENV PYTHONPATH=/opt/pip-extra/prefix/lib/python3.12/site-packages:/opt/pip-extra

COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

WORKDIR /opt/ComfyUI
ENTRYPOINT ["/usr/bin/tini", "--", "/usr/local/bin/entrypoint.sh"]
