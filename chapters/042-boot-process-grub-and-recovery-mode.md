# Chapter 042: Boot Process, GRUB, and Recovery Mode

## Goals

Understand the high-level Linux boot sequence, know the role of a bootloader and init system, inspect kernel and boot information safely, and use recovery documentation without risking data.

## 1. High-level boot sequence

A simplified boot sequence is:

1. Firmware initializes hardware and selects a boot device.
2. A bootloader such as GRUB loads a kernel and possibly an initramfs.
3. The kernel initializes memory and devices.
4. The kernel starts the initial userspace process.
5. The init system starts services and brings the system to a usable state.
6. A login prompt or desktop appears.

The exact sequence depends on firmware mode, distribution, bootloader, hardware, and configuration.

## 2. GRUB

GRUB is a bootloader used by many Linux installations. It presents entries and can pass kernel parameters. A wrong configuration may prevent normal startup. Do not edit GRUB configuration or run update commands from an old tutorial without checking the distribution's current instructions.

Secure Boot, encryption, dual boot, and virtual machine settings affect recovery procedures.

## 3. initramfs and root filesystem

An initramfs is a temporary early userspace environment that helps the kernel initialize devices and find the real root filesystem. Problems finding storage, decrypting a volume, or loading required drivers may stop boot before the usual system starts.

## 4. Recovery modes

Distributions may provide recovery entries, rescue environments, live images, or emergency shells. These can help repair a system, but a command run from recovery can still modify disks. Read the distribution's recovery guide and ensure backups before changing filesystems or boot settings.

If disk encryption is enabled, recovery may require the correct key and documented procedure. Never share recovery keys.

## 5. Safe inspection

On a running system:

~~~bash
uname -r
cat /proc/cmdline
systemctl get-default
journalctl -b -p warning
~~~

The last command is relevant where systemd is used. Output may expose configuration and identifiers. These commands inspect current state; do not post raw results publicly.

## 6. Exercises

1. Which component loads the kernel after firmware initialization?
2. What is the initramfs used for?
3. Which process starts system services in a systemd-based system?
4. Why can changing bootloader settings be risky?
5. Does recovery mode guarantee that a command is safe?
6. Name two factors that can change the recovery procedure.
7. What should you protect when a system uses disk encryption?

### Answers

1. A bootloader such as GRUB.
2. It provides early userspace tools and drivers needed to initialize devices and locate the real root filesystem.
3. systemd, commonly running as PID 1.
4. A misconfiguration can prevent the system from booting.
5. No. Recovery commands can still modify or erase data.
6. Distribution, firmware mode, encryption, Secure Boot, dual boot, hardware, and bootloader configuration.
7. Recovery keys and backups; never expose encryption secrets.

## 7. Hands-on challenge

On a running test system, inspect the kernel release, kernel command line, and boot warnings. Do not alter GRUB, mount state, or boot parameters.

### Example solution

~~~bash
uname -r
cat /proc/cmdline
journalctl -b -p warning
~~~

If systemd or journalctl is not available, use the distribution's documented log tools. Redact private identifiers before sharing.

## Key takeaways

- Boot passes through firmware, bootloader, kernel, early userspace, and init.
- GRUB and initramfs have important roles but vary by installation.
- Recovery environments are powerful and can still change data.
- Protect disk-encryption keys and maintain backups.
- Use distribution-specific instructions for boot repair.

## Further reading

- [GNU GRUB manual](https://www.gnu.org/software/grub/manual/grub/)
- [Linux kernel documentation](https://docs.kernel.org/)
- [systemd bootup documentation](https://www.freedesktop.org/software/systemd/man/latest/bootup.html)
- [Ubuntu recovery documentation](https://documentation.ubuntu.com/server/how-to/)
