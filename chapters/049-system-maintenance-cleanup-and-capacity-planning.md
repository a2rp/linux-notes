# Chapter 049: System Maintenance, Cleanup, and Capacity Planning

## Goals

Create a routine maintenance checklist, monitor disk and resource growth, use supported cleanup tools, and avoid deleting data blindly.

## 1. Routine maintenance

A basic maintenance cycle may include:

- Review security updates and apply them according to policy.
- Check backups and perform restore tests.
- Review service health and important logs.
- Monitor disk, inode, memory, and certificate capacity.
- Remove obsolete software through the package manager.
- Confirm monitoring and alert delivery.
- Document changes and upcoming capacity needs.

Tailor the schedule to the system's role and support policy.

## 2. Plan capacity

Track trends, not just current usage. For storage, monitor filesystem use, inode use, growth rate, and expected workload. For memory and CPU, compare normal and peak patterns. Network and cloud resources may have quotas or billing effects.

Set alerts with enough time to respond. A filesystem at 90% may be fine for a short-lived workload but dangerous for a database or log partition.

## 3. Clean up safely

Before cleanup, identify the full filesystem and largest consumers:

~~~bash
df -h
df -i
du -sh "$HOME"
~~~

Use package-manager cleanup commands only as documented for your distribution. Review what they will remove. Do not delete unknown files under /var, database directories, active logs, package caches, or container storage manually.

## 4. Change and maintenance records

Record date, host, scope, packages or files changed, validation, and rollback. Avoid including secrets. Good records reduce confusion when a later issue appears.

## 5. Exercises

1. Why monitor trends instead of a single disk-space reading?
2. What can inode exhaustion prevent?
3. Why use package-manager cleanup tools?
4. Should you delete an unfamiliar large file?
5. Name four routine maintenance checks.
6. What should a change record contain?
7. Why test backups?

### Answers

1. Growth rate and workload peaks help predict when capacity will be exhausted.
2. Creating new files, even if data blocks remain available.
3. The manager knows which files it owns and can clean them using supported rules.
4. No. Identify owner, purpose, retention policy, and backup status first.
5. Updates, backups/restores, logs/services, capacity, monitoring, or obsolete packages.
6. Date, target, scope, changes, validation, owner, and rollback.
7. A backup is useful only if it can restore the needed data.

## 6. Hands-on challenge

Prepare a maintenance report for a test machine using read-only commands. Include filesystem and inode use, uptime, memory, and recent service status. Do not delete or update anything.

### Example solution

~~~bash
date
uptime
df -h
df -i
free -h
systemctl --failed
~~~

If systemd is unavailable, use the environment's supported service status tool. Redact host or service details before sharing.

## Key takeaways

- Maintenance is planned, documented, and role-specific.
- Capacity planning uses trends and workload expectations.
- Identify data before cleanup; use supported tools.
- Backups need restore tests.
- Record changes and rollback plans.

## Further reading

- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [Red Hat Enterprise Linux documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
- [NIST contingency planning guidance](https://csrc.nist.gov/publications/detail/sp/800-34/rev-1/final)
