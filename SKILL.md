---
name: oci-tencentos-image
description: >
  Guide and command templates for converting TencentOS Server ISO to an OCI-compatible
  qcow2 custom image on Apple Silicon using QEMU. Covers BIOS+MBR installation,
  serial console, SSH, DHCP network, cloud-init cleanup, and common post-import
  troubleshooting (iptables ghost rules, DNS, SSH exit 255, growpart, etc.).
triggers:
  - TencentOS OCI
  - TencentOS qcow2
  - ISO 转 qcow2
  - OCI 自定义镜像
  - BYOI TencentOS
  - 串口登录失败
  - iptables 幽灵规则
  - growpart NOCHANGE
  - sshd exit 255
  - OCI console no login
---

# OCI TencentOS Custom Image Skill

This skill helps convert a TencentOS Server ISO into an OCI-ready qcow2 image
and troubleshoot common failures after import.

**Full detailed guide**: `artifacts/TencentOS_to_OCI_qcow2_Guide.docx`

---

## 1. Core Workflow (Apple Silicon + QEMU)

### 1.1 Create disk & launch installer (BIOS mode)

```bash
# Create disk
qemu-img create -f qcow2 tencentos-bios.qcow2 40G

# Launch installer (force BIOS)
qemu-system-x86_64 \
  -machine type=pc,accel=tcg \
  -cpu max \
  -m 4096 \
  -smp 4 \
  -drive file=tencentos-bios.qcow2,if=ide,format=qcow2 \
  -cdrom /path/to/TencentOS-Server-*.iso \
  -boot order=d \
  -display cocoa \
  -usb -device usb-tablet \
  -name "TencentOS-BIOS"
```

**Critical during install**:
- Use Custom Partitioning
- Do **NOT** create EFI System Partition
- Prefer Standard Partition + MBR
- After install finishes, force-quit QEMU window (do not let it reboot into installer)

### 1.2 Boot from disk

```bash
qemu-system-x86_64 \
  -machine type=pc,accel=tcg \
  -cpu max -m 4096 -smp 4 \
  -drive file=tencentos-bios.qcow2,if=ide,format=qcow2 \
  -boot order=c \
  -display cocoa \
  -usb -device usb-tablet
```

### 1.3 Verify BIOS + MBR

```bash
parted -l | grep "Partition Table"   # should be msdos/dos
ls /sys/firmware/efi && echo UEFI || echo BIOS
```

### 1.4 One-shot cloud preparation script

Run this **before final poweroff**:

```bash
#!/bin/bash
set -e

# Serial console
cat >> /etc/default/grub << 'EOF'
GRUB_SERIAL_COMMAND="serial --unit=0 --speed=115200"
GRUB_TERMINAL="serial console"
EOF
sed -i 's/GRUB_CMDLINE_LINUX="/GRUB_CMDLINE_LINUX="console=tty1 console=ttyS0,115200 /' /etc/default/grub
grub2-mkconfig -o /boot/grub2/grub.cfg
systemctl enable serial-getty@ttyS0.service

# SSH + firewall
yum install -y openssh-server
systemctl enable sshd --now
systemctl enable firewalld --now
firewall-cmd --permanent --add-service=ssh
firewall-cmd --reload
sed -i 's/^#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
sed -i 's/^PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
systemctl restart sshd

# Network (DHCP)
yum install -y dhclient NetworkManager
systemctl enable NetworkManager --now
cat > /etc/sysconfig/network-scripts/ifcfg-eth0 << 'EOF'
DEVICE=eth0
BOOTPROTO=dhcp
ONBOOT=yes
TYPE=Ethernet
USERCTL=no
PEERDNS=yes
IPV6INIT=no
NM_CONTROLLED=yes
PERSISTENT_DHCLIENT=yes
EOF
nmcli connection delete eth0 2>/dev/null || true
nmcli connection add type ethernet con-name eth0 ifname eth0 ipv4.method auto ipv6.method ignore || true

# cloud-init + cleanup
yum install -y cloud-init cloud-utils-growpart
systemctl enable cloud-init
truncate -s 0 /etc/machine-id
rm -f /var/lib/dbus/machine-id
ln -s /etc/machine-id /var/lib/dbus/machine-id
rm -f /etc/ssh/ssh_host_*
yum clean all
rm -rf /var/log/* /tmp/* /var/tmp/*
history -c

echo "=== Done. Run: poweroff ==="
```

---

## 2. OCI Import Checklist

- Image type: **QCOW2**
- Launch mode: start with **Emulated**, then try Paravirtualized
- After instance is Running → open Console Connection → should see login prompt
- Security List / NSG must allow TCP 22 (or custom SSH port)

---

## 3. Quick Troubleshooting

### 3.1 Console Connection shows no login

- Confirm serial console was configured (`console=ttyS0,115200` + `serial-getty@ttyS0`)
- Confirm BIOS (not UEFI)
- Try Launch mode = Emulated

### 3.2 Only loopback, no eth0

```bash
modprobe virtio_net
ip link show
# Then fix ifcfg-eth0 → BOOTPROTO=dhcp / ONBOOT=yes
```

### 3.3 eth0 up but no IPv4 (only inet6)

```bash
# Rewrite ifcfg
cat > /etc/sysconfig/network-scripts/ifcfg-eth0 << 'EOF'
DEVICE=eth0
BOOTPROTO=dhcp
ONBOOT=yes
TYPE=Ethernet
PEERDNS=yes
IPV6INIT=no
NM_CONTROLLED=yes
PERSISTENT_DHCLIENT=yes
EOF

yum install -y dhclient NetworkManager
systemctl enable NetworkManager --now
dhclient -v eth0
# or
nmcli connection up eth0
```

### 3.4 iptables ghost rules (firewalld inactive but traffic blocked)

**Symptom**: `firewalld` is inactive, but DNS / SSH still fails.

**Cause**: iptables rules remain in kernel even after firewalld stops.

```bash
iptables -L -n -v          # diagnosis
iptables -F
iptables -X
iptables -Z
```

Best practice: manage rules only via `firewall-cmd`.

### 3.5 DNS fails (ping IP works, domain fails)

```bash
# Temporary
echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "nameserver 8.8.4.4" >> /etc/resolv.conf
echo "nameserver 169.254.169.254" >> /etc/resolv.conf

# Permanent
cat >> /etc/sysconfig/network-scripts/ifcfg-eth0 << EOF
DNS1=169.254.169.254
DNS2=8.8.8.8
DNS3=8.8.4.4
EOF
systemctl restart NetworkManager
```

Also check OCI Security List egress UDP 53.

### 3.6 sshd exit code 255 / fails to start

```bash
journalctl -u sshd -n 50 --no-pager
sshd -t

# Common fixes
rm -f /etc/ssh/ssh_host_*
ssh-keygen -A
sed -i 's/^ListenAddress.*/ListenAddress 0.0.0.0/' /etc/ssh/sshd_config
# Ensure Port is correct (22 or custom)
systemctl restart sshd
```

### 3.7 growpart returns NOCHANGE

```bash
echo 1 > /sys/class/block/sda/device/rescan
partprobe /dev/sda
lsblk
fdisk -l /dev/sda

# Only works if the partition is the last one on the disk
growpart /dev/sda 1
resize2fs /dev/sda1
```

If other partitions exist after the target, you must delete them first (data loss risk) or expand the last partition / create a new one.

---

## 4. When to use this Skill

- User is preparing a TencentOS (or similar CentOS-like) custom image for OCI
- User reports Console Connection blank, no eth0, no IPv4, DNS failure, sshd crash, or growpart issues after import
- User asks for the QEMU BIOS command or the one-shot preparation script

Always prefer pointing to the full document for deep details:
`/home/workdir/artifacts/TencentOS_to_OCI_qcow2_Guide.docx`
