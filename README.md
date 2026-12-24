# TensorFold for NVIDIA GPUs

TensorFold runs language models locally and serves an OpenAI-compatible API.
It supports NVIDIA CUDA on amd64 and arm64, including Blackwell GPUs and
DGX Spark. This community snap bundles the CUDA runtime.

You need a compatible NVIDIA GPU, an R580 or newer driver and enough GPU
or unified memory for your model. The first download requires internet
access and disk space. Model weights have separate licences.

## Get started

Install the development build with `sudo snap install tensorfold --edge`.
Check your hardware and available memory:

    tensorfold device

Try one response:

    tensorfold start --check

TensorFold selects a model that fits, asks before downloading weights,
prints one response and stops. Review the download size before accepting.

To keep the server running, generate a private key in your shell:

    export TENSORFOLD_API_KEY="$(openssl rand -hex 32)"
    tensorfold start

Use the same key in your client and set its OpenAI-compatible base URL to
http://127.0.0.1:8080/v1. Press Ctrl+C to stop the server.

Both builds use baseline CPU instructions and upstream CUDA targets
SM 80, 86, 110, 120 and 121. Hardware support varies by model.

The icon in `snap/gui/icon.png` comes from TensorFold v1.4.8,
`web/ui/public/apple-touch-icon.png`.

## Build locally

Use a clean checkout on Ubuntu 24.04 ARM64 or amd64 with Git, GCC, G++, CUDA 13.0
at /usr/local/cuda and Snapcraft 8. The build downloads Zig and checks its
SHA-256 and version against the pinned TensorFold release.

```sh
snapcraft pack --destructive-mode
```

This runs directly on the builder so it can use the installed CUDA toolkit.
Use a dedicated build environment if you want to isolate the build.
A stock Snapcraft VM does not include that toolkit.

## Install and test

```sh
sudo snap install --dangerous ./tensorfold_v1.4.8_$(dpkg --print-architecture).snap
tensorfold --help
nvidia-smi
tensorfold start --check
```

The local build is unsigned. The last command may request a model download.
Weights are separate from the snap and have their own licenses.

## Maintenance

The version anchor in snap/snapcraft.yaml selects both the snap version
and the Git tag. Renovate tracks releases on main and skips major upgrades
on existing numbered branches such as 1.x. Create each maintenance branch
from a matching release. Check the upstream Zig and XGrammar pins when
upgrading. Renovate requires a connected repository and a running bot.

## GitHub Actions

Pull requests and pushes to main or numbered release branches build on
GitHub-hosted Ubuntu 24.04 ARM64 and amd64 runners. The workflow tests the unpacked
snap without a GPU and keeps the artifact for seven days.

For publishing, restrict the `snap-store` GitHub environment to
trusted release branches and add the environment secret
`SNAPCRAFT_STORE_CREDENTIALS` using a Snapcraft export scoped to TensorFold
with upload and release permissions. Keep credentials out of Git.

For example, authenticate interactively on a trusted machine to configure
a credential for the main branch's edge channel. Add other tracks to
`--channels` when needed.

```sh
(
  set -e
  unset SNAPCRAFT_STORE_CREDENTIALS
  dir=$(mktemp -d)
  trap 'rm -f "$dir/login"; rmdir "$dir"' EXIT
  PYTHON_KEYRING_BACKEND=keyring.backends.fail.Keyring snapcraft export-login \
    --snaps=tensorfold --channels=latest/edge \
    --acls=package_access,package_push,package_release "$dir/login"
  gh secret set SNAPCRAFT_STORE_CREDENTIALS --env snap-store < "$dir/login"
)
```

In Actions, select **TensorFold snap → Run workflow**, select the branch
and tick **Publish**. The separate publishing job uploads both tested snaps
to `latest/edge` from main or `1/edge` from 1.x, for example. The matching
numbered track must already exist in the Store. Use **Check Store credentials only** to verify access without a build or upload. Automatic runs never
publish to the Store.
