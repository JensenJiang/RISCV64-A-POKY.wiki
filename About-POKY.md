# Overview
![](https://www.yoctoproject.org/docs/2.1/yocto-project-qs/figures/yocto-environment.png)

1. Source Fetching
2. Patching
3. Configuration and Compilation
4. Package Spliting
5. Image Generation
  - do_rootfs
  - do_image

# Source Fetching
![](http://www.yoctoproject.org/docs/1.8/ref-manual/figures/source-fetching.png)

Get packages source code and do unpacking. It supports many protocols, like git and local files.

# Patching
![](http://www.yoctoproject.org/docs/1.8/ref-manual/figures/patching.png)
Apply patches provided by the user to the source code.

# Configuration and Compilation
![](http://www.yoctoproject.org/docs/1.8/ref-manual/figures/configuration-compile-autoreconf.png)

Do user specified configuration and package configuration and build(e.g., make), at last, install the package to a specified path located in the working directory in host.