# Xiaomi 15 Pro (haotian) prebuilt kernel artifacts

Runtime artifacts are extracted as one coherent set from
`OS3.0.302.0.WOBCNXM`:

- `kernel`: stock boot kernel
- `dtb/`: DTBs extracted from the stock vendor_boot image
- `dtbo.img`: stock DTBO partition image
- `vendor_ramdisk/`: stock vendor_boot kernel modules and load metadata
- `vendor_dlkm/`: stock vendor_dlkm modules and load metadata
- `system_dlkm/`: stock system_dlkm modules and metadata

`prebuilt_kernel_headers.tar.gz` is the build-compatible mixed-provenance
header export carried by the public haotian artifact tree. It is not claimed
to be a complete header export from the running 6.6.77 kernel. The wrapper
Makefile installs that tarball through Android's normal `headers_install`
path.

Do not mix these runtime artifacts with the older public `.301` module/DTB
set. The kernel itself is byte-identical, but DTBs and a subset of vendor
modules differ.
