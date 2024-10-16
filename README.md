
# Mali G78AE userspace libraries

Userspace libraries implement next open APIs:
- EGL 1.5
- GLES 1.1
- GLES 2.0
- GLES 3.2
- OpenCL 3.0
- Vulkan 1.3
- GBM 22.3

Built with:
- gcc: 13.3.0
- glibc: 34
- arch: aarch64

All libraries are built with --filter option to libMali.so.
Applications linked to provided libraries will have proper NEEDED entries in the dynamic ELF section.
This allows to run application with another API implementation in runtime without rebuild, e.g. Mesa.

# Versioning

Git repository branch name matches kbase driver and arbitration kernel modules version, to be used in correspondence with each other.
See:
https://developer.arm.com/downloads/-/mali-drivers/valhall-kernel
https://developer.arm.com/downloads/-/mali-drivers/mali-gpus-arbitration-reference-code

For instance:
- branch: r51p0-00eac0-1
- kbase driver: VX504X08X-SW-99002-r51p0-00eac0.tar
- arbitration modules: VX501X08X-SW-99007-r51p0-00eac0.tar

# Windowing systems

Userspace library supports next EGL 1.5 windowing systems accessible through appropriate extensions:
- GBM: EGL_KHR_platform_gbm
- Wayland: EGL_EXT_platform_wayland

EGL 1.4 is built with "fbdev" as default EGL backed.

No automatic runtime windowing system detection is implemented.

Wayland applications require to explicitly use EGL 1.5 or EGL 1.4 with EGL_EXT_platform_wayland extension.

## Package content

```
|-- EULA      - End user licence agreement
|-- README.md - This file
|-- lib
    |-- libEGL.so*
    |-- libGLESv1_CM.so*
    |-- libGLESv2.so*
    |-- libOpenCL.so*
    |-- libgbm.so*
    |-- libmali.so*
```
