# Preface

This document maps the ROCmInfo Snap's packaging architecture to its canonical implementation files and upstream project. Consult those sources for exact versions and operational instructions.

IMPORTANT: Read the `.kb/agents.md` file.


# Concepts

## Packaging flow

[`snap/snapcraft.yaml`](../snap/snapcraft.yaml) is the source of truth for snap metadata, build inputs, staged files, supported architectures, runtime commands, environment, GPU extension, and plugs. Its `rocminfo` part fetches the pinned [upstream ROCmInfo](https://github.com/ROCm/rocm-systems) revision, builds with `cmake`, and stages the `rocminfo` and `rocm_agent_enumerator` executables and their ROCm libraries.

The snap consumes ROCm runtime libraries from the `rocm-inference` content snap via the `rocm` content plug. It uses strict confinement and the GPU extension for host GPU integration; review changes to plugs and library handling against the runtime needs.

## Project entry points

- [README](../README.md) - Project purpose, install entry point, CI, and Snap Store links.
- [CONTRIBUTING](../CONTRIBUTING.md) and [`justfile`](../justfile) - Development setup, hooks, and build recipes. Follow these for commands rather than duplicating them here.
- [Upstream README](https://rocm.docs.amd.com/projects/rocminfo/en/latest/index.html) - ROCmInfo usage and behavior; this repository packages upstream rather than maintaining a separate implementation.
