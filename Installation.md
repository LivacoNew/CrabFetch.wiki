How to install CrabFetch. 

# Dependencies
## Operating System
**CrabFetch only works in Linux.** Any other operating system is not supported for the time being.  
This is simply due to how CrabFetch gets information, it relies heavily on Linux's architecture.

## Mount Module
If you wish to use the `mounts` module, you will require the `df` command. Typically, this is already included as a part of GNU's core utilities.  
To check it's installed, simply open a terminal and run it. Anything that isn't a "command not found" means it's installed.

## GPU Module 
There are two ways to get GPU info. For each you'll require either;
- `glxinfo` for the "glxinfo" method.
- `pciutils` for the "pcisysfile" method.

### glxinfo
glxinfo is typically included as a part of the `mesa-utils` package. Check with your own distro.
To verify if it's installed, just like df run it in your terminal and as long as it doesn't give a "command not found" your fine.
### pciutils 
pciutils itself isn't *technically* needed, it's simply to get the `pci.ids` file it includes.
Simply check if the `pciutils` package is installed. Once again check with your own distro as it may call the package something else.