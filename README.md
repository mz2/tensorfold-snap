# TensorFold for NVIDIA GPUs

This development snap targets CUDA systems on amd64 and arm64, including DGX Spark. It builds TensorFold
from a release tag, including XGrammar and, on Spark, Clef 2. It bundles CUDA runtime
libraries from the builder. The NVIDIA kernel module and driver must work
on the host for inference.

Both builds use baseline CPU instructions and upstream CUDA targets
SM 80, 86, 110, 120 and 121. Hardware support varies by model.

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
tensorfold --check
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

To publish, create a GitHub environment named `snap-store`. Restrict it to
trusted release branches and add the environment secret
`SNAPCRAFT_STORE_CREDENTIALS` using a Snapcraft export scoped to TensorFold
with upload and release permissions. Keep credentials out of Git.

In Actions, select **TensorFold snap → Run workflow**, select the branch
and tick **Publish**. The separate publishing job uploads both tested snaps
to `latest/edge` from main or `1/edge` from 1.x, for example. The matching
numbered track must already exist in the Store. Automatic runs never
publish to the Store.
