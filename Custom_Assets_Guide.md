# Custom Assets & Repository Structure

To create a robust custom OS source that persists even if official servers disappear, this repository adopts a self-contained structure.

## Directory Structure

### 1. `customList/list.json`
The entry point. This is the URL provided to the Roobi custom source settings. It acts as a catalog pointing to individual OS JSON files.

### 2. `customList/assets/` (The "Warehouse")
This folder hosts all the necessary scripts and binaries to ensure a totally offline-capable installation logic.

*   **`customList/assets/linux/`** (ARM):
    *   `before.sh`: Pre-install logic (e.g., flashing SPI ROM).
    *   `fast_flash_spi.py`: Tool to write firmware.
    *   `spi_image.xz`: The actual bootloader firmware binary.
    *   `*.deb`: U-Boot packages required to update the board.
*   **`customList/assets/windows/`**:
    *   `after.sh`: Post-install partition resizing script.
*   **`customList/assets/openwrt/`**:
    *   `after.sh`: Post-install resizing script (includes specific `resize2fs` logic).
*   **`customList/assets/linux_x86/`**:
    *   `after.sh`: Post-install script for driver injection (e.g., `btusb.ko`).
*   **Common**:
    *   `pic/*.svg`: OS logos/icons.

### 3. `customList/study/` (The "Classroom")
Contains `.verbose` and `.md` files explaining the assets.
*   **Purpose**: Human-readable explanations of every script and binary.
*   **Naming**: `[original_filename].verbose`

### 4. `customList/*.json` (The "Blueprints")
These files define *how* to combine the **assets** and the **Main OS Image** to perform a complete installation.

## Shared Utilities Guide

### Linux ARM (e.g., Rock 5 ITX)
*   **Logic**: "Firmware First". Requires updating the board's internal SPI flash.
*   **Files**: `before.sh`, `fast_flash_spi.py`, `spi_image.xz`, `*.deb`.
*   **Reuse**: Text files are identical across Ubuntu, Armbian, and Debian for the same board (`ps009`).

### Linux x86 (e.g., `ps006`)
*   **Logic**: "Image + Injection". Does *not* use SPI flashing.
*   **Files**: `after.sh`.
*   **Usage**: Often used for **Driver Injection** (e.g., copying a missing `btusb.ko` kernel module).

### Windows x86
*   **Logic**: "Image + Resize".
*   **Files**: `after.sh` (using `ntfsresize`).
*   **Warning**: Do **not** copy Linux utility dependencies (like `before.sh`) into a Windows configuration.

### OpenWrt x86
*   **Logic**: "Unique Resizing".
*   **Files**: `after.sh` (using `fdisk` delete + `resize2fs`).
