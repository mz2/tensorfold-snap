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

Pushes to main and numbered release branches, and pull requests, build
amd64 and arm64 snaps on native GitHub runners. CI checks the unpacked
executable and libraries without a GPU. Artifacts expire after seven days.
Test inference on representative hardware before promoting a release.

1. In **Actions → TensorFold snap → Run workflow**, select the approved
   branch and enable **Check Store credentials only**. This verifies login
   and reads Store status without building or uploading.
2. For a release, run the workflow again with only **Publish** selected.
   Both builds must pass before publishing starts.
3. Check `snapcraft status tensorfold` for both architectures. Uploads are
   sequential, so one may succeed even if the other fails.

Automatic runs never publish. The workflow releases only to edge.
