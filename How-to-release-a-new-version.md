Each new commit to the `master` branch of this repository is automatically pushed to https://build.opensuse.org/project/show/systemsmanagement:Uyuni:healthcheck via our internal Jenkins automation (uyuni-healthcheck-master-2obs).

## Preparing a new version of the packages

In order to prepare a new version and release of the `mgr-health-check` package and containers images packages, we need to:

### 1. Create a new tag for each package
We need to run `tito tag` on each of the package directories we want to prepare a new tag for:

- health-check/
- containers/health-check-*-image/

After running `tito tag`, a new commit and tag are created. You should push them to GitHub:

```console
# git push origin master
# git push --tag origin master
```

The packages should be building at https://build.opensuse.org/project/show/systemsmanagement:Uyuni:healthcheck

### 2. Release the new version

In order to release a new stable version from https://build.opensuse.org/project/show/systemsmanagement:Uyuni:healthcheck to https://build.opensuse.org/project/show/systemsmanagement:Uyuni:healthcheck:Stable, we need to run "osc release" command:

```console
# osc release systemsmanagement:Uyuni:healthcheck
```

This way, we get the binaries and containers images from "systemsmanagement:Uyuni:healthcheck" copied to "systemsmanagement:Uyuni:healthcheck :Stable"