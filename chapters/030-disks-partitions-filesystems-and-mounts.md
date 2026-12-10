# Chapter 030: Disks, Partitions, Filesystems, and Mounts

## Goals

Understand the storage vocabulary, inspect disks and mounted filesystems safely, learn what mount points do, and recognize operations that can destroy data.

## 1. Storage terms

- **Disk or block device:** storage hardware or a virtual storage device.
- **Partition:** a defined region of a disk.
- **Filesystem:** structures that organize files and directories within a storage area.
- **Mount:** make a filesystem accessible at a directory called a mount point.
- **UUID:** a persistent identifier often used to refer to a filesystem independent of device ordering.

One physical disk can contain multiple partitions and filesystems. A virtual machine, cloud server, USB drive, and network share can expose storage in different ways.

## 2. Inspect disks and mounts

These are inspection commands:

~~~bash
lsblk -f
findmnt
df -hT
~~~

lsblk shows block devices, filesystem information, and mount points when available. findmnt lists mounted filesystems. df reports space for mounted filesystems. Tools and output differ across distributions.

Do not confuse a device such as /dev/sda with a directory. A device path is not a place to store ordinary files.

## 3. Mount points

A filesystem must be mounted before its files are visible in the directory tree. The mount point is an existing directory. Mounting another filesystem over a directory hides the directory's previous contents until it is unmounted.

System startup mounts may be configured in /etc/fstab or through systemd units. A typo can affect boot. Read the documentation and keep a recovery path before editing mount configuration.

## 4. Formatting is destructive

Formatting creates a new filesystem structure and can make previous data inaccessible. Partitioning tools can change disk layout. Commands such as mkfs, fdisk, parted, and wipefs must never be copied and run casually.

Before any disk change, an administrator should verify the device identity, size, serial or cloud volume mapping, backups, mount state, and recovery plan. For this course, do not format or repartition a real disk. Use only a disposable VM disk under deliberate supervision.

## 5. Manual mounting overview

Administrative mount and unmount operations change system state. They may require elevated privileges and can disrupt users if the wrong filesystem is selected. Learn the concepts first; follow official documentation for your distribution and storage type.

Before unmounting a filesystem, check that no process is using it. Never unplug a mounted device without following the operating system's safe removal procedure.

## 6. Capacity and filesystem health

df reports free space on mounted filesystems. lsblk describes devices. Filesystem-specific tools can check health, but some checks require unmounting and can modify data. Consult the filesystem and distribution manuals before running repair tools.

A nearly full filesystem can prevent services from writing logs or databases. Determine which filesystem is full and identify the largest legitimate consumers before cleanup.

## 7. Exercises

1. What is a mount point?
2. Does a disk device path behave like an ordinary directory?
3. Which command can show devices and their mount points?
4. What happens to the existing contents of a directory hidden under a mounted filesystem?
5. Why is formatting a disk destructive?
6. What should be verified before changing a production disk?
7. Should you run a filesystem repair command on a mounted production volume without reading its manual?

### Answers

1. A directory where a filesystem is attached and made accessible in the directory tree.
2. No. It represents a block device and is not an ordinary directory.
3. lsblk -f, when installed.
4. They are hidden while the other filesystem is mounted over that path, then can reappear after unmounting.
5. It creates new filesystem structures and may make existing data inaccessible.
6. Device identity, size, mapping, backups, mount/use state, impact, and recovery plan.
7. No. Repair tools can alter data; follow filesystem-specific guidance and operational procedures.

## 8. Hands-on challenge

Inspect your machine's block devices, mounts, and free space. Do not mount, unmount, partition, format, or repair any device.

### Example solution

~~~bash
lsblk -f
findmnt
df -hT
~~~

Write down which filesystems are mounted and where. If a tool is missing, consult the distribution documentation. Do not publish unique device IDs or storage details that your organization considers private.

## Key takeaways

- Disks, partitions, filesystems, and mount points are distinct concepts.
- Linux exposes mounted storage through one directory tree.
- Formatting and partition changes can destroy data.
- Use inspection commands first; verify device identity and backups before any change.
- Filesystem repair must follow filesystem-specific instructions.

## Further reading

- [Linux man-pages: mount(8)](https://man7.org/linux/man-pages/man8/mount.8.html)
- [Linux man-pages: fstab(5)](https://man7.org/linux/man-pages/man5/fstab.5.html)
- [systemd mount units](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html)
- [Ubuntu Server storage documentation](https://documentation.ubuntu.com/server/how-to/storage/)
