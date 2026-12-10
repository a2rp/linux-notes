# Chapter 045: Virtualization and Resource Isolation

## Goals

Understand hypervisors and virtual machines, compare resource isolation mechanisms, inspect virtualization support, and plan safe test environments.

## 1. Virtualization basics

A hypervisor creates and runs virtual machines (VMs). Each VM has virtual CPUs, memory, disks, and network interfaces. A guest operating system runs inside each VM, normally with its own kernel.

Type 1 hypervisors run directly on hardware or in a closely integrated host environment. Type 2 hypervisors run as applications on a host operating system. Product designs can blur these categories.

## 2. Isolation and resource allocation

VMs provide isolation between guest operating systems, but they still share physical hardware and depend on the hypervisor and host security. Resource overcommit may allocate more virtual resources than physically available, which can affect performance.

Containers share the host kernel and isolate processes using kernel mechanisms; VMs provide a separate guest kernel. Neither should be treated as automatically secure without proper configuration.

## 3. Inspect virtualization

On Linux, read-only commands may include:

~~~bash
lscpu
systemd-detect-virt
~~~

The commands may be unavailable or behave differently in containers, cloud instances, and nested virtualization. Hardware virtualization support may depend on firmware settings and host policy.

## 4. Snapshots and clones

A VM snapshot records a point-in-time state and can help return to a known learning environment. Snapshots can consume space and may include memory state. They are not backups if stored on the same failing host disk.

A clone creates another VM copy, but duplicated identities, IP addresses, host keys, and credentials may need regeneration before network use. Follow the hypervisor's safe clone procedure.

## 5. Exercises

1. Does a VM normally have its own guest kernel?
2. What does a hypervisor do?
3. Why are snapshots not a complete backup strategy?
4. What can happen if a VM clone is booted with the original identity?
5. Name two resources assigned to a VM.
6. Do VMs share the physical host?
7. What is nested virtualization?

### Answers

1. Yes, a VM runs a guest operating system with its own kernel.
2. It creates and manages virtual machines.
3. Snapshots may live on the same storage and can fail with the host; they may not be application-consistent backups.
4. Duplicate hostnames, keys, or IPs can cause conflicts and security problems.
5. Virtual CPU, memory, storage, and network interfaces.
6. Yes, VMs use the same physical host resources and hypervisor.
7. Running a hypervisor or virtualized environment inside a guest VM.

## 6. Hands-on challenge

Identify whether your current environment reports itself as virtualized. Record CPU and memory allocation for a test VM, but do not change production allocation.

### Example solution

~~~bash
systemd-detect-virt
lscpu
free -h
~~~

A result may be “none,” a hypervisor name, or unavailable. Interpret it with the provider or hypervisor documentation.

## Key takeaways

- VMs run guest operating systems over virtual hardware.
- Hypervisors allocate and isolate resources but share physical hardware.
- Clones can duplicate host identity and credentials.
- Snapshots help experimentation but are not complete backups.
- Isolation depends on configuration and host security.

## Further reading

- [QEMU documentation](https://www.qemu.org/documentation/)
- [KVM documentation](https://www.linux-kvm.org/page/Documents)
- [VirtualBox user manual](https://www.virtualbox.org/manual/)
- [Linux kernel virtualization documentation](https://docs.kernel.org/virt/)
