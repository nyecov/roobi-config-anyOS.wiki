# AnyRoobi: Radxa ROCK 5 ITX Knowledge Base

This wiki page synthesizes key technical information for the **Radxa ROCK 5 ITX**, extracted from official documentation backups. It serves as a central reference for hardware layout, usage, and development.

---

## 1. Hardware Overview
The ROCK 5 ITX is a high-performance Thin-ITX motherboard based on the **Rockchip RK3588** SoC. It is designed for workstations, NAS, and high-end media players.

### Key Components
*   **SoC**: Rockchip RK3588 (4x A76 @ 2.4GHz, 4x A55 @ 1.8GHz).
*   **GPU**: ARM Mali-G610 MC4.
*   **NPU**: 6 TOPS performance for AI applications.
*   **Memory**: LPDDR4x (Various capacities).
*   **Storage**: MicroSD, M.2 NVMe, eMMC, SATA 3.0.

---

## 2. Hardware Layout & Interfaces

### Internal Connectors
| Interface | Type/Spacing | Notes |
| :--- | :--- | :--- |
| **TP (Touch Panel)** | 0.5 mm | Supports I2C6 bus. |
| **LCD0 (MIPI DSI)** | 0.3 mm | 4-lane MIPI D-PHY TX. Compatible with FH35C-39S. |
| **Camera (CAM0/1)** | 0.3 mm | 4-lane MIPI CSI. Supports I2C3/I2C7. |
| **SATA PORT** | Standard | Dual SATA 3.0 support. |
| **SATA Power** | 2.54 mm | Floppy-style power header (12V/5V). |
| **M.2 M-KEY** | PCIe 3.0 x4 | For high-speed NVMe SSDs. |
| **M.2 E-KEY** | PCIe 2.1/SATA/USB | For WiFi/BT modules. |
| **F_USB** | 2.54 mm | Front panel USB 2.0 header. |
| **DEBUG UART** | 2.54 mm | UART2 (RX/TX/GND). |

### External I/O
*   **HDMI**: Dual HDMI output support.
*   **Ethernet**: Dual Gigabit Ethernet (PoE support via header).
*   **USB**: USB 3.0 and USB 2.0 ports.
*   **Audio**: SPDIF and 3.5mm Headphone/Mic headers.

---

## 3. Power Supply Options
The board is highly versatile regarding power:
1.  **12V DC Jack**: Standard 5.5/2.1mm power adapter.
2.  **ATX Power**: 24-pin ATX connector (standard PC power supply).
3.  **PoE (Power over Ethernet)**: Supported via the 10-pin PoE header and a compatible HAT/Module.

---

## 4. Usage & Software Configuration

### Booting & Installation
*   **Boot Media**: Supports booting from MicroSD, eMMC, or NVMe SSD.
*   **Manual Recovery**: The **RECOVERY** pin (2.54mm header) is used to enter Maskrom mode for low-level flashing.
*   **Clearing SPI Flash**: 
    *   If the system boots: Use `rsetup` -> System Maintenance -> Erase SPI Bootloader.
    *   If the system is bricked: Use the Maskrom method via USB.

### Advanced Features
*   **GPU Drivers**: Supports switching between different GPU drivers for performance or compatibility.
*   **NPU (RKNN)**: Requires the RKNN toolkit for hardware-accelerated AI inference (YOLO, DeepSeek-R1, etc.).
*   **GPIO**: Managed via `libgpiod` or the `rsetup` utility.

---

## 5. Development Guide

### Building Firmware (bsp)
Radxa provides the `bsp` tool for building U-Boot and Kernel.
*   **Profile**: For ROCK 5 ITX, the build profile is typically **`rk2410`**.
*   **Command**: `./bsp u-boot rk2410 rock-5-itx`
*   **Output**: Generates `.deb` packages for easy installation on the board.

### Building OS Images (rsdk)
The `rsdk` (Radxa Software Development Kit) tool allows for full OS image customization.
*   **Environment**: Best run in a Docker/Podman container (Ubuntu/Debian host).
*   **Usage**: `rsdk-build` selects mirrors, packages, and desktop environments (KDE, XFCE, etc.) to generate a custom `.img.xz`.

---

## 6. Project Documentation
*   **[OS Configuration Guide](OS_Configuration_Guide)**: Learn how to edit JSON files, generate UUIDs, and configure downloads.
*   **[Custom Assets & Structure](Custom_Assets_Guide)**: Understanding the `assets` folder, shared utilities check (ARM vs x86), and the repo layout.
*   **[Hardware Profiles](Hardware_Profiles)**: Reference for Roobi Device IDs (`ps009`, `ps006`, etc.).
*   **[External References](External_References)**: Links to OpenWrt, Armbian, and Radxa documentation.

## 7. Troubleshooting
*   **[Boot Issues with M.2 SATA Adapters](Boot_Troubleshooting)**: Solutions for when the system fails to boot (Netinstall loop) with an M.2 expansion card installed.

## 9. Advanced Topics
*   **[Building a Custom Bootloader](Advanced_Bootloader_Build)**: Guide to using the forked Radxa BSP to compile a custom U-Boot that fixes boot priority issues.


