# Maintaining the TensorFold snap

See the [README](README.md) for local builds and GPU testing.

## Update TensorFold

The version anchor in `snap/snapcraft.yaml` selects both the snap version
and upstream Git tag. Check the release's Zig version, both compiler
checksums and the XGrammar pin when upgrading. The snap icon comes from
`web/ui/public/apple-touch-icon.png` in TensorFold v1.4.8.

Renovate tracks releases on `main` and skips major upgrades on numbered
branches such as `1.x` when the bot is enabled. Create each maintenance
branch from a matching release.

## Approve a release branch

Only `main` is currently approved for the `snap-store` GitHub environment.
It publishes to `latest/edge`. Creating a numbered branch does not grant
access to the environment.

For each additional maintenance branch, follow these steps.

1. Verify the branch contains the matching major release and review its
   workflow changes. Confirm the corresponding Store track exists.
2. In GitHub **Settings → Environments → snap-store**, add the exact branch
   name under **Deployment branches and tags**. Keep the existing branch
   rules and avoid wildcard or tag rules.
3. Have a Store maintainer update the environment credential to cover the
   approved edge channels, including `latest/edge` and, for example, `1/edge`.
   Keep credential provisioning and rotation details in private maintainer
   records. Never commit credentials or paste them into workflow logs.

Remove the branch rule and retire its channel access when support ends.

## Verify and publish

Pull requests and pushes to main or numbered release branches only
validate the Snapcraft recipe and GPU extension on amd64 and arm64.
These checks do not compile CUDA or access Store credentials.

Use [Snapcraft's build service](https://snapcraft.io/build) for release
builds once the repository is connected. Check the linked branch and
release channel in the Store dashboard before starting a build. Verify
both architectures with `snapcraft status tensorfold` and test inference
on representative hardware before promoting a revision.

### Manual GitHub Actions fallback

In **Actions → TensorFold snap → Run workflow**, select a branch. With
no options checked, this only validates the recipe.

- **Check Store credentials only** skips builds and publishing.
- **Run full CUDA builds** compiles both snaps on GitHub-hosted runners
  and retains artifacts for seven days. These jobs can exhaust runner
  resources. Prefer an isolated local build or the Store build service.
- **Build both snaps and publish** also requests a full build. Use this
  only on approved release branches and avoid duplicate Store uploads.
  Both builds must pass before publishing starts. Check both architectures
  afterwards because the uploads run sequentially.

## Local CI checks

Run `snapcraft expand-extensions` to validate the recipe. Use
`scripts/release-channel refs/heads/main` to preview a branch's target.
After installing a local build, run `scripts/check-snap` to exercise the
confined launcher and check shared libraries against the core26 loader.
This smoke test needs no GPU. Run `tensorfold start --check` separately
on NVIDIA hardware to verify inference.

The public key in `snap/keys/60DF8A40.asc` authenticates NVIDIA's CUDA
APT repositories for Ubuntu 26.04. Snapcraft matches it against the full
fingerprint in the recipe.
