# ComfyUI QPKG for QNAP NAS with an NVIDIA GPU

Install [ComfyUI](https://github.com/comfyanonymous/ComfyUI) on a QNAP NAS as an
App Center package, running on Container Station with an NVIDIA RTX GPU passed
through.

The package is a thin wrapper around a Docker Compose stack. The image is built
in place on first start, ComfyUI itself is a bind mount that
[one command upgrades](#upgrading-comfyui), and your models live on a shared
folder that other machines can use over SMB or NFS at the same time.

## Status

Working, but validated on exactly one machine so far. **If you have a QNAP NAS
with an NVIDIA card, hardware reports are the main thing this project needs.**
See [Reporting your hardware](#reporting-your-hardware).

| NAS | CPU | GPU | Driver / CUDA | QTS | ComfyUI | Result |
| --- | --- | --- | --- | --- | --- | --- |
| Reference machine | x86, 8 cores, no AVX | 12 GB, sm_86 | 575.64.05 / 12.9; 580.159.04 / 13.0 from v0.50.0 | 6.0.2; QuTS hero h6.1 Beta from v0.43.0 | v0.34.3 to v0.39.0, v0.43.0, v0.45.0, v0.46.4, v0.47.0, v0.48.0, v0.49.3, v0.50.0 on cu130; v0.42.1 CPU only | Works |
| Second machine | AMD Ryzen, 6 cores, AVX2 | same card, sm_86 | 575.64.05 / 12.9 | QuTS hero h6.1 Beta | v0.39.0 to v0.42.1; v0.49.3 image build and CPU test only, after the card moved out | Works |
| TS-h1277AFX ([#1](../../issues/1), [#4](../../issues/4)) | AMD Ryzen 7 9700X, AVX2 | RTX 5060 Ti 16 GB, sm_120 | 575.64.05 / 12.9; 580.159.04 / 13.0 from #4 | 6.0.2; QuTS hero h6.0.3 from #4 | v0.39.0; v0.45.4 on cu130; standalone compose | Works; ComfyUI-Manager needed uv, shipped from 0.42.1-1; torch.compile needed gcc, shipped from 0.46.4-1 |

QNAP ships very different CPUs across its range, from Annapurna ARM parts to
low-power Intel parts, newer Intel Core, and AMD Ryzen. Container Station and the NVIDIA driver
package behave the same way underneath, so this should port, but the CPU
instruction set and the storage pool naming both differ enough to break naive
assumptions. Both are handled explicitly here. See
[docs/HARDWARE-NOTES.md](docs/HARDWARE-NOTES.md).

## Requirements

- QTS or QuTS hero 5.0 or later
- Container Station 3.0 or later
- The **NVIDIA GPU Driver** QPKG, installed and enabled
- An NVIDIA GPU the driver recognises
- Roughly 15 GB free in the Container Station Docker volume for the image
- Internet access on first start, to download Python packages

Check the GPU is visible before you begin. `nvidia-smi` is not on `PATH` and
needs its own library path:

```sh
DRV=$(getcfg NVIDIA_GPU_DRV Install_Path -f /etc/config/qpkg.conf)
LD_LIBRARY_PATH=$DRV/usr/nvidia $DRV/usr/bin/nvidia-smi
```

Note the reported **CUDA Version**. You need it in the next section.

## Two ways to install

**As an App Center package.** Gives you a start and stop button, a tile that
opens the web UI, and automatic start after a reboot. See below.

**As a Container Station application.** Paste
[standalone/docker-compose.yml](standalone/docker-compose.yml) into Container
Station under Applications, Create. Nothing has to be prepared on the NAS
first: the image builds on first start, and the directories and the default
`extra_model_paths.yaml` are created for you. Edit the storage pool path, the
CUDA wheel index and the GPU runtime name at the top of the file before you
start. This route has no App Center integration, so you start and stop it in
Container Station instead.

## Install as a package

1. Download the `.qpkg` from [Releases](../../releases), or build it yourself
   on the NAS with `sh build.sh` (requires the QDK package).
2. In App Center, choose **Install Manually** and upload the file. Pick a volume
   with room to spare.
3. Wait. The first start builds a roughly 9 GB image and takes 15 to 30 minutes.
   Watch progress in `<Container>/comfyui/logs/qpkg.log`.
4. Open `http://<nas>:8188`.

If nothing shows up in Container Station after the first start, the image build
failed and no container was created. App Center still reports the app as
enabled. From release 0.39.0-2 the package retries the build three times and
writes the failure to the QTS system log (Notification Center); earlier releases
only wrote it to `<Container>/comfyui/logs/qpkg.log`. Finished layers are cached,
so stopping and starting the app again resumes from the step that failed.

### Matching the CUDA wheels to your driver

Installation creates `<Container>/comfyui/.env`. The PyTorch wheel index there
must not be newer than the CUDA version your driver reports.

From 0.46.4-1 the installer asks the driver itself: if `nvidia-smi` reports
CUDA 13 or newer, a new `.env` gets the `cu130` wheels (torch 2.14.1,
torchvision 0.29.1, torchaudio 2.11.0), otherwise `cu128`. The choice is logged
in `qpkg.log`. An existing `.env` is never changed, so after upgrading the
driver you switch by hand.

| Driver reports | Use |
| --- | --- |
| CUDA 12.1 to 12.5 | `cu121` |
| CUDA 12.6 to 12.8 | `cu126` |
| CUDA 12.9 or newer | `cu128` (the default) |
| CUDA 13.0 or newer, driver 580+ | `cu130` |

Edit `TORCH_INDEX` and the three version pins together. Keep `torch`,
`torchvision` and `torchaudio` on matching releases; a mismatch fails at runtime
with `undefined symbol: torch_library_impl` and not at install time.

A restart rebuilds the image only when the image for the current version is
missing, so editing the pins alone changes nothing. Either edit them right
before an `upgrade`, whose build then uses them, or stop the app, remove the
image with `docker rmi comfyui-nas:<version>` and start it again.

## Layout (package install)

Everything lives under the **Container** shared folder, resolved at install time
so it does not matter what your storage pool is called.

```
<Container>/comfyui/
├── .env                     all machine-specific settings
├── docker-compose.yml
├── Dockerfile
├── entrypoint.sh
├── extra_model_paths.yaml
├── ComfyUI/                 source checkout, bind mounted
├── custom_nodes/
├── user/                    settings, workflows, comfyui.db
├── pip-extra/               dependencies for custom nodes, on PYTHONPATH
├── models-local/            writable model area
├── input/  output/  temp/
└── logs/
```

Models are read from `<Public>/models` read-only. Point `COMFY_MODELS_SHARED`
in `.env` somewhere else if you keep them elsewhere.

Removing the package deletes neither your models nor `output`, `user`,
`models-local` or `custom_nodes`.

## Configuration

All of `.env` takes effect on package restart.

| Key | Default | Notes |
| --- | --- | --- |
| `COMFY_PORT` | `8188` | Host port |
| `COMFY_GPU_RUNTIME` | `nvidia-runtime` | Verify with `docker info \| grep Runtimes` |
| `COMFY_RESERVE_VRAM` | `0.5` | GB held back from ComfyUI. Raise if you hit OOM |
| `COMFY_MEM_LIMIT` | RAM minus ZFS ARC floor minus 8 GB | From v0.35 ComfyUI treats this as total RAM. Too low makes big models slow, too high makes QuTS hero swap |
| `COMFY_MODELS_SHARED` | `<Public>/models` | Read-only model root |
| `COMFY_NODE_REQUIREMENTS` | `off` | `install` keeps custom node dependencies across restarts, see [Custom nodes](#custom-nodes) |
| `PUID` / `PGID` | resolved at install | Ownership of generated files |
| `TORCH_*` | cu128 set | Must match your driver |

## Custom nodes

Put custom nodes in `<Container>/comfyui/custom_nodes`, or install them with
ComfyUI-Manager. The image ships `uv`, which Manager uses by default, so
Manager works without switching it to pip.

Python packages that Manager or `pip` install from inside the container land in
the container itself. Stopping the app removes the container, so they are gone
on the next start, and the nodes that need them fail to import. To keep them,
set this in `.env` and restart the app:

```sh
COMFY_NODE_REQUIREMENTS=install
```

At startup the entrypoint then runs `pip install` for every
`custom_nodes/*/requirements.txt` into `pip-extra/prefix`, which is on
`PYTHONPATH` and survives restarts. It reruns only when one of those files or
the image changes; look for `installing requirements for <node>` in the
container log.

After an `upgrade` or `rollback` the packages in `prefix` no longer match the
image, and an old copy there shadows the newer one in the image
([#6](../../issues/6)). From 0.50.0-1 the entrypoint therefore moves `prefix`
to `prefix.previous`, replacing the one kept from last time, and installs the
requirements again, which needs internet access. Anything you added to `prefix`
by hand has to be installed again too. With the setting `off` nothing in
`pip-extra` is touched.

The installed `torch`, `torchvision`, `torchaudio`, `comfy-kitchen`,
`comfy-aimdo`, `kornia` and `kornia_rs`, and from 0.50.0-1 the version ranges in
ComfyUI's own `requirements.txt`, are passed as constraints. A node that asks
for a different torch fails to install, with `<node>: install failed` in the
log, instead of replacing the CUDA build and breaking everything else. A failed node is retried on the next start. On CPUs
without AVX2 it also adds `polars-runtime-compat`, because the default polars
runtime crashes them, see section 1 of
[docs/HARDWARE-NOTES.md](docs/HARDWARE-NOTES.md).

Tested with comfyui_controlnet_aux, ComfyUI-Impact-Pack,
ComfyUI-Impact-Subpack, ComfyUI-Crystools and ComfyUI-VideoHelperSuite on the
reference machine's CPU, which has no AVX: all five load with no import
failures, the first start spent several minutes installing their
requirements, and a fresh container afterwards skipped the install and loaded
them in under two seconds.

Some packs need more than `requirements.txt`, for example an `install.py` that
downloads extra files. Run those once from the Manager or with
`docker exec -it comfyui python custom_nodes/<pack>/install.py`. A single
package installed with
`docker exec comfyui pip install --prefix /opt/pip-extra/prefix -c /opt/constraints.txt <package>`
also persists.

Model files for `CheckpointLoaderSimple` go in `checkpoints/` under the shared
model folder or under `models-local`. Releases before 0.42.1-1 did not list
that folder in `extra_model_paths.yaml` ([#3](../../issues/3)); if you edited
your copy, add `checkpoints: checkpoints/` to both blocks yourself, since the
package never overwrites an edited file.

## Upgrading ComfyUI

Reinstalling the package does **not** change the ComfyUI version, because
`.env` is never overwritten. Upgrade from an SSH session instead:

```sh
QPKG=$(getcfg ComfyUI Install_Path -f /etc/config/qpkg.conf)
sh $QPKG/ComfyUI.sh upgrade v0.50.0
```

Pick the tag from the upstream
[releases](https://github.com/Comfy-Org/ComfyUI/releases). The command:

1. Downloads the new source next to the current one.
2. Builds a new image, tagged with the new version, while the running version
   keeps serving. This takes 15 to 30 minutes, because the Python dependencies
   change between releases. With the `Dockerfile` from 0.50.0-1 later upgrades
   reuse the cached torch layers instead of downloading them again.
3. Stops the container, swaps the source tree, updates `COMFY_REF` in `.env`
   and starts again, then waits for ComfyUI to answer.
4. If the new version does not come up, it swaps back and starts the old one.

A failed download or build changes nothing. Progress goes to
`<Container>/comfyui/logs/qpkg.log`. The session has to stay open for the whole
build; if yours might drop, run it detached:

```sh
setsid sh $QPKG/ComfyUI.sh upgrade v0.50.0 > /dev/null 2>&1 < /dev/null &
```

The previous version stays on disk as `ComfyUI.prev-<tag>` plus its image, so
going back is quick and needs no rebuild:

```sh
sh $QPKG/ComfyUI.sh rollback
```

From 0.46.4-1 both commands say on screen what they are doing and how long
ComfyUI took to answer. If the container cannot initialise CUDA and keeps
restarting, they stop waiting after a few restarts instead of sitting silent
for five minutes, and say whether dmesg shows the host memory fragmentation
described below. In that case reboot the NAS; switching versions does not help.

Once you are happy with the new version, reclaim the space:

```sh
rm -rf <Container>/comfyui/ComfyUI.prev-v0.34.3
docker rmi comfyui-nas:v0.34.3
```

Check the host before upgrading. Every upgrade and rollback restarts the
container, and after days of uptime the GPU can fail to initialise on restart
for reasons unrelated to the version (see section 2 of
[docs/HARDWARE-NOTES.md](docs/HARDWARE-NOTES.md)). If
`grep Normal /proc/buddyinfo` shows zeros in the last two columns, reboot
first.

**CUDA 12 and v0.37.0 text generation:** from v0.37.0, nodes that generate
text with a Qwen text encoder, such as `TextGenerate` for prompt expansion in
the Krea 2 workflow, fail on PyTorch builds older than cu130 with `CUDA error:
CUDA driver version is insufficient for CUDA runtime version`. ComfyUI
disables the comfy-kitchen CUDA backend below cu130, but the new decode path
in `comfy/text_encoders/llama.py` uses it anyway. Upstream supports CUDA 12
only on GPUs that cannot run CUDA 13
([#16449](https://github.com/Comfy-Org/ComfyUI/issues/16449)). QNAP's
NVIDIA GPU Driver package stopped at 575 (CUDA 12.9) until 6.2.3, which ships
580 (CUDA 13.0); with that driver use `cu130` and none of this applies.

From v0.37.0-2 the package installs `custom_nodes/qnap_cu12_guard.py`, which
turns that decode path off at startup when PyTorch is older than cu130 and does
nothing otherwise. Look for `qnap_cu12_guard: PyTorch built for CUDA 12.8` in
the startup log. From 0.43.0-1 it switches off the whole comfy-kitchen CUDA
extension instead, because other text generation paths call its kernels
directly; see the v0.43.0 notes below. It does not edit any upstream file, so
it survives `upgrade`. If you applied the one-line change to `llama.py` suggested for
v0.37.0-1, you can leave it or undo it; the next `upgrade` replaces that file
anyway. The standalone compose file does not install the guard, so copy
`qpkg/shared/qnap_cu12_guard.py` into its `custom_nodes` yourself.

**Going from v0.49.3 to v0.50.0:** no new database migration, so `rollback`
works. The Python dependencies move a little (frontend 1.62.3, workflow
templates 0.11.145, embedded docs 0.5.21, comfy-kitchen 0.2.45, tokenizers
0.22.2 or later). comfy-aimdo 0.6.2 is unchanged. ComfyUI itself no longer
imports `transformers`, which stays in the image for custom nodes. The CUDA 12
guard needs no change.

Install the 0.50.0-1 package before `upgrade v0.50.0`. It lists the 0.49.3-1
`Dockerfile` and `docker-compose.yml` as unedited, so untouched copies are
replaced on reinstall. Three things change in the package:

- Every release so far downloaded torch again on `upgrade`, because the
  `Dockerfile` declared `COMFY_REF` at the top and a new value invalidated every
  layer below it. The version is now declared after the torch layers. This
  upgrade still rebuilds everything once.
- With `COMFY_NODE_REQUIREMENTS=install`, custom node dependencies are installed
  again when the image changes, see [Custom nodes](#custom-nodes) and
  [#6](../../issues/6).
- The readiness check of `upgrade` and `rollback` asks `/api/system_stats`
  instead of `/system_stats`. v0.50.0 warns that routes without the `/api`
  prefix will be removed. Scripts of your own that call `/prompt`, `/history`
  or `/view` should move to `/api/...` as well.

Smoke-tested on the reference machine (no AVX, 12 GB sm_86 card capped at 50 W),
which moved to driver 580.159.04 and the `cu130` set with this release:

| Workflow | v0.49.3, cu128 | v0.50.0, cu130 |
| --- | --- | --- |
| Krea 2 with `TextGenerate`, cold | 276.6 s | 301.6 s |
| Krea 2 with `TextGenerate`, warm | 106.4 and 106.1 s | 83.7 and 80.5 s |
| Krea 2 alone | 77.5 to 80.1 s | 71.4, 65.8 and 65.8 s |
| Highest VRAM use in these runs | 11753 MiB | 11581 MiB |

FLUX 3 Klein int8 with prompt expansion took 466 s in one run. The same
prompt and seed took 909 s on v0.46.4 with cu128, where the guard turns the
native decode kernels off, but the expanded prompt came out different and
slightly shorter this time. ComfyUI, torch and the driver changed together, and
the Krea 2 seeds differ between the columns, so the differences cannot be
credited to any one of them. All times are wall time as seen by the client. The
cold run mostly measures reading the weights from disk. There were no CUDA
errors and no container restarts. `rollback`, the image build on an AVX2 CPU and
the build of the standalone compose file were not exercised for this release.

**Going from v0.48.0 to v0.49.3:** no new database migration, so `rollback`
works. The Python dependencies move a little (frontend 1.61.21, workflow
templates 0.11.142, embedded docs 0.5.20, comfy-kitchen 0.2.44); the torch trio
and comfy-aimdo 0.6.2 are unchanged. comfy-kitchen 0.2.44 adds native kernels
for Turing (sm_75) cards, and every call site it adds still checks
`_EXT_AVAILABLE`, so the CUDA 12 guard needs no change and those paths fall
back to torch below cu130 as before. Upstream changed the Qwen3.5 text
generation code again (`qwen35.py`); the `TextGenerate` workflow below
exercises it.

New in this range: a `Chat` node (its chat box is not in frontend 1.61.21 yet,
so a queued Chat node waits for input), `Seamless Tiling` nodes for the model
and the VAE, and `--fast diffusion_graphs`. The package starts ComfyUI without
`--fast`, so nothing changes unless you add it.

Install the 0.49.3-1 package before `upgrade v0.49.3`. It lists the 0.48.0-1
`Dockerfile` and `docker-compose.yml` as unedited, so untouched copies are
replaced on reinstall. The image build itself is unchanged.

Measured on the reference machine right after a reboot, GPU capped at 50 W, as
a smoke test rather than a same-seed A/B: `upgrade` with the image already built
took 120 s, ComfyUI answering about 95 s after its first cold start. The Krea 2
workflow with `TextGenerate` ran in 276.6 s cold, then 106.4 and 106.1 s; the
plain Krea 2 workflow in 77.5 to 80.1 s, peaking at 11753 MiB. No CUDA errors,
no container restarts. `rollback` was not exercised for this release.

The image also built on the second machine (AMD Ryzen with AVX2, resolving
kornia 0.9.2 with kornia_rs 0.2.0 like the reference machine), and ComfyUI
v0.49.3 passed `--cpu --quick-test-for-ci` there with the guard loaded. That
machine has no GPU at the moment, so App Center refused the package because the
NVIDIA GPU Driver QPKG was not running, which is the dependency check doing its
job. From 0.49.3-1 that refusal reads "You must first install and start
Container Station 3.0 or later and the NVIDIA GPU Driver QPKG" instead of a
garbled sentence. If you install from an SSH session with `sudo`, keep
`/usr/local/bin` on `PATH`, otherwise the QTS installer stops with
`env: can't execute 'python'`.

**Going from v0.47.0 to v0.48.0:** no new database migration, so `rollback`
works. The Python dependencies move a little (frontend 1.61.13, workflow
templates 0.11.130, embedded docs 0.5.19, comfy-aimdo 0.6.2, comfy-kitchen
0.2.43); the torch trio is unchanged. comfy-kitchen 0.2.43 still gates its CUDA
extension on `_EXT_AVAILABLE`, including the call sites it adds, so the CUDA 12
guard needs no change. Its new tilelang backend is an optional extra that the
image does not install, so it stays unavailable. Upstream changed the Qwen text
generation code again (`llama.py`, `qwen35.py`); the `TextGenerate` workflow
below exercises it.

Install the 0.48.0-1 package before `upgrade v0.48.0`. It lists the 0.47.0-1
`Dockerfile` and `docker-compose.yml` as unedited, so untouched copies are
replaced on reinstall. The image build itself is unchanged.

Measured on the reference machine right after a reboot, GPU capped at 50 W, as
a smoke test rather than a same-seed A/B: `upgrade` with the image already built
took 105 s, ComfyUI answering about 85 s after its first cold start. The Krea 2
workflow with `TextGenerate` ran in 269.5 s cold, then 116.6 and 118.3 s; the
plain Krea 2 workflow in 77.8 to 81.0 s, peaking at 11873 MiB. No CUDA errors,
no container restarts. `rollback` was not exercised for this release.

**Going from v0.46.4 to v0.47.0:** no new database migration, so `rollback`
works. The Python dependencies move a little (frontend 1.59.15, workflow
templates 0.11.123, embedded docs 0.5.18, `av>=17.1.0`, comfy-kitchen 0.2.42);
the torch trio and comfy-aimdo 0.6.0 are unchanged. comfy-kitchen 0.2.42 still
gates its CUDA extension on `_EXT_AVAILABLE`, so the CUDA 12 guard needs no
change. The new streaming text preview in `TextGenerate` runs on the same
decode path the guard already covers.

comfy-kitchen 0.2.42 rewrites some int8 kernels. In a desktop test with its
CUDA extension active, FLUX 3 int8 images were no longer pixel identical to
v0.46.4 with the same seed (PSNR 33.5 dB); going back to comfy-kitchen 0.2.41
restored them. With cu128 the guard keeps those kernels off, and this was not
compared on the NAS.

Install the 0.47.0-1 package before `upgrade v0.47.0`. It lists the 0.46.4-1
`Dockerfile` and `docker-compose.yml` as unedited, so untouched copies are
replaced on reinstall. The image build itself is unchanged.

Measured on the reference machine right after a reboot, GPU capped at 50 W, as
a smoke test rather than a same-seed A/B: `upgrade` with the image already built
took 128 s, ComfyUI answering about 105 s after its first cold start. The Krea 2
workflow with `TextGenerate` ran in 280.5 s cold, then 116.2 and 103.8 s; the
plain Krea 2 workflow in 78.6 to 80.8 s, peaking at 11873 MiB. No CUDA errors,
no container restarts. `rollback` was not exercised for this release.

**Going from v0.45.0 to v0.46.4:** no new database migration, so `rollback`
works. The Python dependencies barely move (frontend 1.59.6, workflow
templates 0.11.121, embedded docs 0.5.17); torch, comfy-kitchen 0.2.41 and
comfy-aimdo 0.6.0 are unchanged, so the CUDA 12 guard needs no change.
Upstream drops `--directml`, which the package never used, and adds
`--force-output-rerun`.

From v0.46 ComfyUI prints a yellow `WARNING: PYTORCH CUDA VERSION BELOW 13.0`
at startup on Turing and newer cards running a cu128 build. On a driver that
reports CUDA 12.x it is expected and harmless here. If your NAS has NVIDIA GPU
Driver 6.2.3 or later (driver 580, CUDA 13.0), switch `.env` to the `cu130`
set and rebuild the image as described
[above](#matching-the-cuda-wheels-to-your-driver).

Install the 0.46.4-1 package before `upgrade v0.46.4`. It lists the 0.45.0-1
`Dockerfile` and `docker-compose.yml` as unedited, so untouched copies are
replaced on reinstall. The new `Dockerfile` adds `gcc` and `libc6-dev` in a late
layer for `torch.compile` ([#4](../../issues/4)), so the upgrade build reuses
the cached torch layers.

Measured on the reference machine on one boot, GPU capped at 50 W, with the
same seeds on both versions: every image came out pixel for pixel identical and
the FLUX 3 Klein prompt upsampler wrote the identical caption. The Krea 2
workflow with `TextGenerate` took 102.4 to 105.4 s on v0.45.0 and 103.0 to
103.5 s on v0.46.4 once warm; the plain Krea 2 workflow 76.9 to 78.6 s against
77.3 to 80.8 s; FLUX 3 Klein int8 with the upsampler 916 s against 909 s.
`upgrade` with the image already built took 57 s including the source
download; `rollback` to v0.45.0 took 28 s and `upgrade` back
25 s, neither rebuilding anything.

**Going from v0.43.0 to v0.45.0:** no new database migration, so `rollback`
works. The Python dependencies barely move (comfy-kitchen 0.2.41, frontend
1.58.5, workflow templates 0.11.105); the torch trio and comfy-aimdo 0.6.0 are
unchanged. comfy-kitchen 0.2.41 adds an INT8 decode cache that Qwen 3.x text
generation uses when it is available, and its availability check reads the
same `_EXT_AVAILABLE` flag, so the CUDA 12 guard covers it with no change.
Upstream also speeds up Qwen 3.x text generation and fixes a crash when an fp8
Qwen model generates text.

From v0.45.0 upstream turns two feature flags on by default, `local_web_sso`
and `partner_node_token`, so the frontend offers a "Continue with SSO" sign-in
to Comfy Cloud for partner nodes. If you do not want the option, add
`--feature-flag` and `local_web_sso=false` to the `command:` list in
`docker-compose.yml`. The package leaves the upstream default alone.

Install the 0.45.0-1 package before `upgrade v0.45.0`. It lists the 0.43.0-1
`Dockerfile` and `docker-compose.yml` as unedited, so untouched copies are
replaced on reinstall; the only change in them is the default `COMFY_REF`.

0.45.0-1 also fixes the ownership of the source tree that `upgrade` downloads.
Run as root, `tar` kept the tarball's owner (0:0) and group-writable modes, and
on QuTS hero the top directory came out world writable. Earlier releases hid
this whenever the package was reinstalled after an upgrade, because installing
resets the whole stack. `upgrade` now gives the new tree `PUID:PGID` from
`.env` and removes group and other write access, as a fresh install does.

The `__pycache__` folders ComfyUI writes at runtime still show up as `0777`.
That is how QNAP shared folders work, not something the package sets: the
share carries a default ACL, and under a default ACL Linux ignores the umask,
so Python's `mkdir(0o777)` keeps every bit. Who can actually write there is
decided by the shared folder permissions in Control Panel, which already
apply to the whole stack. Keep the Container share limited to administrators.

Measured on the reference machine on one boot, GPU capped at 50 W, with the
same seeds on both versions: a plain Krea 2 workflow at 1344x896 took 76.9 s
warm against 77.1 to 77.4 s on v0.43.0, and the Krea 2 workflow with
`TextGenerate` prompt expansion took 104.3 and 109.6 s against 103.1 and
109.2 s. FLUX 3 Klein int8 with the prompt upsampler produced the identical
280-word caption on both, but took 857 to 878 s against 761 s: the upsampler
569 s against 528 s and sampling 189 s against 150 s. The two v0.45.0 runs
came before and after the v0.43.0 one, so this looks like the version rather
than the machine, though it was not isolated further. `upgrade` with the image
already built took 85 s, and 96 s when it also downloaded the source;
`rollback` to v0.43.0 took about 115 s, neither rebuilding anything.

**Going from v0.42.1 to v0.43.0:** no new database migration, so `rollback`
works. Coming straight from v0.39.0 crosses `0009_created_at_from_mtime`, see
the v0.42.1 notes below; with assets off, as the package ships, that changes
nothing. The Python dependencies move a little (comfy-kitchen 0.2.40,
comfy-aimdo 0.6.0, frontend 1.57.4, `Pillow>=10.1.0`). Upstream adds
`--enable-agent` and `--disable-product-tips`; the package passes neither, and
does not install `agent_requirements.txt`.

Two fixes in 0.43.0-1 matter more than the version bump:

- **The CUDA 12 guard now covers Qwen3.5 text generation.** On cu128 the
  FLUX 3 Klein prompt upsampler, which runs a Qwen3.5 text encoder, failed with
  `RuntimeError: deltanet_conv_step_deferred launch rejected` on v0.42.1 and
  v0.43.0 alike, because `comfy/text_encoders/qwen35.py` calls the comfy-kitchen
  DeltaNet kernels without asking first. The guard now marks the comfy-kitchen
  CUDA extension unavailable below cu130, so every comfy-kitchen call falls back
  to its PyTorch implementation, including call sites added by later releases.
  The upsampler works but is slow on that fallback, about 1.1 s per generated
  token on the reference machine. Image generation itself does not use the
  extension below cu130, so its speed is unchanged.
- **Builds on CPUs without AVX2 work again.** `kornia` 0.9.0, released on
  23 October 2026, requires `kornia_rs` 0.2.0, so pinning `kornia_rs` 0.1.10
  alone broke the import with `cannot import name 'io' from 'kornia_rs'`. This
  hit any fresh image build of 0.42.1-1 and the standalone compose file on
  such CPUs. `kornia_rs` 0.2.0 runs on them again, so the Dockerfile now only
  replaces a resolved 0.1.11 to 0.1.x, together with `kornia` 0.8.3, and passes
  `kornia` as a custom node constraint as well.

Install the 0.43.0-1 package before `upgrade v0.43.0`. It also lists the
0.42.1-1 stack files as unedited, which that release forgot, so an untouched
0.42.1-1 `Dockerfile` is now replaced on reinstall. If you edited yours, take
the kornia block from `<QPKG>/Dockerfile` by hand.

Measured on the reference machine on one boot, GPU capped at 50 W, against
v0.39.0 on the same boot: a plain Krea 2 workflow at 1344x896 took 76.1 to
76.7 s warm against 76.4 s. The Krea 2 workflow with prompt expansion took 113
to 119 s against 102 s, but v0.43.0 also generated longer expansions (128 to
143 words against 96, upstream fixed top-p sampling in this release), so the
two are not directly comparable. FLUX 3 Klein int8 with the upsampler, which
could not run before, took 691 s end to end, most of it in the upsampler. All
three loaders still log `fast_disk=False`. `rollback` to v0.39.0 took 92 s and
`upgrade` back took 59 s, neither rebuilding anything.

**Going from v0.39.0 to v0.42.1:** upstream migration
`0009_created_at_from_mtime` redates scanned asset records and has no
downgrade. It only matters if you enabled the assets system yourself: the
package does not pass `--enable-assets`, and then ComfyUI does not create
`user/comfyui.db` at all. Measured on a fresh 0.39.0-2 install: `rollback` to
v0.39.0 took 57 s and `upgrade` back took 107 s, neither rebuilding anything;
the second figure includes restarts while CUDA failed to initialise on a
fragmented host, see below.
If you do use assets, expect v0.39.0 to log an unknown revision as in the 0007
case below.
The Python dependencies move a little (comfy-kitchen 0.2.39, comfy-aimdo 0.5.6,
frontend 1.55.18). `llama.py` still looks the flash decode check up at call
time, so the CUDA 12 guard needs nothing new. The image now also has `uv` and a
constraints file for custom node requirements, see [Custom nodes](#custom-nodes).
To get those on an existing install, install the 0.42.1-1 package first, which
replaces the stack `Dockerfile`, `entrypoint.sh` and `extra_model_paths.yaml`
unless you edited them, and then run `upgrade v0.42.1`, which builds the image
from them.

**Going from v0.38.0 to v0.39.0:** no new database migration, so `rollback`
works. The Python dependencies barely move (comfy-kitchen 0.2.37, frontend
1.53.10). `llama.py` is unchanged, so the CUDA 12 guard needs nothing new.
Upstream turns `--disable-api-nodes` into a deprecated alias of the new
`--offline` flag, which also stops the frontend from reaching the internet;
use `--disable-partner-nodes` if you only want the paid API nodes gone. The
package does not pass either flag by default.

**Going from v0.37.0 to v0.38.0:** upstream migration `0008_drop_asset_meta`
drops an unused table and has a downgrade, so `rollback` works. The Python
dependencies barely move (comfy-kitchen 0.2.36, a newer frontend). Upstream no
longer lists `torchaudio`; the image keeps installing it so custom nodes that
import it still load. The CUDA 12 guard covers the extra flash decode call
site that v0.38.0 adds, and `TextGenerate` workflows saved on v0.37.0 run
unchanged; its new `system_prompt` input is optional.

**Going from v0.36.0 to v0.37.0:** no database migration, so rolling back is
a plain directory swap. v0.37.0 can turn on fast disk by itself, but not on
ZFS; check for `fast_disk=False` in the log. See section 6 of
[docs/HARDWARE-NOTES.md](docs/HARDWARE-NOTES.md).

**Going from v0.35.x to v0.36.0:** upstream migration
`0007_record_content_split` rebuilds the asset database in `user/comfyui.db`
from scratch. ComfyUI keeps the old file as `user/comfyui.db.bkp`. This package
does not enable `--enable-assets`, so nothing visible is lost, but copy
`comfyui.db` somewhere safe first if you use the assets feature yourself.

Rolling back to v0.35.x afterwards still works. The older release does not know
the new database revision, logs `Error upgrading database ... Can't locate
revision identified by '0007_record_content_split'` and starts anyway, because
the database is optional without `--enable-assets`. Measured on the reference
machine: rollback 92 s, upgrading again 50 s, neither rebuilding anything.

Your `output`, `user`, `models-local` and `custom_nodes` are separate
directories and are never touched. Custom nodes can still break on a new
ComfyUI release, so check theirs before upgrading.

**Coming from v0.34.x:** raise `COMFY_MEM_LIMIT` in `.env` first. Older
installs wrote `26g`, and from v0.35 on ComfyUI reads that back as the total RAM.
On a 64 GB NAS it cuts the pinned memory pool from about 56 GB to about 10 GB.
A sensible value is physical RAM minus 8 GB, and on QuTS hero minus the ZFS ARC
floor as well (`sysctl -n vfs.zfs.arc_min`), with `COMFY_MEMSWAP_LIMIT` 24 GB
above it. Do not simply remove the limit on QuTS hero: the ARC can hold most of
the RAM without showing up in `MemAvailable`, and the host starts swapping.

## Reporting your hardware

Open an issue using the **Hardware report** template. The useful fields are the
NAS model, the CPU (`grep -m1 'model name' /proc/cpuinfo`), whether it has AVX2
(`grep -o avx2 /proc/cpuinfo | head -1`), the GPU and driver version, the QTS
version, and whether it worked. Failures are more useful than successes.

## Known behaviour worth reading before you file a bug

Five things bite people, and all five look like something else. They are
documented with evidence in [docs/HARDWARE-NOTES.md](docs/HARDWARE-NOTES.md):

- CPUs without AVX2 crash on import with `Illegal instruction`, in a file that
  has nothing to do with the real cause.
- After long uptime the NVIDIA driver can fail to initialise CUDA because host
  physical memory is too fragmented, while `nvidia-smi` keeps working.
- The GPU runtime is registered as `nvidia-runtime`, and two environment
  variables are mandatory, not optional.
- A larger model showing *lower* peak VRAM means it is being streamed, not that
  it is more efficient.
- From ComfyUI v0.35 the container memory limit becomes the RAM ComfyUI plans
  with, so an old, low limit quietly makes large models slower.

## License

Apache-2.0. This repository contains packaging and deployment scripts only.
ComfyUI itself is GPL-3.0 and is downloaded at install time from upstream.
