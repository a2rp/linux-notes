# Chapter 026: systemd Services and Service Management

## Goals

Understand units and services, inspect systemd status safely, read service logs, and learn the difference between temporary and persistent service changes.

## 1. What is systemd?

Many Linux distributions use systemd as an init system and service manager. It starts system services during boot, tracks units, manages dependencies, and provides logging integration. Other init systems exist, so first determine whether your system uses systemd.

A **unit** is a systemd-managed resource. Common types include service, socket, timer, mount, and target units. A service unit describes a background service or one-shot task.

## 2. Inspect systemd and services

Check whether systemctl is available:

~~~bash
command -v systemctl
systemctl --version
~~~

View system state:

~~~bash
systemctl is-system-running
systemctl list-units --type=service --state=running
~~~

Some environments, including containers or WSL configurations, may not run systemd as PID 1. The command can be unavailable or report a limited environment.

Inspect one service without changing it:

~~~bash
systemctl status ssh
~~~

The service name differs by distribution; it may be sshd instead. A status command that reports an inactive service is not necessarily an error. Check the service's purpose and package documentation.

## 3. Start, stop, enable, and disable

Service-changing commands can interrupt workloads or affect boot. Learn these meanings before using them:

- start: start now.
- stop: stop now.
- restart: stop then start; can interrupt users.
- reload: ask a service to reload configuration if supported.
- enable: configure service startup at boot.
- disable: prevent automatic startup at boot.
- mask: prevent activation through systemd dependencies or manual start until unmasked.

A command such as systemctl restart SERVICE changes system state. Do not run it on a production system without authorization and a maintenance plan. In a learning environment, use a disposable VM and a service you understand.

## 4. Read unit configuration

Show unit properties:

~~~bash
systemctl cat ssh
systemctl show ssh --property=FragmentPath
~~~

Names vary. Unit files may come from packages or administrator overrides. Avoid editing vendor unit files directly; use documented override mechanisms when configuration is required. Chapter 040 covers safer maintenance principles.

## 5. Logs with journalctl

View logs for a service:

~~~bash
journalctl -u ssh
~~~

Show recent entries:

~~~bash
journalctl -u ssh -n 50
~~~

Follow new entries:

~~~bash
journalctl -u ssh -f
~~~

Stop following with Ctrl+C. Logs may contain usernames, paths, IP addresses, or other sensitive information. Redact before sharing.

## 6. Troubleshoot a failed service

A safe diagnostic sequence:

1. Check exact service name with systemctl list-unit-files or distribution documentation.
2. Run systemctl status SERVICE.
3. Review recent logs with journalctl -u SERVICE -n 50.
4. Read the service configuration and package documentation.
5. Check whether the service is expected in this environment.
6. Make one controlled change in a test environment and verify it.
7. Record how to revert the change.

Do not repeatedly restart a failing service without reading logs; this can hide the original error or create additional impact.

## 7. Exercises

1. What is a systemd unit?
2. What is the difference between start and enable?
3. Does status modify a service?
4. Which command reads logs for one service?
5. Why can restart be disruptive?
6. Why might systemctl not work in some containers or WSL environments?
7. Why should logs be reviewed before restarting a failed service?

### Answers

1. A resource managed by systemd, such as a service, timer, socket, or mount.
2. start affects it now; enable configures whether it starts automatically at boot.
3. No, it reports status.
4. journalctl -u SERVICE.
5. It interrupts the running process and any users or connections relying on it.
6. Those environments may not run systemd as their init system or may have limited integration.
7. Logs can identify the failure cause; repeated restarts may obscure evidence or worsen impact.

## 8. Hands-on challenge

On a test system that uses systemd, inspect a harmless service's status and recent logs. Do not start, stop, restart, enable, disable, or mask any service.

### Example solution

~~~bash
systemctl status cron
journalctl -u cron -n 20
~~~

The service may be named crond on some distributions. If it does not exist, select another known service using systemctl list-units --type=service. Do not share sensitive log data.

## Key takeaways

- systemd manages services and other unit types on many distributions.
- status and log inspection are read-only; start/stop/restart and enable/disable change behavior.
- Unit names and defaults vary by distribution.
- Read logs before taking action.
- Use a test environment and change-control process for service modifications.

## Further reading

- [systemd documentation](https://systemd.io/)
- [systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
- [journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [Debian systemd documentation](https://wiki.debian.org/systemd)
