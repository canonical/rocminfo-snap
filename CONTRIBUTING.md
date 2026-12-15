# Contributing to ROCmInfo Snap

## Recommendations

### Just

The project provides [just] recipes. You can install `just` as a snap:

```shell
sudo snap install --classic just
```

Then install development dependencies with:

```shell
just setup
```

See `just` to list the recipes and `just --usage <recipe>` to get information about a recipe.

### Pre-commit

The project provides [pre-commit] hooks. Install the hooks with:

```shell
just install-hooks
```

You can also run the hooks on demand:

```shell
just pre-commit
```

## Packaging

Build the snap package:

```shell
just snap
```

The above command will create a file in the format of `rocminfo_<version>_amd64.snap`.
Install the snap:

```shell
sudo snap install --dangerous rocminfo*.snap
```

ROCmInfo uses the runtime supplied by the `rocm-inference` content snap.
Connect it after installing both snaps:

```shell
sudo snap install rocm-inference
sudo snap connect rocminfo:rocm rocm-inference:runtime
```

The snap also plugs privileged interfaces that may not auto-connect for a
locally-built snap installed with `--dangerous`. Check the current state and
connect the interfaces you need:

```shell
sudo snap connect rocminfo:kernel-module-observe
```

[pre-commit]: https://pre-commit.com/
