# Chapter 027: System Logs, journalctl, and Log Rotation

## Goals

Learn where logs may be stored, inspect systemd journal entries with journalctl, understand rotation and retention, and handle logs without exposing sensitive data.

## 1. Why logs matter

Logs record events from the kernel, services, applications, and security tools. They help explain what happened before an error. A log entry often has a timestamp, source, severity, and message.

Logs can contain personal data, usernames, network addresses, file paths, request details, and sometimes secrets. Treat them as sensitive. Redact before sharing publicly.

## 2. Common log locations

On many systems, text logs are stored under /var/log. Examples may include authentication, package, kernel, or service logs. Names and formats vary by distribution.

Check the directory without changing anything:

~~~bash
ls -lah /var/log
~~~

Some systems store much of their logging in the systemd journal instead of traditional text files. Both systems may coexist.

## 3. journalctl basics

Show recent journal entries:

~~~bash
journalctl -n 50
~~~

Show entries for the current boot:

~~~bash
journalctl -b
~~~

Show entries for a service:

~~~bash
journalctl -u SERVICE
~~~

Follow new entries:

~~~bash
journalctl -f
~~~

Press Ctrl+C to stop following. Use time filters such as --since and --until only after checking the local manual for accepted formats.

Access to some logs may be restricted. Do not use sudo automatically; first determine whether the task requires the information and follow local policy.

## 4. Prioritize useful evidence

When investigating a problem:

1. Write down the time and symptom.
2. Identify the affected service or application.
3. Inspect status and a narrow time range.
4. Look for the first relevant error, not only the final repeated message.
5. Compare with recent configuration or package changes.
6. Preserve relevant logs according to policy.
7. Redact private details before sharing.

A log message is evidence, not necessarily the root cause. Correlate timestamps and surrounding events.

## 5. Log rotation

Logs can grow indefinitely unless managed. Log rotation tools rename, compress, or remove old log files according to configured retention. logrotate is common on many Linux distributions, but journal retention is managed separately by systemd settings.

Inspect configuration before editing:

~~~bash
man logrotate
~~~

Common rotation policies include size, time interval, number of retained archives, compression, and whether an application must be signaled to reopen its log file. A wrong configuration can lose logs or consume disk space.

Do not manually delete active log files to free disk without understanding how the service handles open file descriptors and audit requirements.

## 6. Journal disk usage

On systems with systemd, inspect journal disk usage:

~~~bash
journalctl --disk-usage
~~~

This is informational. Commands that vacuum or delete journal entries change retained evidence; do not run them on a production machine without authorization and retention approval.

## 7. Exercises

1. What is the purpose of a system log?
2. Where are traditional text logs commonly stored?
3. How do you show the last 50 journal entries?
4. How do you follow new journal entries?
5. Why should log output be redacted before public sharing?
6. What does log rotation help control?
7. Should you manually delete a log file to free space?

### Answers

1. To record system and application events for monitoring and troubleshooting.
2. Commonly under /var/log.
3. journalctl -n 50.
4. journalctl -f; stop with Ctrl+C.
5. Logs may contain personal, network, operational, or secret information.
6. Log growth, retained history, compression, and disk usage.
7. Not without understanding service behavior and retention requirements; inspect usage and approved rotation policy first.

## 8. Hands-on challenge

Inspect recent journal entries and current journal disk usage on a system that uses systemd. Do not change retention or delete any log.

### Example solution

~~~bash
journalctl -n 30
journalctl --disk-usage
~~~

If your user cannot access all entries, record the permission message and consult system policy. Do not paste raw logs publicly.

## Key takeaways

- Logs are valuable evidence, but can contain sensitive information.
- journalctl supports boot, service, time, and follow filters.
- Log rotation controls growth and retention.
- Deleting logs can destroy evidence and may not release space if a process still holds the file open.
- Use a narrow, documented troubleshooting process.

## Further reading

- [systemd journal documentation](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [logrotate manual](https://man7.org/linux/man-pages/man8/logrotate.8.html)
- [systemd journald configuration](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html)
