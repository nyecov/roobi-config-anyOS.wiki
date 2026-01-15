# Hardware Profile Reference

Roobi uses specific unique identifiers (e.g., `ps009`) to identify the connected hardware board during installation.

| Profile ID | Likely Device | Architecture | Install Logic |
| :--- | :--- | :--- | :--- |
| **`ps009`** | **Radxa Rock 5 ITX** | **ARM (RK3588)** | **Firmware First**: Requires `before.sh` to flash SPI bootloader (U-Boot) before writing the OS image. |
| **`ps006`** | **x86 Device** (e.g. Palmshell) | **x86_64** | **Image + Resize**: Uses standard UEFI boot. Scripts (`after.sh`) focus on resizing partitions (NTFS/Ext4) or injecting drivers. |
| **`ps010`** | **x86 Device** (Revision?) | **x86_64** | Same as `ps006`. |
| **`ps002`** | **x86 Device** (Legacy?) | **x86_64** | Same as `ps006`. |
