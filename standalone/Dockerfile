# syntax=docker/dockerfile:1
#
# Standalone ComfyUI image for QNAP Container Station's "Create Application".
#
# This file is deliberately self contained: it copies nothing from the build
# context, so it can be built straight from a URL with no files on the NAS.
#
# Differences from the QPKG variant one directory over:
#   - ComfyUI's source is baked into the image rather than bind mounted, because
#     there is no install hook to fetch it. Upgrading means rebuilding.
#   - The entrypoint seeds a default extra_model_paths.yaml into /config on
#     first run, because bind mounting a file that does not exist yet makes
#     Docker create a directory in its place and the container then fails.
FROM python:3.12-slim-bookworm

# Every ARG is declared right before the first step that needs it. A declared ARG
# is part of the environment of each RUN below it, so a new COMFY_REF at the top
# of the file used to invalidate the apt and torch layers and download several
# GB again on every upgrade.

# pip's default socket timeout is 15 seconds and the pip bundled with Python
# 3.12 cannot resume a download. A single CDN stall that long in the middle of
# a wheel used to fail the whole build, even on a fast line. Allow longer
# stalls and let pip resume a broken download instead of giving up.
ENV DEBIAN_FRONTEND=noninteractive \
    PIP_NO_CACHE_DIR=1 \
    PIP_DEFAULT_TIMEOUT=60 \
    PIP_RETRIES=10 \
    PIP_RESUME_RETRIES=10 \
    PYTHONUNBUFFERED=1 \
    PATH=/opt/venv/bin:$PATH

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
# and not during pip install.
#
# These must match the CUDA version your NVIDIA driver reports. Check with
# nvidia-smi and see the table in the project README.
ARG TORCH_INDEX=https://download.pytorch.org/whl/cu128
ARG TORCH_VERSION=2.9.1+cu128
ARG TORCHVISION_VERSION=0.24.1+cu128
ARG TORCHAUDIO_VERSION=2.9.1+cu128
RUN pip install --no-cache-dir --index-url "${TORCH_INDEX}" \
        "torch==${TORCH_VERSION}" \
        "torchvision==${TORCHVISION_VERSION}" \
        "torchaudio==${TORCHAUDIO_VERSION}"

# ComfyUI source goes into the image here.
ARG COMFY_REF=v0.50.0
RUN curl -fsSL "https://codeload.github.com/comfyanonymous/ComfyUI/tar.gz/refs/tags/${COMFY_REF}" \
        -o /tmp/comfyui.tar.gz \
    && mkdir -p /opt/ComfyUI \
    && tar -xzf /tmp/comfyui.tar.gz --strip-components=1 -C /opt/ComfyUI \
    && rm -f /tmp/comfyui.tar.gz \
    && mkdir -p /opt/defaults/custom_nodes \
    && cp /opt/ComfyUI/custom_nodes/* /opt/defaults/custom_nodes/ 2>/dev/null || true

# Strip the torch trio so pip does not reinstall them from the default index and
# silently replace the pinned CUDA builds. Keep comfy-aimdo and comfy-kitchen:
# they are genuine upstream dependencies and comfy-aimdo implements DynamicVRAM,
# which is what lets a model larger than your VRAM run at all.
RUN grep -vE '^(torch|torchvision|torchaudio)([=<>!~[]|$)' /opt/ComfyUI/requirements.txt > /tmp/req.txt \
    && pip install --no-cache-dir -r /tmp/req.txt \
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
# accurate at build time, and the build always runs on your own NAS.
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
    && grep -E '^[A-Za-z0-9]' /tmp/req.txt >> /opt/constraints.txt \
    && cat /opt/constraints.txt

# Dependencies for custom nodes live in the pip-extra bind mount, see the
# entrypoint. Set here rather than in the entrypoint so that docker exec and
# ComfyUI-Manager see the same path.
ENV PYTHONPATH=/opt/pip-extra/prefix/lib/python3.12/site-packages:/opt/pip-extra

COPY <<'YAML' /opt/defaults/extra_model_paths.yaml
# Extra model search paths. Edit the copy in your /config directory, not this
# one, and restart the container.
#
# Container mount points:
#   /models/public  read only, your shared model folder
#   /models/local   writable, for models you download from inside
#
# Four behaviours of folder_paths.py that are not documented and will silently
# change which weights load:
#
# 1. diffusion_models already searches both models/diffusion_models and
#    models/unet by default.
# 2. text_encoders is bound to both models/text_encoders and models/clip, and
#    map_legacy maps the "clip" key onto "text_encoders", so the two keys below
#    merge into one namespace.
# 3. get_full_path returns the first hit with no warning and the dropdown
#    deduplicates by filename, so a name collision between two roots is
#    invisible. clip_l.safetensors under both clip/ and text_encoders/ at
#    different sizes is the usual real case.
# 4. is_default: true makes the loader insert(0, ...) for every path, so a
#    multi-line block is searched in REVERSE and the last line wins. The blocks
#    below are written back to front on purpose.

shared_models:
    base_path: /models/public/
    is_default: true
    # Reversed. Effective order is diffusion_models/ then unet/.
    diffusion_models: |
        unet/
        diffusion_models/
    # Reversed. Effective order is text_encoders/ then clip/.
    text_encoders: |
        clip/
        text_encoders/
    vae: vae/
    loras: loras/
    controlnet: controlnet/
    clip_vision: clip_vision/
    embeddings: embeddings/
    upscale_models: upscale_models/
    checkpoints: checkpoints/
    style_models: style_models/
    model_patches: model_patches/
    configs: configs/

local_models:
    base_path: /models/local/
    diffusion_models: diffusion_models/
    text_encoders: text_encoders/
    vae: vae/
    loras: loras/
    unet_gguf: unet/
    clip_gguf: clip/
    checkpoints: checkpoints/
YAML

COPY <<'SCRIPT' /usr/local/bin/entrypoint.sh
#!/bin/sh
# Fail loudly at startup rather than quietly degrading to CPU and running all
# night at one hundredth of the speed.
set -e

CONFIG_DIR="${CONFIG_DIR:-/config}"
MODEL_PATHS="$CONFIG_DIR/extra_model_paths.yaml"

mkdir -p "$CONFIG_DIR"

# Seed the config on first run. A bind mounted file that does not exist on the
# host makes Docker create a directory in its place, so the config lives in a
# mounted directory instead and is copied in here.
if [ ! -f "$MODEL_PATHS" ]; then
    cp /opt/defaults/extra_model_paths.yaml "$MODEL_PATHS"
    echo "[entrypoint] wrote a default $MODEL_PATHS, edit it on the NAS and restart"
fi

# The custom_nodes bind mount shadows the examples shipped with ComfyUI, so put
# them back the first time.
if [ -d /opt/ComfyUI/custom_nodes ] && [ -z "$(ls -A /opt/ComfyUI/custom_nodes 2>/dev/null)" ]; then
    cp /opt/defaults/custom_nodes/* /opt/ComfyUI/custom_nodes/ 2>/dev/null || true
fi

# Dependencies for custom nodes go here, so that adding one small package does
# not mean rebuilding the image. Packages ComfyUI-Manager installs land in the
# container itself and are gone whenever the container is recreated, for
# example by an image rebuild. With COMFY_NODE_REQUIREMENTS=install, every
# custom_nodes/*/requirements.txt is installed under pip-extra instead, where it
# survives. It runs again only when one of those files or the image changes.
# --prefix rather than --target, because --target ignores what the image already
# has and would install a second copy of torch.
# The image puts $PIP_EXTRA/prefix/lib/python3.12/site-packages and $PIP_EXTRA
# on PYTHONPATH.
PIP_EXTRA=/opt/pip-extra

if [ "${COMFY_NODE_REQUIREMENTS:-off}" = "install" ]; then
    STAMP="$PIP_EXTRA/.node-requirements.sha256"
    # Packages under prefix were resolved against the image of that day and sit
    # in front of the image on PYTHONPATH. After an upgrade a stale copy there,
    # such as a huggingface_hub older than the image's transformers accepts,
    # shadows the new one and breaks imports. When the image's packages change,
    # start over with an empty prefix and keep the old one aside. The stamp is
    # written before installing, so a retry after a failed install does not
    # push the good copy out.
    IMAGE_STAMP="$PIP_EXTRA/.image-packages.sha256"
    IMAGE_LIST=/opt/image-packages.txt
    [ -f "$IMAGE_LIST" ] || IMAGE_LIST=/opt/constraints.txt
    IMAGE_SUM=$(sha256sum < "$IMAGE_LIST" | cut -d' ' -f1)
    if [ "$IMAGE_SUM" != "$(cat "$IMAGE_STAMP" 2>/dev/null)" ]; then
        if [ -d "$PIP_EXTRA/prefix" ]; then
            echo "[entrypoint] image packages changed, reinstalling custom node requirements"
            echo "[entrypoint] the old packages are kept in pip-extra/prefix.previous, reinstall any you added by hand"
            rm -rf "$PIP_EXTRA/prefix.previous"
            mv "$PIP_EXTRA/prefix" "$PIP_EXTRA/prefix.previous"
        fi
        rm -f "$STAMP"
        echo "$IMAGE_SUM" > "$IMAGE_STAMP"
    fi
    SUM=$(for r in /opt/ComfyUI/custom_nodes/*/requirements.txt; do
              [ -f "$r" ] && echo "$r" && cat "$r"
          done | sha256sum | cut -d' ' -f1)
    if [ "$SUM" != "$(cat "$STAMP" 2>/dev/null)" ]; then
        failed=0
        for r in /opt/ComfyUI/custom_nodes/*/requirements.txt; do
            [ -f "$r" ] || continue
            node=$(basename "$(dirname "$r")")
            echo "[entrypoint] installing requirements for $node"
            # A node that asks for another torch fails here rather than
            # replacing the CUDA build; the others still get installed.
            pip install --prefix "$PIP_EXTRA/prefix" --no-warn-script-location \
                    -c /opt/constraints.txt -r "$r" \
                || { echo "[entrypoint] $node: install failed, see above" >&2; failed=1; }
        done
        # polars, which ultralytics and deepdiff pull in, defaults to a runtime
        # built for AVX2 and kills the whole process with Illegal instruction
        # on CPUs without it. polars prefers its compat runtime when present.
        if ! grep -qw avx2 /proc/cpuinfo; then
            PV=$(python -c "import importlib.metadata as m; print(m.version('polars'))" 2>/dev/null || true)
            if [ -n "$PV" ]; then
                echo "[entrypoint] CPU lacks AVX2, adding polars-runtime-compat $PV"
                pip install --prefix "$PIP_EXTRA/prefix" --no-warn-script-location \
                        "polars-runtime-compat==$PV" \
                    || { echo "[entrypoint] polars-runtime-compat: install failed" >&2; failed=1; }
            fi
        fi
        # Only remember a fully successful pass, so a failure is retried on
        # the next start.
        [ $failed -eq 0 ] && echo "$SUM" > "$STAMP"
    else
        echo "[entrypoint] custom node requirements unchanged, skipping install"
    fi
fi

# GPU preflight. If NVIDIA_DRIVER_CAPABILITIES lacks the compute capability the
# container gets a working nvidia-smi but no libcuda.so.1, and torch reports
# CUDA as unavailable without raising anything. That is the most misleading
# failure on this platform, so catch it here.
python - <<'PY' || exit 1
import sys, torch
print("[entrypoint] torch", torch.__version__, "built for CUDA", torch.version.cuda)
if not torch.cuda.is_available():
    print("[entrypoint] CUDA unavailable. Check the compose runtime and the NVIDIA_* environment variables.", file=sys.stderr)
    sys.exit(1)
cap = torch.cuda.get_device_capability(0)
print("[entrypoint] device", torch.cuda.get_device_name(0), "sm_%d%d" % cap)
if cap < (8, 9):
    print("[entrypoint] note: sm_%d%d has no native fp8, so fp8 weights are storage only and are cast for compute." % cap)
if cap < (10, 0):
    print("[entrypoint] note: sm_%d%d has no native NVFP4, so nvfp4 weights go through emulated dequantization." % cap)
PY

cd /opt/ComfyUI
echo "[entrypoint] exec main.py $*"
exec python main.py --extra-model-paths-config "$MODEL_PATHS" "$@"
SCRIPT

RUN chmod +x /usr/local/bin/entrypoint.sh

WORKDIR /opt/ComfyUI
ENTRYPOINT ["/usr/bin/tini", "--", "/usr/local/bin/entrypoint.sh"]
