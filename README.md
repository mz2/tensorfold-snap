# TensorFold for NVIDIA GPUs

TensorFold runs language models locally and serves an OpenAI-compatible API.
It supports NVIDIA CUDA on amd64 and arm64, including Blackwell GPUs and
DGX Spark. This community snap bundles the CUDA runtime.

## Hardware requirements

Both builds target CUDA SM 80, 86, 110, 120 and 121. Support varies by model.

You need a compatible NVIDIA GPU, an R580 or newer driver and enough GPU
or unified memory for your model. The first download requires internet
access and disk space. Model weights have separate licences.

## Get started

Install the development build with `sudo snap install tensorfold --edge`.
Check your hardware and available memory.

    tensorfold device

Try one response.

    tensorfold start --check

TensorFold selects a model that fits, asks before downloading weights,
prints one response and stops. Review the download size before accepting.

To keep the server running, generate a private key in your shell.

    export TENSORFOLD_API_KEY="$(openssl rand -hex 32)"
    tensorfold start

Use the same key in your client and set its OpenAI-compatible base URL to
http://127.0.0.1:8080/v1. Press Ctrl+C to stop the server.

## Build locally

Use Snapcraft 9 with LXD configured on an amd64 or arm64 builder. From a
clean checkout, run the following command.

```sh
snapcraft pack --use-lxd
```

Snapcraft builds inside Ubuntu 26.04, downloads the pinned Zig toolchain
and installs CUDA 13.5 from NVIDIA's repository in the build container.
The host needs no CUDA toolkit. The snap bundles cuBLAS and the CUDA
runtime. The GPU extension and `opengl` plug provide access to the host
driver. The end user's Ubuntu release can differ from the snap base.

### Install and test a local build

```sh
sudo snap install --dangerous ./tensorfold_v1.4.8_$(dpkg --print-architecture).snap
tensorfold --help
nvidia-smi
tensorfold start --check
```

Run `nvidia-smi` on the host. The snap omits that utility, so
`tensorfold doctor` can report a missing GPU even when CUDA works. Check
`tensorfold device --rescan` and run the inference test above.

The local build is unsigned. The last command may request a model download.
Weights are separate from the snap and have their own licenses.
