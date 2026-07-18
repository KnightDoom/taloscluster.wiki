# Fix: e1000e / Intel I219-LM "Detected Hardware Unit Hang"
lspci -nn to check
## Symptom

- Proxmox host and any VMs using the affected NIC's bridge become unreachable at the same time (both host and guest — this is a physical link issue, not a VM/bridge config issue).
- Unplugging/replugging the Ethernet cable, or bouncing the switch port, restores connectivity without touching the node.
- Other devices on the same network/switch are unaffected.
- `journalctl -k` shows repeated hang messages followed by a link drop and eventual self-recovery (usually a few minutes later):

```
kernel: e1000e 0000:00:1f.6 nic0: Detected Hardware Unit Hang:
kernel: e1000e 0000:00:1f.6 nic0: Detected Hardware Unit Hang:
kernel: e1000e 0000:00:1f.6 nic0: NIC Link is Down
kernel: vmbr0: port 1(nic0) entered disabled state
kernel: e1000e 0000:00:1f.6 nic0: NIC Link is Up 1000 Mbps Full Duplex, Flow Control: None
kernel: vmbr0: port 1(nic0) entered blocking state
kernel: vmbr0: port 1(nic0) entered forwarding state
```

## Root Cause

This is a long-standing, well-documented issue with Intel's **e1000e** driver on certain onboard NIC chipsets — most commonly **I219-LM/V**, also seen on I217 and 82574L. It is not caused by cabling, switch hardware, STP, or VM/bridge configuration. It is a known interaction between:

- **PCIe Active State Power Management (ASPM)** putting the NIC into a low-power link state it fails to cleanly resume from, and/or
- **TCP Segmentation Offload (TSO/GSO/GRO)** triggering a driver-level hang on affected chipset revisions, and/or
- The driver's internal **Energy Efficient Ethernet (EEE)** handling (distinct from link-partner EEE negotiation shown by `ethtool --show-eee`).

## Identify the chip

```bash
ethtool -i <interface>
lspci -nnk -s <pci-address>
```

Confirm the driver is `e1000e` and the chipset is I219-LM/V, I217, or 82574L before applying this fix.

## Fix

Apply all three changes together — this combination resolves the vast majority of reported cases.

### 1. Disable PCIe ASPM (kernel cmdline)

Edit `/etc/default/grub` and append `pcie_aspm=off` to the existing `GRUB_CMDLINE_LINUX_DEFAULT` line (don't overwrite existing parameters — append to them):

```bash
nano /etc/default/grub
```

```
GRUB_CMDLINE_LINUX_DEFAULT="<existing params> pcie_aspm=off"
```

```bash
update-grub
```

> Proxmox nodes using `proxmox-boot-tool` instead of GRUB should edit `/etc/kernel/cmdline` instead, then run `proxmox-boot-tool refresh`. Check which applies with `proxmox-boot-tool status`.

### 2. Disable segmentation/offload features on the interface

```bash
ethtool -K <interface> tso off gso off gro off
```

Persist across reboots with a systemd unit:

```bash
cat > /etc/systemd/system/nic-offload-fix.service << 'EOF'
[Unit]
Description=Disable problematic offloads on <interface> (e1000e hang workaround)
After=network.target

[Service]
Type=oneshot
ExecStart=/sbin/ethtool -K <interface> tso off gso off gro off
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

systemctl enable --now nic-offload-fix.service
```

> If `systemctl start` fails with a "destructive transaction" error referencing an unrelated queued job (e.g. a swap unit), run `systemctl reset-failed && systemctl daemon-reload` and retry. The `ethtool` command itself can also just be run manually and takes effect immediately regardless of the unit's state.

### 3. Disable driver-level EEE

```bash
echo "options e1000e EEE=0" > /etc/modprobe.d/e1000e.conf
update-initramfs -u -k all
```

### 4. Reboot and verify

```bash
reboot
```

After reboot:

```bash
cat /proc/cmdline                     # confirm pcie_aspm=off present
dmesg | grep -i aspm                  # confirm ASPM policy applied
cat /sys/module/e1000e/parameters/EEE # confirm EEE module param took effect
ethtool -k <interface> | grep -E "tcp-segmentation|generic-segmentation|generic-receive"
```

Monitor over the following days:

```bash
journalctl -k | grep -i "hardware unit hang"
```

## Applying this fix on bare-metal Talos Linux

Talos is immutable and API-driven — there is no shell, no `/etc/modprobe.d`, no `apt`, and no direct `ethtool`/`grub` access. Everything is configured declaratively through the **machine config** and applied via `talosctl`. The three fixes above map onto Talos as follows.

### 1. PCIe ASPM off (kernel cmdline)

Add the parameter to `.machine.install.extraKernelArgs` in the machine config:

```yaml
machine:
  install:
    extraKernelArgs:
      - pcie_aspm=off
```

Apply with:

```bash
talosctl patch mc --patch '[{"op":"add","path":"/machine/install/extraKernelArgs/-","value":"pcie_aspm=off"}]' -n <node-ip>
```

This requires a reboot to take effect (kernel args are only read at boot):

```bash
talosctl reboot -n <node-ip>
```

Verify:

```bash
talosctl read /proc/cmdline -n <node-ip>
```

### 2. Disable TSO/GSO/GRO offloads

Talos does not expose a persistent `ethtool` config directly in machine config as of current versions. Options:

- **Preferred**: set it via a `KernelModule`/`sysctl`-style extension if your Talos version supports network device config in `.machine.network.interfaces` (check `talosctl get links` output and current Talos docs for supported offload keys — this has been a moving target across Talos releases, so verify against the version you're running).
- **Practical fallback**: run it manually per-boot via `talosctl` immediately after each boot until a persistent mechanism is confirmed:

```bash
talosctl ethtool -n <node-ip> -K eth0 tso off gso off gro off
```

  (Only supported if your Talos version's `talosctl` build includes ethtool passthrough — check `talosctl ethtool --help`. If unavailable, this step may need to wait for OS-level support or be handled at the switch/driver level instead.)

### 3. Disable driver-level EEE (`e1000e EEE=0`)

Kernel module parameters in Talos are set via `.machine.kernel.modules` in the machine config:

```yaml
machine:
  kernel:
    modules:
      - name: e1000e
        parameters:
          - EEE=0
```

Apply and reboot:

```bash
talosctl patch mc --patch '[{"op":"add","path":"/machine/kernel/modules","value":[{"name":"e1000e","parameters":["EEE=0"]}]}]' -n <node-ip>
talosctl reboot -n <node-ip>
```

### 4. Verify on the Talos node

```bash
talosctl dmesg -n <node-ip> | grep -i -e e1000e -e aspm -e "hardware unit hang"
talosctl get links -n <node-ip>
```

> Since Talos has no persistent shell session, ongoing monitoring is best done with `talosctl dmesg -f -n <node-ip>` (follow mode) during a suspected hang, or by shipping kernel logs to a remote syslog/Loki target configured in the machine config, since local logs don't survive a hard reset any more reliably than they did on the Proxmox host.

## Optional / secondary mitigations

Only needed if hangs persist after the above:

- **Microcode update**: `apt install intel-microcode` — some reports tie this to firmware-level PCIe power-transition bugs.
- **Reduce interrupt throttling**: `ethtool -C <interface> rx-usecs 0 tx-usecs 0`
- **Force link speed/duplex** (only if switch port is also hard-set to match): `ethtool -s <interface> speed 1000 duplex full autoneg off`
- **Dell BIOS setting**: some Dell boards expose a "Deep Sleep Control" or NIC-related power option in BIOS setup — disable if present.
- **Last resort**: replace with a discrete PCIe or USB NIC if the onboard chip's defect proves unfixable in software.