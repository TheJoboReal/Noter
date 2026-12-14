---
tags:
  - lecture-slide
  - uni
course: Linux Querks
lecture: null
date: 2026-12-11
---

#### Definition
To run ubuntu in a distrobox on nixos and run binaries or appimages inside the container, the distrobox must be installed as follows:

```bash
distrobox create \
  --name ubuntu-appimage-test \
  --image ubuntu:24.04 \
  --volume /nix/store:/nix/store:ro \
  --volume /run/binfmt:/run/binfmt:ro
```