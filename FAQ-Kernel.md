# SynoCommunity packages Kernel specific FAQ

## Packaging
### `synocli-kernel`
A package called `synocli-kernel` provides lower-level USB helpers and scripts to help upon module loading and unloading.  This package should normally be a hard dependency to any other kernel module related package.  To do so in `spk/<package>/Makefile` should include `SPK_DEPENDS = synocli-kernel` variable.

### `synokernel-usbserial`
This is a basic simple kernel module package.  As all its dependencies are within the kernel itself it does not provide any `cross/*` (i.e. `DEPENDS =` is empty).

## Configuration

Kernel dependency usage is called using `REQUIRE_KERNEL = 1`.
Automated building of modules is done through `REQUIRE_KERNEL_MODULE` such as:
```
REQUIRE_KERNEL_MODULE  = CONFIG_USB_SERIAL_OPTION:drivers/usb/serial:usbserial
REQUIRE_KERNEL_MODULE += CONFIG_USB_SERIAL_CH341:drivers/usb/serial:ch341
...
```
Each configuration option formed of 3x sub-variables:
1. Kernel configuration option
2. Kernel directory tree where this module is located
3. Actual module name (ending `.ko` omited)

When `REQUIRE_KERNEL_MODULE` is not empty, kernel modules ends-up being compiled & installed by `spksrc.kernel.mk` spksrc framework makefile helper.  The installation located reflects the default installation path normally used under `install/var/packages/synokernel-usbserial/target/lib/` under a sub-directory modules with corresponding kernel version (i.e. equivalent to `uname -r` on NAS) such as : 
```
modules
└── 4.4.59+
    └── kernel
        └── drivers
            └── usb
                ├── class
                │   └── cdc-acm.ko
                └── serial
                    ├── ch341.ko
                    ├── cp210x.ko
                    ├── ...
```

