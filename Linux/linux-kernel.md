---
title: Linux Kernel
---

# The Linux kernel
The kernel abstracts the underlying hardware and offers software a unified interface for *systemcalls*. The software doesn't have to know what hardware is beneath and can always use the same calls. Because the kernel has to support the underlying hardware, there are always many different kernel versions, built for x86, ARM. etc.  



---

# Kernel & user space
Linux separates between kernel and user space, mainly for protecting memory and other hardware. 

## User space
The user space is basically for everything that runs outside the kernel. Every user space process gets its own virtual memory, which only the process can access. Processes can be explicitly permitted to access other processes virtual memory.

## Kernel space
