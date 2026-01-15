# OS Configuration Guide

This guide explains how to construct an OS-specific JSON file (e.g., `Armbian_24.8.2_minimal.json`). This file instructs the Roobi installer on how to download, verify, and install an operating system.

## UUID Format
The `uuid` field in both `list.json` and the OS configuration JSON files uses a specific format:
*   **Format**: Standard UUID (Universally Unique Identifier) **without hyphens**.
*   **Length**: 32 hexadecimal characters.
*   **Example**: 
    *   Standard UUID: `26cbf15b-3066-431d-8641-8809b7468fae`
    *   Roobi UUID: `26cbf15b3066431d86418809b7468fae`

To generate a valid UUID, you can use [uuidgenerator.net](https://www.uuidgenerator.net/) (choose Version 4) and then remove all `-` characters.

## Root Object Elements
Below are the key elements required in the root of your JSON file.

| Key | Type | Description |
| :--- | :--- | :--- |
| `script_version` | String | Fixed at `"1"`. |
| `uuid` | String | Unique identifier. **Must match** the UUID defined in the master `list.json`. |
| `name` | String | Display name (e.g., "Armbian Bookworm CLI"). |
| `version` | String | Version string (e.g., "24.8.2"). |
| `author` | String | Maintainer name (e.g., "Armbian"). |
| `date` | String | Release date (`YYYY-MM-DD`). |
| `img` | String | URL to a logo/icon (SVG or PNG). |
| `description` | Object | Localized descriptions (keys: `"en"`, `"zh-CN"`). |
| `download` | Array | List of files to download (OS image + scripts). |
| `scripts` | Array | Installation execution logic. |

## Download Object (`download`)
Each item in the `download` array represents a resource (OS image, script, firmware) to be downloaded.

| Key | Type | Description |
| :--- | :--- | :--- |
| `file_name` | String | Local filename to save as (e.g., `install.img.xz`). |
| `size` | Number | File size in bytes (used for progress calculation). |
| `urls` | Array | List of download mirrors. |
| `md5` | String | MD5 checksum for **Integrity** verification. |
| `sig` | String | (Optional) Base64 signature for **Authenticity** verification. |

### Common Downloadable Resources
1.  **Lifecycle Scripts** (`before.sh`/`after.sh`): Execute before or after the main image write.
2.  **Installation Tools** (`fast_flash_spi.py`): Helpers used by lifecycle scripts.
3.  **Firmware Images** (`spi_image.xz`): Bootloader binaries for the board itself.
4.  **System Packages** (`*.deb`): U-Boot packages to install into the target system.

## Scripts Object (`scripts`)
Defines the installation procedure.

| Key | Type | Description |
| :--- | :--- | :--- |
| `type` | String | Usually `"auto"` (Roobi handles writing automatically). |
| `text` | String | Command text, usually `"start"`. |
| `size` | Number | **Install Size (Uncompressed)**. Exact size in bytes of the OS on disk after installation. Used to check disk capacity. |
