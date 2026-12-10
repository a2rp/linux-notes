# Chapter 038: cron and systemd Timers for Scheduled Work

## Goals

Understand recurring and calendar-based jobs, compare cron with systemd timers, inspect schedules safely, and avoid running jobs with unexpected environments or privileges.

## 1. Why schedule work?

A scheduled job runs a task at a chosen time or interval without someone manually starting it. Examples include generating a report, checking backups, or rotating application data.

Before scheduling, decide what the task does, how failures are reported, what identity runs it, whether it can safely run twice, and how to disable it.

## 2. cron

cron is a traditional scheduler. User crontabs can be inspected with:

~~~bash
crontab -l
~~~

System-wide schedules may live in directories such as /etc/cron.d or /etc/cron.daily, depending on the distribution. Their format and permissions differ.

A classic five-field schedule describes minute, hour, day of month, month, and day of week, followed by the command. For example, a hypothetical entry might run at 02:30 every day. Do not install a schedule from an example without confirming timezone, environment, user, paths, and output handling.

Cron jobs often have a limited PATH and do not load the same shell startup files as an interactive terminal. Use absolute paths where appropriate and log output according to policy.

## 3. systemd timers

A systemd timer unit activates another unit based on calendar time or elapsed time. Timers can integrate with systemd dependencies, logs, and service management.

Inspect timer units:

~~~bash
systemctl list-timers
~~~

Inspect a specific timer and its associated service using systemctl status and systemctl cat. Unit names depend on the distribution. Do not enable or start timers during this exercise.

## 4. Time and missed runs

A schedule uses system time and timezone rules. Daylight-saving changes, clock corrections, and machine downtime can affect execution. systemd timers may be configured to catch up missed runs; cron behavior differs by implementation and setup.

For critical jobs, record the intended timezone and verify the schedule against a calendar.

## 5. Reliability and security

- Run jobs as the least-privileged account that can perform the work.
- Use absolute paths and a predictable environment.
- Capture errors and monitor job completion.
- Make the operation idempotent where possible.
- Protect scripts and configuration from unauthorized edits.
- Avoid secrets in crontab lines or command arguments.
- Test the command manually with safe input before scheduling.
- Document how to disable the schedule.

## 6. Exercises

1. What does a scheduler do?
2. What are the traditional five cron time fields?
3. Why might a cron job behave differently from a command in your terminal?
4. What does a systemd timer activate?
5. Why should scheduled tasks use least privilege?
6. What can happen when a machine is powered off at a scheduled time?
7. Why should a job be safe to run more than once?

### Answers

1. It starts a task at configured times or intervals.
2. Minute, hour, day of month, month, and day of week.
3. Cron may use a restricted PATH and environment and may not load interactive startup files.
4. Usually a service unit or another configured unit.
5. To limit damage if the job or its script is compromised or mistaken.
6. The run may be missed or caught up, depending on scheduler and configuration.
7. Retries, duplicate triggers, or manual reruns can otherwise create duplicate or harmful effects.

## 8. Hands-on challenge

Inspect existing user cron entries and systemd timers without changing any schedule. Pick a harmless example from your own test system and document its purpose and how it would be disabled.

### Example solution

~~~bash
crontab -l
systemctl list-timers
~~~

If one tool is unavailable, note that. Do not paste private scheduled commands publicly because they may contain paths or secrets.

## Key takeaways

- cron and systemd timers schedule work using different mechanisms.
- Jobs may run with a smaller environment than an interactive shell.
- Verify time zones, identity, logging, and failure behavior.
- Protect scripts and use least privilege.
- Inspect schedules before enabling or changing them.

## Further reading

- [crontab manual](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [systemd.timer documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
- [systemd.service documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
