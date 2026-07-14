# Dual GPU Passthrough on Proxmox (iGPU + dGPU, simultaneous)
 
Notes for running **two VMs with two GPUs passed through at the same time** on a single Proxmox host — one Windows 11 VM with a discrete GPU, one Linux VM with the Intel iGPU.
 
> All credits go to the original author: [Proxmox Forum — Notes to make double GPU passthrough work (iGPU Linux, Radeon Win11)](https://forum.proxmox.com/threads/notes-to-make-double-gpu-passtrough-works-igpu-linux-radeon-win11.136444/)
 
## System Configuration
 
| Component | Spec |
|---|---|
| CPU | Intel Core i5-12400 (Alder Lake) |
| Discrete GPU | Radeon 6400, low profile (RDNA2) |
| RAM | 32GB DDR4 |
| Motherboard | MSI PRO B760M D4 |
 
**Result:** 2 VMs, 2 GPUs passed through simultaneously, both fully working:
- Windows 11 + Radeon 6400
- Lubuntu 23.10 + Intel UHD 730 (iGPU)
## Key Findings
 
### 1. No VBIOS/ROM extraction needed
Neither GPU required a dumped VBIOS ROM file (`romfile=`) for passthrough to work — this applied to both the UHD 730 and the Radeon 6400 on this hardware.
 
### 2. Resizable BAR must be disabled (mandatory for the dGPU)
To get the Radeon 6400 passthrough working correctly in the Windows 11 VM, **Resizable BAR must be disabled in the host BIOS**. This was confirmed through repeated testing: with Resizable BAR enabled, the Windows 11 VM would boot at low resolution and the Radeon driver would fail to load entirely.
 
### 3. Double-check PCI IDs first
Always confirm your exact PCI IDs before editing config files:
```bash
lspci -nnk
```
See `lspci_output.txt` (linked below) for a reference example output.
 
## Configuration Files
 
### `/etc/default/grub`
> Tested as fully working: full passthrough with UEFI, Lubuntu, and the `i440fx` machine type.
 
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on iommu=pt pcie_acs_override=downstream,multifunction initcall_blacklist=sysfb_init"
```
 
### `/etc/modprobe.d/vfio.conf`
Add your own PCI IDs to the list below. Get them via `lspci -nn`, e.g.:
```
00:02.0 VGA compatible controller [0300]: Intel Corporation CometLake-S GT2 [UHD Graphics 630] [8086:9bc8] (rev 03)
```
 
```
options vfio-pci ids=8086:4682,8086:7a50,8086:7a60,8086:7a62,1002:743f,1002:1478,1002:1479,1002:ab28,15b7:5002 disable_vga=1
options vfio_iommu_type1 allow_unsafe_interrupts=1
options kvm ignore_msrs=1
softdep i915 pre: vfio-pci
```
 
### `/etc/modprobe.d/pve-blacklist.conf`
> This file contains a list of modules which are not supported by Proxmox VE.
 
```
# nvidiafb see bugreport https://bugzilla.proxmox.com/show_bug.cgi?id=701
blacklist nvidiafb
blacklist radeon
blacklist amdgpu
blacklist nouveau
blacklist nvidia
blacklist nvidia-gpu
blacklist snd_hda_intel
blacklist snd_hda_codec_hdmi
blacklist snd_sof_pci_intel_tgl
blacklist snd_soc_avs
blacklist i915
blacklist xhci_hcd
blacklist mei_me
blacklist xhci_pci
#blacklist ahci
# ACHI removal stops HDD / SSD detection
```
 
### `/etc/modules`
```
vfio
vfio_iommu_type1
vfio_pci
vfio_virqfd
```
 
## Applying the Configuration
 
After editing the files above, apply the changes with:
```bash
update-initramfs -k all -u && update-grub
```
 
## VM Configuration Reference
 
Refer to the extensively tested VM config files:
- `proxmox_vm_cfg_linux.txt`
- `proxmox_vm_cfg_win11.txt`
**Important:** to get working GPU passthrough **with HDMI audio**, the VM machine type must be **`i440fx`**, not `q35`.
 
## Other Info (Not Used in Final Working Config)
 
### Reading the iGPU ROM
This approach did **not** work with the Intel UHD 730, but did work with the Intel UHD 630:
 
```bash
cd /sys/bus/pci/devices/0000:00:02.0
echo 1 > rom
cat rom > /usr/share/kvm/igpu_uhd730.bin
echo 0 > rom
```
 
If usable, the ROM file would be referenced in the VM config like this:
```
hostpci0: 00:02,x-vga=on,romfile=igpu_uhd630.bin
```
 
## Reference Files
 
- [lspci_output.txt](https://github.com/user-attachments/files/29990141/lspci_output.txt)
- [proxmox_vm_cfg_win11.txt](https://github.com/user-attachments/files/29990142/proxmox_vm_cfg_win11.txt)
- [proxmox_vm_cfg_linux.txt](https://github.com/user-attachments/files/29990143/proxmox_vm_cfg_linux.txt)
 