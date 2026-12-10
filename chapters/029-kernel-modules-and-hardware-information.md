# Chapter 029: Kernel Modules and Hardware Information

## Goals

Learn the difference between the kernel and a kernel module, inspect hardware and loaded modules safely, and understand why loading or removing modules requires care.

## 1. Kernel modules

A kernel module extends kernel functionality, often to support a device, filesystem, or feature. Some modules are loaded during boot or when hardware is detected. Other functionality is built directly into the kernel and does not appear as a loadable module.

A module is privileged code. Installing a module from an unknown source can compromise the system. Prefer modules supplied and maintained through the distribution or hardware vendor's official process.

## 2. Inspect kernel and hardware

Read-only information commands include:

~~~bash
uname -a
lscpu
lsmem
lsblk
lspci
lsusb
~~~

Utilities such as lscpu, lspci, and lsusb may not exist in minimal installations. Their output can reveal hardware identifiers and machine details; redact before sharing publicly.

Kernel messages can be inspected with:

~~~bash
dmesg --level=err,warn
~~~

Permission and option behavior vary. On many systems, access to kernel logs is restricted to administrators.

## 3. Inspect loaded modules

List loaded modules:

~~~bash
lsmod
~~~

Inspect metadata for a module:

~~~bash
modinfo MODULE
~~~

Replace MODULE with a real module name. Do not assume every device requires a module that is manually loaded; modern systems often manage this automatically.

## 4. Loading and removing modules

Tools such as modprobe can load or remove modules, but these actions alter kernel state and may disconnect devices or destabilize the system. Do not run modprobe or rmmod from this introductory lesson. Consult the distribution's hardware and kernel documentation, use a disposable test machine, and maintain a recovery plan before changing modules.

Never force-remove a module just because a device appears stuck. First inspect logs, module dependencies, and service state.

## 5. Firmware and drivers

Some hardware uses firmware files loaded by a driver. Firmware packages may have separate licensing and distribution rules. Install them only from the distribution's trusted repositories or the hardware vendor's official source, and follow licensing requirements.

## 6. Exercises

1. What is a kernel module?
2. Is all kernel functionality necessarily shown by lsmod?
3. Which command lists loaded modules?
4. Why can hardware information output be sensitive?
5. Why is removing a kernel module potentially disruptive?
6. Where should you obtain a driver or firmware package?
7. What should you inspect before changing module state?

### Answers

1. A loadable extension to kernel functionality, such as a driver or filesystem support.
2. No. Some functionality is built into the kernel rather than loaded as a separate module.
3. lsmod.
4. It can reveal hardware models, serial-related details, or system configuration.
5. A device or service may depend on it; removing it can disconnect hardware or destabilize the system.
6. Trusted distribution repositories or the hardware vendor's official source.
7. Device use, module dependencies, logs, service impact, documentation, and recovery plan.

## 7. Hands-on challenge

Collect read-only information about the kernel, CPU, disks, and loaded modules. Do not load, unload, or install any module.

### Example solution

~~~bash
uname -r
lscpu
lsblk
lsmod | head
~~~

If a tool is missing, note that and consult its package documentation rather than installing it automatically. Redact identifiers before sharing output.

## Key takeaways

- The kernel manages hardware and system resources.
- Modules add kernel features and often support devices.
- Many information commands are read-only, but output can be sensitive.
- Loading or removing modules changes privileged kernel state.
- Obtain drivers and firmware through trusted, supported sources.

## Further reading

- [Linux kernel documentation](https://docs.kernel.org/)
- [Linux kernel module documentation](https://docs.kernel.org/kbuild/modules.html)
- [Linux man-pages: modules(5)](https://man7.org/linux/man-pages/man5/modules.5.html)
- [Linux man-pages: lsmod(8)](https://man7.org/linux/man-pages/man8/lsmod.8.html)
