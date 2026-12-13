---
title: Virtualization
---

# Types of Hypervisors

There are two types of hypervisors to distinguish.

## Type 1 - "Bare Metal"

A **Type 1 hypervisor** runs directly on physical hardware without an operating system in between. For example, if you want to install **Proxmox**, you do so directly with a Proxmox ISO without having to install an OS first.

Type 1 is the go-to choice for data centers and enterprise environments, as it has lower overhead and performs better.

## Type 2 - "Hosted"

The **hosted architecture** is the hypervisor as software. You have your conventional operating system (Windows or Linux) and install, for example, `VMware Workstation` as software on top of it. This adds another layer (the OS) in between and leaves fewer resources available to allocate to VMs.

Type 2 is perfect for lab or educational environments, as it is easy to install and good for experimentation.


---

# Virtualization

This documentation describes **oVirt** as a virtualization solution. Behind it are several components that enable virtualization.

## Overview

| Component | Description                                                                                                                 |
| --------- | --------------------------------------------------------------------------------------------------------------------------- |
| `KVM`     | Hypervisor in the kernel that enables hardware virtualization                                                               |
| `QEMU`    | Needed to implement virtualization. Virtualizes CPU, memory, devices                                                        |
| `libvirt` | Management layer to start, stop, and configure VMs                                                                          |
| `VDSM`    | Management component used together with oVirt. Takes commands from the engine and executes them on the host (via `libvirt`) |
| `oVirt`   | The engine for VM management by the user. Possible via GUI or API                                                           |

## Components in Detail

### KVM - Kernel-Based Virtual Machine

`KVM` is the hypervisor. Specifically, it is a kernel module in the OS that enables virtualization of physical hardware.

It is considered a **Type 1 hypervisor** because KVM is integrated into the kernel and does not require additional software for virtualization. However, this classification is somewhat controversial because KVM needs a Linux operating system to function.

> "ESXi, Xen, Hyper-V are all 'hypervisor as OS'. KVM kind of converts the OS into a hypervisor."

`KVM` runs in **kernel space** and ensures that VMs (QEMU processes) have access to CPU, memory, and other hardware resources.

**Comparable hypervisors:**
- `VMware ESXi`
- `Hyper-V`
- `XEN`

> **Note**: Type 2 virtualization solutions such as `VMware Workstation` or `VirtualBox` use the hypervisor from the host operating system (Windows or Linux).

### QEMU - Quick Emulator

Virtual machines are essentially **QEMU processes**. It is needed to execute virtual machines. `QEMU` runs in **user space** and thus has no direct access to hardware. Therefore, `KVM` is needed to enable virtualization of hardware components.

In theory, `QEMU` can also function without `KVM`, but then the hardware must be emulated in software. The CPU would then be emulated in software and would be significantly slower.

VMs can theoretically also be created with `QEMU` from the command line.

````bash
# Create VM with QEMU
qemu-system-x86_64 \
  -enable-kvm \
  -m 2048 \
  -cpu host \
  -drive file=debian.img,format=qcow2 \
  -cdrom debian.iso \
  -boot d \
  -vga virtio \
  -net nic -net user \
  -name "Debian-KVM"
````

### libvirt

To avoid starting a VM with a massive `QEMU` command every time, there is `libvirt`. Libvirt provides a unified interface to manage virtual machines, regardless of the underlying hypervisor (`KVM`, `XEN`, ...). Additionally, it provides features such as clustering, snapshots, storage pools, and more.

With `libvirt`, you can create a manual cluster, but it will not detect when another host in the cluster disappears and thus cannot perform failover.

Libvirt comes with a daemon (`libvirtd`) and a CLI tool (`virsh`). The `virsh` command opens a separate shell where you can manage **domains** (= VMs). In an oVirt setup, `libvirt` is installed locally on each host and called by `VDSM`.

### VDSM - Virtual Desktop & Server Manager

`VDSM` is responsible for the technical implementation of **oVirt commands** made by the user. It is essentially a daemon that runs on each cluster host. It executes commands and returns status information to oVirt.

### oVirt 

`oVirt` enables VM management via a **GUI or API**. 

oVirt brings new technologies and mechanisms to the stack:
- Centralized cluster management
- Live migration and failover mechanism
- Storage domains
- User management & roles

**Products comparable to oVirt:**

| Management Solution | Hypervisor |
| --------------- | ---------- |
| oVirt (OLVM) | `KVM` |
| Proxmox | `KVM` |
| VMware vSphere | `VMware ESXi` |
| XENServer | `XEN` |
| Hyper-V | `Hyper-V` |
