# Building a Custom Bootloader
Since the default Roobi bootloader has aggressive fallback logic that breaks multi-drive setups (see **[Boot Issues with M.2 SATA Adapters](Boot_Troubleshooting)**), the ultimate fix for the "Time Capsule" is to maintain a custom fork of the Radxa BSP (Board Support Package).

*   **Official Repo**: [https://github.com/radxa-repo/bsp](https://github.com/radxa-repo/bsp)
*   **My Fork**: [https://github.com/nyecov/radxa-bsp](https://github.com/nyecov/radxa-bsp)

> **Note**: This fork exists solely to safeguard a snapshot of the working build system, ensuring that I can always rebuild the bootloader even if the official repository is changed or deleted.

---

## 1. Why Build a Custom Bootloader?
The specific issue with the default Roobi image is the `CONFIG_BOOTCOMMAND` order.
*   **Roobi Default**: Checks NVMe -> If empty, immediately triggers Netinstall.
*   **Custom Goal**: Check NVMe -> Check SATA -> Check SD -> ... -> Only trigger Netinstall if **ALL** fail.

## 2. Using the Fork (radxa-bsp)

### Step 1: Clone the Fork
Get the source code locally on a Linux machine (or WSL).
```bash
git clone https://github.com/nyecov/radxa-bsp.git
cd radxa-bsp
```

### Step 2: Identify the Config
For the Rock 5 ITX, the relevant U-Boot configuration usually resides in the `u-boot` submodule.
*   **Target Defconfig**: `configs/rock-5-itx-rk3588_defconfig` (or similar).
*   **Boot Command Logic**: Look for `bootcmd` in the common header files (e.g., `include/configs/rk3588_common.h`).

### Step 3: Modify the Boot Order
You need to ensure the standard distro boot command (`distro_bootcmd`) runs **completely** before any fallback scripts.

**Standard U-Boot Behavior:**
```c
#define BOOT_TARGET_DEVICES(func) \
    func(NVME, nvme, 0) \
    func(SCSI, scsi, 0) \  /* Ensure SCSI/SATA is here */
    func(MMC, mmc, 1) \
    func(USB, usb, 0)
```
Ensure the Roobi specific `run netinstall` (or similar) is placed **after** `run distro_bootcmd`.

### Step 4: Build
Radxa uses a wrapper script to handle the cross-compilation toolchains.

```bash
# General syntax: ./bsp u-boot <profile> <board>
./bsp u-boot rk2410 rock-5-itx
```

### Step 5: The Output
The build process will generate:
1.  **`u-boot.deb`**: A Debian package you can install on a running system (`dpkg -i u-boot.deb`).
2.  **`spi_image.img`** (or `.xz`): A raw binary you can flash directly to the SPI chip using `fast_flash_spi.py` or Maskrom mode.

## 3. Integrating into AnyRoobi
Once you have your "Golden Bootloader" (`spi_image.xz`):
1.  Place it in `roobi-config-anyOS/customList/assets/linux/`.
2.  Update your JSON Configs (e.g., `Armbian_...json`) to point the `spi_image.xz` URL to your custom asset.
3.  Now, every time you install an OS via AnyRoobi, it will flash **your** fixed bootloader instead of the broken default one.
