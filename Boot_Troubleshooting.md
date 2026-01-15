# Boot Priority Issue with M.2 SATA Adapters

## Symptoms
When connecting a **Radxa M.2 to 5x SATA Adapter** (or similar PCIe storage controllers) to the M.2 slot of the Rock 5 ITX, the system ignores the working OS installed on the Onboard SATA drive.

Instead of booting your OS, the system **enters RoobiOS Netinstall/Recovery mode**, acting as if the system is completely empty/unconfigured.

## Cause
This is not a system failure, but rather a conflict between the **Device Boot Priority** and the specific behavior of the **Roobi U-Boot bootloader**.

1.  **Hardware Priority**: The Rock 5 ITX hardware path prioritizes the **M.2 Slot (PCIe)** over the **Onboard SATA Ports**.
2.  **The Hijack**: The bootloader detects your M.2 Adapter and the drives attached to it *first*.
3.  **Aggressive Logic**:
    *   The bootloader tries to boot from this "First Detected" drive (your M.2 data drive).
    *   Since this drive contains no OS (or just data), the boot attempt fails.
    *   **The Problem**: Instead of gracefully failing over to the next device (your Onboard SATA drive), the Roobi-configured bootloader assumes that **"First Boot Device Empty" = "New System Installation Needed"**.
    *   It immediately defaults to the Netinstall/Recovery wizard, never giving your actual OS drive a chance to boot.

## Solutions

### 1. Verification (The "Swap" Test)
To confirm this is a priority issue:
*   Physically move your bootable SSD from the onboard SATA port to one of the ports on the M.2 SATA adapter.
*   If the system boots successfully, it confirms the M.2 slot is strictly first in the boot order and the OS itself is fine.

### 2. Check Drive Enumeration (UUIDs)
Accessing the M.2 adapter might shift device names (e.g., your boot drive changing from `/dev/sda` to `/dev/sdb`), causing boot config failures.
*   **Fix**: Ensure your file system table (`/etc/fstab`) and bootloader configuration (e.g., `/boot/extlinux/extlinux.conf`) use **UUIDs** instead of raw device paths.
    *   **Bad**: `root=/dev/sda1`
    *   **Good**: `root=UUID=1234-5678-9abc-def0`

### 3. Update/Configure SPI Bootloader (Recommended)
The standard Roobi bootloader is too aggressive for multi-drive setups.
*   **Fix**: Flash a standard **Mainline/Radxa U-Boot** to the SPI Flash.
*   **Why**: Standard U-Boot implementations use standard fallback logic: "Scan M.2 (Fail) -> Scan SATA (Success!) -> Boot". They do not force a recovery wizard just because the first drive is empty.
*   **How-To**: See the **[Building a Custom Bootloader](Advanced_Bootloader_Build)** guide for full instructions on creating a fixed binary.
