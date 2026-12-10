# Chapter 031: Storage Usage, Inodes, and Filesystem Health

## Goals

Diagnose common “disk full” symptoms, compare block space and inode availability, find large directories safely, and understand why filesystem repair is not a routine first step.

## 1. Disk space versus inodes

A filesystem stores file contents in data blocks and tracks files using metadata structures, commonly inodes on Unix filesystems. A filesystem can run out of data space or run out of inodes, which limits how many files it can represent.

Check block usage:

~~~bash
df -h
~~~

Check inode usage:

~~~bash
df -i
~~~

A filesystem can show free gigabytes but have no free inodes if it contains enormous numbers of tiny files.

## 2. Find large directories

Use du to summarize directory usage:

~~~bash
du -sh "$HOME"
du -h --max-depth=1 "$HOME"
~~~

The depth option is GNU-specific; check local help. These commands read directory metadata, but scanning a large tree may take time and can be restricted by permissions.

For an interactive disk-usage browser, tools such as ncdu may be available, but do not install a tool on a production machine without approval.

## 3. Find large files carefully

A safe starting point is to identify a bounded directory and print candidates:

~~~bash
find "$HOME/linux-file-practice" -type f -size +10M -print
~~~

Do not delete a large file just because it is large. It may be a database, virtual disk, backup, or active log. Determine what owns it and whether a retention policy applies.

## 4. Open-but-deleted files

A process can keep a deleted file open. The directory entry disappears, but the storage may remain allocated until the process closes it. Tools such as lsof can reveal this condition if installed and permitted. Restarting a service to release space can be disruptive; follow service operations guidance.

## 5. Filesystem health

Filesystem-specific utilities can check consistency and, in some modes, modify filesystem structures. They may require a filesystem to be unmounted. A repair utility can cause data loss if used on the wrong device or without a backup.

Do not run fsck, repair, or recovery tools on mounted production storage simply because df reports low space. First identify the problem and consult filesystem-specific and distribution documentation.

## 6. Safe cleanup process

1. Identify which filesystem is full with df.
2. Check inode usage with df -i.
3. Find large directories in a relevant, bounded path.
4. Identify file ownership and service.
5. Review backups and retention rules.
6. Prefer approved cleanup or log rotation.
7. Confirm available space afterward.
8. Record what changed.

Avoid deleting package-manager caches, database files, container layers, or logs manually without understanding the system's management tools.

## 7. Exercises

1. What does df -h report?
2. What does df -i report?
3. Can a filesystem have free bytes but no free inodes?
4. Why should a large file not be deleted immediately?
5. How can an open-but-deleted log continue consuming space?
6. Is fsck a generic cleanup tool?
7. What directory size command could inspect your home directory?

### Answers

1. Human-readable filesystem space usage for mounted filesystems.
2. Inode usage.
3. Yes; many small files can exhaust inode capacity.
4. It may contain important data or belong to an active service and retention policy.
5. A process with an open file descriptor keeps its storage allocated until it closes the file.
6. No. Filesystem check/repair tools are filesystem-specific and can modify data.
7. du -sh "$HOME", with options varying by platform.

## 8. Hands-on challenge

Record block and inode usage for mounted filesystems, then summarize the size of your practice directory. Do not delete anything.

### Example solution

~~~bash
df -h
df -i
du -sh "$HOME/linux-file-practice"
~~~

If a command is unavailable, use your distribution's documented alternative. Compare whether the filesystem is constrained by blocks or inodes.

## Key takeaways

- Data blocks and inodes represent different storage limits.
- df and df -i answer different capacity questions.
- du helps locate directory usage; bound scans to relevant paths.
- Active processes may retain deleted files.
- Repair tools require filesystem-specific procedures and backups.

## Further reading

- [GNU Coreutils: df](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html)
- [GNU Coreutils: du](https://www.gnu.org/software/coreutils/manual/html_node/du-invocation.html)
- [Linux man-pages: inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html)
