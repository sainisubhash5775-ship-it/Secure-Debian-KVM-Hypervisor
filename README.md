# Secure-Debian-KVM-Hypervisor 

A comprehensive guide and configuration blueprint to transform a standard/older laptop into a minimal, headless, and ultra-secure KVM (Kernel-based Virtual Machine) Hypervisor using **Debian 13 (Trixie)**. 

This project demonstrates how to eliminate operating system bloatware, optimize bare-metal resources for virtualization, and implement enterprise-grade security hardening protocols to protect hosted Virtual Machines (VMs).

---

## Key Features

- **Minimalist Footprint:** Built using the Debian Netinst (network installer) without any Graphical User Interface (GUI) or Desktop Environment (DE), ensuring maximum RAM and CPU availability for guest operating systems.
- **Enterprise Virtualization:** Leverages native Linux KVM, QEMU, and Libvirt for near-native performance virtualization.
- **Robust Security Hardening:** Implements essential host-level defense mechanisms including disabled root SSH access, strict key-based authentication, and custom firewall isolation.
- **Resource Efficiency:** Designed to run seamlessly on restricted hardware environments (e.g., 8GB RAM systems) by optimizing host processes.

---

##  Recommended Hardware Specifications

- **Processor:** Intel Core i5 (8th Gen or equivalent) with Intel VT-x enabled / AMD-V supported.
- **Memory:** 8GB RAM minimum.
- **Storage:** Fast M.2 SSD or NVMe card for optimized disk I/O performance.
- **Network:** Built-in Ethernet or compatible wireless interface for network bridging.

---

## Step-by-Step Architecture & Deployment

### Phase 1: Minimal Host OS Installation
1. Download the official **Debian 13 (Netinst) ISO**.
2. Flash it onto a bootable drive and start the text-based installation.
3. During the **Software Selection (tasksel)** phase, uncheck all Desktop Environments (GNOME, XFCE, etc.) and system utilities. Only select **SSH Server** and **Standard System Utilities**.

### Phase 2: Hypervisor & Virtualization Setup
Once the minimal environment is live, install the core virtualization stack:

```
# Update repositories and upgrade packages
sudo apt update && sudo apt upgrade -y

# Install KVM, QEMU, and Libvirt management utilities
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst -y

# Enable and start the libvirtd service
sudo systemctl enable --now libvirtd

# Verify KVM status
kvm-ok
```
### Phase 3: System Security Hardening
To transform the hypervisor into a secure fortress, implement the following host-level security configurations:
#### 1. SSH Hardening
Modify the SSH configuration to block standard brute-force entry points. Edit /etc/ssh/sshd_config:
Set PermitRootLogin no (Disables direct root access).
Set PasswordAuthentication no (Enforces secure SSH Key-Based Authentication).
Restart the service: sudo systemctl restart ssh
#### 2. Firewall Isolation (UFW/Iptables)
Restrict incoming traffic to prevent unauthorized access to the hypervisor management layer:
```
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp comment 'Allow Hardened SSH'
sudo ufw enable
```
#### 3. Mandatory Access Control
Ensure AppArmor is active and enforcing security profiles to confine vulnerable software daemons:
```
sudo systemctl status apparmor
```

## Verification & Management
To verify that your super secure environment is working as expected, use the command-line tool virsh to manage your virtual environments:
```
# Check hypervisor capabilities and connectivity
virsh uri

# List all active and inactive virtual machines
virsh list --all
```
# Project Conclusion
By dropping the resource-heavy desktop interface and strictly hardening access controls, an ordinary machine is successfully upgraded into a secure, production-ready virtualization lab environment. This architecture mimics production environments used in cyber security operations and remote server infrastructure.
