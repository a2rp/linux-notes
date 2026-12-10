# Chapter 041: Troubleshooting Boot, Disk, Memory, and Network Issues

## Goals

Use a calm, evidence-first troubleshooting method, collect basic system information, distinguish symptoms from causes, and know when to stop before a risky repair.

## 1. A repeatable method

1. State the symptom and when it began.
2. Note recent changes, updates, or hardware events.
3. Check whether the issue affects one user, one service, or the whole machine.
4. Collect read-only evidence.
5. Change one thing at a time.
6. Verify the result and document it.
7. Escalate when the system is production-critical or the risk is unclear.

Preserve logs and avoid repeated restarts or repairs that may erase useful evidence.

## 2. Boot problems

If a machine fails to boot, note the exact screen message and boot stage. Check power and virtual-machine settings first. Use distribution recovery documentation; do not edit bootloader configuration or reinstall until backups and a recovery plan are confirmed.

A boot failure may involve firmware, bootloader, kernel, filesystem, or service startup. Do not guess which layer failed.

## 3. Disk and filesystem symptoms

Inspect capacity:

~~~bash
df -h
df -i
lsblk -f
~~~

A full filesystem, exhausted inodes, an unmounted volume, or a failing device can look similar to an application problem. Do not format or repair a disk simply because a service cannot write.

## 4. Memory and CPU symptoms

Use read-only commands:

~~~bash
free -h
uptime
top
~~~

High memory or CPU use may be expected. Check process identity, duration, workload, and logs. The kernel may terminate processes under memory pressure; inspect logs and monitoring history before changing limits.

## 5. Network symptoms

Check interfaces, routes, DNS, and application response separately:

~~~bash
ip -br address
ip route
getent hosts example.org
curl -I https://example.org
~~~

A DNS failure is different from a TCP timeout or HTTP error. Test only an authorized endpoint, and note VPN/proxy requirements.

## 6. Collect evidence carefully

Record timestamps, command output, distribution release, recent changes, and service names. Redact usernames, hostnames, addresses, tokens, customer data, and internal paths before sharing.

A “permission denied” message is evidence. Do not immediately use sudo or recursively relax permissions; determine why access is denied.

## 7. When to stop

Stop and ask an experienced administrator when:

- A disk may be failing or data is irreplaceable.
- A repair command could modify filesystem structures.
- A production service outage affects users.
- You lack console or recovery access.
- A command's target or effect is unclear.
- You suspect compromise or credential exposure.

## 8. Exercises

1. Why should troubleshooting begin with observation?
2. What do df -h and df -i measure differently?
3. Why is a high CPU reading not automatically a problem?
4. What layers should you separate in network troubleshooting?
5. Why can repeated restarts make diagnosis harder?
6. What private information may need redaction from logs?
7. Name two situations where you should stop and escalate.

### Answers

1. It preserves evidence and prevents an unnecessary change from making matters worse.
2. df -h reports block-space usage; df -i reports inode usage.
3. The process may be doing expected work; investigate duration, workload, and impact.
4. Interface/address, route, DNS, transport reachability, and application response.
5. Restarts can hide the original failure or create more events and impact.
6. Usernames, hostnames, IP addresses, tokens, customer data, and internal paths.
7. Possible disk failure with important data; unclear destructive repair; production incident without recovery access; suspected compromise.

## 8. Hands-on challenge

Write a read-only health snapshot containing distribution, kernel, uptime, memory, mounted filesystem usage, interfaces, and routes. Do not change settings.

### Example solution

~~~bash
cat /etc/os-release
uname -r
uptime
free -h
df -h
ip -br address
ip route
~~~

Review the output for sensitive details before sharing. Record the date and what symptom, if any, prompted the check.

## Key takeaways

- Separate observations from guesses and change one variable at a time.
- Use read-only checks before repairs.
- Disk, memory, boot, and network symptoms can have multiple causes.
- Protect logs and diagnostic output.
- Escalate when data or production systems are at risk.

## Further reading

- [Ubuntu Server troubleshooting documentation](https://documentation.ubuntu.com/server/how-to/)
- [Red Hat troubleshooting documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
- [Linux kernel documentation](https://docs.kernel.org/)
