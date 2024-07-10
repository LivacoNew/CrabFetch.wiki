**Table of Contents**
- [Operating System](https://github.com/LivacoNew/CrabFetch/wiki/Dependencies#operating-system)
- [GPU Module](https://github.com/LivacoNew/CrabFetch/wiki/Dependencies#gpu-module)
- [Music Module](https://github.com/LivacoNew/CrabFetch/wiki/Dependencies#glxinfo)
- [Packages (rpm/dnf Only)](https://github.com/LivacoNew/CrabFetch/wiki/Dependencies#packages-rpmdnf-only)


## Operating System
**CrabFetch only works in Linux.** Any other operating system will not work.  
This is simply due to how CrabFetch gets information, it relies heavily on Linux's architecture.  
  
Your OS also must use glibc, attempts to support alternate implementations such as musl are in progress but unlikely to come for a while.

## GPU Module 
There are two ways to get GPU info. For each you'll require either;
- `glxinfo` for the "glxinfo" method.
- `pciutils` for the "pcisysfile" method.
- `libdrm` for AMD users on the "pcisysfile" method.

**glxinfo**  
glxinfo is typically included as a part of the `mesa-utils` package. Check with your own distro.  
To verify if it's installed, simply run `glxinfo` in your terminal and as long as it doesn't give a "command not found" your fine.

**pciutils**  
pciutils itself isn't *technically* needed, it's simply to get the `pci.ids` file it includes.  
Simply check if the `pciutils` package is installed (it likely already is). Once again check with your own distro as it may call the package something else.

**libdrm**  
Like pciutils, libdrm isn't required by itself but is simply to get the `amdgpu.ids` file.  
Simply check if the `libdrm` package is installed (it likely already is). Check with your own distro as it may call the package something else.

## Music Module
The Music module relies on dbus, which is only available while using systemd as your init system. If your not sure, your likely using a distro that uses it as only power-user distros tend to stray from systemd.

## Packages (rpm/dnf Only)
You'll need to ensure you have `libsqlite3` as CrabFetch relies on it to search your package database. This should just be included in the `sqlite` dnf package.