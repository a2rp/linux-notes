# Chapter 003: Installing Linux in a Virtual Machine or WSL

## Goals

This chapter helps you choose a safe learning environment, understand what a virtual machine (VM) and Windows Subsystem for Linux (WSL) provide, install a system using current official instructions, verify the first boot, and troubleshoot common problems.

## 1. Choose an environment

A **VM** is a software-defined computer running on your existing computer. A hypervisor allocates virtual CPU, memory, storage, and devices to it. You can install a full Linux distribution, take snapshots, and practice without replacing the host operating system.

Advantages include isolation, a full operating system, and the ability to reset experiments. Trade-offs include host memory, CPU, and disk usage; virtualized hardware may behave differently from real devices.

**WSL** runs a Linux distribution alongside Windows and integrates Linux tools with the host. WSL 2 uses a lightweight virtualized Linux kernel. It is convenient for shell and programming work, but it is not identical to a separate Linux computer: boot, hardware, networking, services, and desktop behavior may differ.

A **physical installation** gives Linux direct access to hardware. However, selecting the wrong disk or partition can erase data. Beginners should practice in a VM or WSL first unless they have a separate test computer and verified backups.

## 2. Plan VM resources

Check the host's free resources before creating a VM. A command-line VM needs less than a graphical desktop. As an example, a desktop learning VM might start with 2 CPU cores, 4 GB memory, and a 25 GB virtual disk; the actual requirements depend on the distribution and applications. Do not allocate all host memory or storage.

A dynamically allocated virtual disk grows as data is added up to a configured limit. It does not guarantee that the host has enough free space. Monitor host storage.

## 3. Download safely

1. Choose a supported distribution and release as described in Chapter 002.
2. Follow the official installation documentation.
3. Select the correct processor architecture.
4. Download the image from the distribution's official site or official mirror.
5. Review release notes and hardware requirements.
6. Verify a published checksum or signature using the project's instructions when available.
7. Back up important host files before changing partitions or boot settings.

Avoid third-party repackaged images. Never run a disk-formatting command without knowing exactly which disk it targets.

## 4. General VM installation checklist

Hypervisor interfaces differ, but the process is similar:

1. Create a VM and select a Linux guest type.
2. Assign reasonable CPU and memory.
3. Create a virtual disk for exercises.
4. Attach the downloaded ISO as virtual optical media.
5. Boot the VM and start the installer or live environment.
6. Follow the installer and review language, keyboard, user, and storage choices.
7. Confirm that the installation target is the VM's virtual disk, not a host disk.
8. Finish installation and reboot.
9. Disconnect the ISO if the VM starts the installer again.
10. Install integration tools only from trusted sources and according to the hypervisor documentation.
11. Take a clean snapshot after initial setup and updates.

Before confirming an erase or partition operation, inspect the displayed disk name and size. If you cannot identify the target, cancel and review the VM settings.

## 5. General WSL setup

WSL setup depends on Windows version, edition, and organization policy. Use Microsoft's current official installation page rather than relying on a command copied from an old tutorial. After installation:

1. Launch the selected distribution from Start or a terminal.
2. Complete first-run account setup.
3. Choose a Linux username and password. The Linux account is distinct from the Windows account.
4. Follow the distribution's official update instructions.
5. Confirm the distribution with cat /etc/os-release.
6. Learn how Windows drives appear from Linux before moving files.
7. Keep Linux projects in the Linux filesystem where Microsoft recommends it for Linux-tool performance.

Do not assume WSL has the same boot, service, desktop, or device setup as a physical system.

## 6. First-boot checks

These commands are read-only:

~~~bash
cat /etc/os-release
uname -r
df -h
free -h
whoami
pwd
~~~

They report distribution details, kernel release, disk space, memory, user, and current directory. A minimal system may not include every optional command.

Set a strong password for the local Linux account. Anyone with access to a VM console may be able to interact with that VM.

## 7. Updates and snapshots

Security updates matter even in a learning VM that connects to a network. Use the package manager and update instructions for the exact distribution; Chapter 028 covers package management.

A VM snapshot can help restore a known state before an experiment. It may consume significant disk space and is not a backup of important files outside the VM. Label snapshots and remove old ones using the hypervisor's supported tools.

## 8. Troubleshooting

- **Installer does not boot:** Confirm the ISO is attached, boot order is correct, and the image matches the VM architecture.
- **VM is slow:** Check host CPU and memory pressure, close unused applications, and avoid overallocating the VM.
- **No VM network:** Inspect its virtual network adapter and the hypervisor's documentation. The read-only command ip address can show available interfaces.
- **WSL setup command is unavailable:** Check Windows version, optional features, organization policy, and Microsoft's current setup steps.
- **WSL cannot reach a file:** Determine whether it is in the Linux filesystem or on a mounted Windows drive; check the path and permissions.
- **Installer asks to erase a disk:** Stop and verify the target. Do not proceed if you cannot identify it confidently.
- **VM boots back into the installer:** Disconnect the ISO and restart.

## 9. Exercises

1. Give one benefit and one trade-off of a VM.
2. Is WSL identical to a physical Linux computer?
3. Why should a beginner stop if an installer asks to erase an unknown disk?
4. What does a VM snapshot help with, and what can it not replace?
5. Name four facts to check after first boot.
6. Where should you get installation images and instructions?
7. A VM disk can grow to 40 GB, but the host has only 2 GB free. Is that safe?

### Answers

1. Benefit: isolation and easy reset. Trade-off: it consumes host resources and virtual hardware may differ.
2. No. WSL integrates Linux with Windows and differs in boot, hardware, services, and networking.
3. The installer can erase or repartition that disk, potentially destroying the host's files.
4. A snapshot helps restore a VM state. It does not replace a separate backup of important files.
5. Distribution/version, kernel release, disk space, memory, username, or current directory.
6. From the distribution's official website and documentation, and official Microsoft or hypervisor documentation.
7. No. The virtual disk may grow, and the host needs adequate free storage for the guest and other files.

## 10. Hands-on challenge

Install a supported Linux distribution in a VM or WSL environment. Record the environment, release, and how you would reset or remove it. Run the first-boot checks. Do not install Linux onto a physical disk for this challenge.

### Example solution

Run cat /etc/os-release, uname -r, df -h, free -h, whoami, and pwd. Record the distribution and release, kernel, available disk and memory, and user. Describe a VM snapshot restore or official WSL removal procedure. Keep important files outside the disposable environment and backed up.

## Key takeaways

- VM, WSL, and physical installations have different levels of isolation and hardware access.
- A VM or WSL is usually a safer starting point than changing a host disk.
- Use official images, check architecture, and verify the installation target.
- Snapshots help experimentation but do not replace backups.
- Consult current setup instructions because versions and features change.

## Further reading

- [Microsoft: Install WSL](https://learn.microsoft.com/windows/wsl/install)
- [VirtualBox user manual](https://www.virtualbox.org/manual/)
- [Ubuntu installation tutorial](https://ubuntu.com/tutorials/install-ubuntu-desktop)
- [Debian installation guide](https://www.debian.org/releases/stable/installmanual)
