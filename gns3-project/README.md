# GNS3 Project File (`Network Security with Multi-Vendor Firewalls`)

Portable GNS3 topology file (`.gns3`, `256 KB`) for the **47-node multi-vendor network security lab**.

> **Note:** Large VM disk images (`.qcow2`, `.vmdk`, `.nvram`, IOU binaries) are excluded from GitHub.

## How to Open
1. Import your own licensed/lab images in GNS3 (`FGT-HQ-1/2` FortiOS 7.0.9, `PA-VM1` PAN-OS 10.1.0, `ISRv1` 16.12.5, Cisco IOU L2/L3, Windows Server 2022, Windows 10 x64).
2. Open GNS3 → **File → Open Project** → `Network Security with Multi-Vendor Firewalls.gns3`.
3. Update local VMware `.vmx` paths for `WinServer`/`Win10` if your storage path differs.
4. Reference sanitized startup configs under [`../configs/`](../configs/).
