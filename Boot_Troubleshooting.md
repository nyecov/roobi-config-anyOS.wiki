# Boot Issues with M.2 SATA Adapters

## Symptoms
When connecting a **Radxa M.2 to 5x SATA Adapter** (or similar PCIe storage controllers) to the M.2 slot of the Rock 5 ITX, the system may fail to boot from an existing OS installed on an onboard SATA drive. Instead, it enters **RoobiOS Netinstall/Recovery mode**, acting as if no OS is installed.

## Cause
This behavior is caused by the **Boot Priority Order** defined in the Rock 5 ITX's SPI Flash bootloader (U-Boot).

1.  **Priority**: The bootloader prioritizes **PCIe (NVMe/M.2)** interfaces over **Onboard SATA**.
2.  **Detection**: The system detects the storage controller in the M.2 slot.
3.  **Boot Attempt**: It attempts to boot from the drive attached to the M.2 adapter.
4.  **Failure Chain**:
    *   If the drive on the adapter is empty or non-bootable (data only), the boot attempt fails.
    *   Instead of falling back to the Onboard SATA ports, the specific logic in the Roobi-configured U-Boot often assumes the system is in an unconfigured state and launches the **Netinstall wizard**.

## Solutions

### 1. Verification (The "Swap" Test)
To confirm this is a priority issue:
*   Physically move your bootable SSD from the onboard SATA port to one of the ports on the M.2 SATA adapter.
*   If the system boots successfully, it confirms the M.2 slot is strictly first in the boot order.

### 2. Check Drive Enumeration (UUIDs)
Accessing the M.2 adapter might shift device names (e.g., your boot drive changing from `/dev/sda` to `/dev/sdb`), causing boot config failures.
*   **Fix**: Ensure your file system table (`/etc/fstab`) and bootloader configuration (e.g., `/boot/extlinux/extlinux.conf`) use **UUIDs** instead of raw device paths.
    *   **Bad**: `root=/dev/sda1`
    *   **Good**: `root=UUID=1234-5678-9abc-def0`

### 3. Update/Configure SPI Bootloader
The standard Roobi bootloader is aggressive about entering installation mode if the primary detected/prioritized device is not bootable.
*   **Fix**: Flash a standard **Mainline/Radxa U-Boot** to the SPI Flash. Standard U-Boot implementations generally have better fallback logic ("Scan all interfaces, boot first valid") rather than defaulting to a recovery wizard upon the first failure.
