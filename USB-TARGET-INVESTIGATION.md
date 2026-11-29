# USB installation target investigation

This fork was inspected at upstream commit `5fddc5d025db2562bcfac42d4c1b508936ccfac8` (9.2.13). It does not include a USB-enabling code patch: current `Proxmox/Sys/Block.pm` does not reject disks based on USB transport or the removable flag. A separate USB disk can be eligible if it passes the other disk checks. This is a source-code finding, not a successful installation test.

The current enumeration excludes optical devices and disks reporting `ID_FS_TYPE=iso9660`. Upstream commit `2f4aa276e9c70a89da0996a0b855c1743426fd2f` added the ISO9660 exclusion in 2019 specifically to avoid offering the installer USB as a target. A separate target containing an ISO9660 signature may also be excluded. Removing this check alone could expose installation media for destructive selection; it is intentionally retained, as are existing disk validation and destructive-write behavior.

The historical changelog also mentions a removable-flag check on older kernels; the current enumeration no longer uses such a check. This investigation does not establish when every older release changed or guarantee media exclusion for every boot configuration.

No ISO was built and no installer, virtual-machine, or physical-device test was performed. Before using or modifying an installer, test on disposable devices with verified backups. Installing destroys data on selected target disks. A future change to permit an ISO9660-bearing target would first need reliable identification of the active installer medium, including partitions and layered devices, and integration tests proving that medium cannot be selected or wiped across supported boot modes.
