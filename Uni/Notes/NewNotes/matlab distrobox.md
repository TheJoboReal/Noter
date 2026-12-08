---
tags:
  - lecture-slide
  - uni
course: Linux Querks
lecture: null
date: 2026-12-08
---
#### Definition
To run matlab on NixOS we use [this](https://github.com/hkn-alp/matlab-distrobox) distrobox setup.

### Maintenance 
* Add Toolbox
```bash
distrobox enter astro -- sudo /usr/local/bin/mpm install \
  --release=R2026b \
  --destination=/opt/apps/matlab/R2026b \
  --products="Simulink Aerospace_Toolbox Control_System_Toolbox"
```

* Rebuild Container without downloading matlab
```bash
distrobox stop -Y astro && distrobox rm -f astro
./setup-matlab   # Answer 'n' at the mpm prompt to reuse existing binaries
```

* Uninstall
```bash
./setup-matlab uninstall
```