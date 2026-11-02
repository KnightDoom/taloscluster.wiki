backup=0,iothread=1,discard=on,ssd=1
^ disable the backup



root@pve2:~# qm config
400 not enough arguments
qm config <vmid> [OPTIONS]
root@pve2:~# qm config 102
agent: 1
balloon: 0
bios: ovmf
boot: order=scsi0;ide2;net0
cores: 10
cpu: host
description: hostpci0%3A 0000%3A00%3A02,pcie=1,x-vga=1
efidisk0: fastssd:vm-102-disk-2,efitype=4m,size=4M
hostpci0: 0000:00:02,pcie=1,x-vga=1
ide2: none,media=cdrom
machine: q35
memory: 13000
meta: creation-qemu=11.0.0,ctime=1783829398
name: talos1
net0: virtio=d8:9e:f3:31:6b:b0,bridge=vmbr0,firewall=1
numa: 0
onboot: 1
ostype: l26
scsi0: fastssd:vm-102-disk-0,backup=0,discard=on,iothread=1,size=400G,ssd=1
scsihw: virtio-scsi-single
serial0: socket
smbios1: uuid=3677d1cc-5c05-4845-aeb6-b7a85e0223b1
sockets: 1
tags: talos
vga: none
vmgenid: a7048d8b-66fb-4d5f-b85c-96f3efb2524e
root@pve2:~# 

root@pve1:~# qm config 103
agent: 1
balloon: 0
bios: ovmf
boot: order=scsi0;ide2;net0
cores: 10
cpu: host
efidisk0: local-lvm:vm-103-disk-0,efitype=4m,size=4M
hostpci0: 0000:00:02,pcie=1,x-vga=1
ide2: none,media=cdrom
machine: q35
memory: 12500
meta: creation-qemu=11.0.2,ctime=1783898658
name: talos2
net0: virtio=d8:9e:f3:31:6b:b1,bridge=vmbr0,firewall=1
numa: 0
onboot: 1
ostype: l26
scsi0: fastssd:vm-103-disk-0,backup=0,discard=on,iothread=1,size=400G,ssd=1
scsihw: virtio-scsi-single
serial0: socket
smbios1: uuid=b240a4fe-dabe-4bf4-ba3d-43a5423da33a
sockets: 1
tags: talos
vga: serial0
vmgenid: 364ef4a7-6541-4010-bd51-2c819d6b81d2
root@pve1:~# 


root@pve3:~# qm config 101
agent: 1
balloon: 0
bios: ovmf
boot: order=scsi0;ide2
cores: 10
cpu: host
cpuunits: 2000
efidisk0: local-lvm:vm-101-disk-1,efitype=4m,size=4M
hostpci0: 0000:00:02,pcie=1,x-vga=1
ide2: none,media=cdrom
machine: q35
memory: 60000
meta: creation-qemu=8.1.5,ctime=1734242213
name: talos0
net0: virtio=b8:88:e3:5f:f2:95,bridge=vmbr0,firewall=1
numa: 0
onboot: 1
ostype: l26
scsi0: local-lvm:vm-101-disk-2,discard=on,iothread=1,size=400G,ssd=1
scsi1: slowhdd:vm-101-disk-0,iothread=1,size=400G
scsihw: virtio-scsi-single
serial0: socket
smbios1: uuid=1ecd572d-a839-4f04-9a96-2115e7869a94
sockets: 1
spice_enhancements: videostreaming=all
tags: talos
vga: serial0
vmgenid: c8381cb1-6ab7-4c7e-867a-0740c0770693
root@pve3:~# 

