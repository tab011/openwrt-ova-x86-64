# OpenWRT v25.12.3 x86_64 OVA

Pre-built OpenWRT v25.12.3 (latest stable) OVA image for x86_64 virtualization.

## Quick Start

Download the OVA from [Releases](../../releases) and import into your hypervisor:

- **VMware vSphere/Workstation/Fusion**: File → Import OVF Template
- **VirtualBox**: File → Import Appliance
- **Proxmox/KVM**: See instructions below

## What's Included

- **OpenWRT v25.12.3** x86_64 kernel and rootfs (ext4)
- **VMDK disk image** (23MB compressed, 512MB virtual disk)
- **OVF descriptor** for hypervisor compatibility
- **Pre-configured hardware**: 2 vCPU, 512MB RAM, 1 network adapter

## Build Process

This OVA was built using the following process. To reproduce it locally:

### Prerequisites

```bash
# macOS
brew install qemu

# Linux (Debian/Ubuntu)
sudo apt install qemu-utils

# Linux (RHEL/CentOS)
sudo yum install qemu-img
```

### Step 1: Download OpenWRT Image

```bash
wget https://downloads.openwrt.org/releases/25.12.3/targets/x86/64/openwrt-25.12.3-x86-64-generic-ext4-rootfs.img.gz
gunzip openwrt-25.12.3-x86-64-generic-ext4-rootfs.img.gz
```

### Step 2: Convert to VMDK Format

```bash
qemu-img convert -f raw -O vmdk openwrt-25.12.3-x86-64-generic-ext4-rootfs.img openwrt-25-x86-64.vmdk
```

### Step 3: Create OVA Archive

The OVF descriptor defines hardware specs. Package both files:

```bash
tar -cvf openwrt-25-x86-64.ova openwrt-25.ovf openwrt-25-x86-64.vmdk
```

## Importing the OVA

### VMware vSphere / Workstation / Fusion

1. Open VMware
2. File → Import OVF Template → Select `openwrt-25-x86-64.ova`
3. Configure storage location and network settings
4. Power on

### VirtualBox

1. File → Import Appliance → Select `openwrt-25-x86-64.ova`
2. Review settings (adjust CPU/RAM if needed)
3. Click Import
4. Start VM

### Proxmox

```bash
# Upload OVA to Proxmox node, then import
qm importdisk 100 openwrt-25-x86-64.ova local-lvm
```

### KVM/QEMU

```bash
# Extract VMDK from OVA first
tar -xvf openwrt-25-x86-64.ova openwrt-25-x86-64.vmdk

# Convert to QCOW2 (optional)
qemu-img convert -f vmdk -O qcow2 openwrt-25-x86-64.vmdk openwrt-25-x86-64.qcow2

# Launch VM
qemu-system-x86_64 \
  -hda openwrt-25-x86-64.qcow2 \
  -m 512 \
  -smp 2 \
  -net nic \
  -net user,hostfwd=tcp::2222-:22
```

## First Boot

1. VM boots to OpenWRT login prompt
2. Login as **root** (no password set by default)
3. **Immediately set a root password:**
   ```bash
   passwd
   ```
4. Access the LuCI web interface at: `http://192.168.1.1`

## Configuration

### LuCI Web UI (Recommended)

- Open `http://<your-vm-ip>`
- Configure WAN/LAN settings
- Enable WiFi
- Adjust firewall rules
- Install packages

### Command Line

```bash
# View current network config
cat /etc/config/network

# Edit network config
vi /etc/config/network

# Restart networking
service network restart

# View IP addresses
ip addr

# Install packages
opkg update
opkg install <package-name>
```

## Hardware Specifications

Default values—adjust in hypervisor settings or OVF before import:

| Resource | Default | Minimum | Recommended |
|----------|---------|---------|-------------|
| vCPU | 2 | 1 | 2-4 |
| RAM | 512 MB | 256 MB | 512 MB - 1 GB |
| Disk | 512 MB | 256 MB | 512 MB - 2 GB |

## Troubleshooting

### VM won't boot
- Ensure virtualization is enabled in BIOS
- Check hypervisor compatibility with x86_64
- Try with more RAM (1GB instead of 512MB)

### No network connectivity
- Check OVF network adapter configuration
- Verify hypervisor network settings
- Login and run `ip addr` to see interface status

### Lost root password
- Boot with kernel parameter: `init=/bin/sh`
- Remount filesystem as RW: `mount -o remount,rw /`
- Reset password: `passwd`

## Resources

- **OpenWRT Official Docs**: https://openwrt.org/docs
- **x86 Installation Guide**: https://openwrt.org/docs/guide-user/installation/openwrt_x86
- **LuCI Web Interface**: https://github.com/openwrt/luci
- **Package Repository**: https://opkg.openwrt.org/

## Build Information

- **Built**: May 6, 2026
- **OpenWRT Version**: 25.12.3 (latest stable)
- **Architecture**: x86_64
- **Image Type**: ext4 rootfs
- **OVA Format**: VMDK with OVF descriptor

## License

OpenWRT is licensed under the GPL. See https://openwrt.org/ for details.

## Notes

- This is a fresh OpenWRT install with no additional packages pre-installed
- All standard OpenWRT tools available via `opkg`
- DHCP is enabled on the LAN interface by default
- WAN is configured for DHCP (modify for your network)
- Disk space increases automatically on first boot (sparse image)
