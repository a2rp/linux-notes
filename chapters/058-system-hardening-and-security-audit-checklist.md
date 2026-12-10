# Chapter 058: System Hardening and Security Audit Checklist

## Goals

Create a practical baseline for reducing Linux attack surface, review users and services, protect remote access, and understand that a checklist is not a substitute for a threat model or supported security policy.

## 1. What is hardening?

Hardening reduces unnecessary exposure and improves the system's ability to prevent, detect, and recover from misuse. The right configuration depends on the system's purpose, users, data, network, regulatory obligations, and support lifecycle.

Do not apply an internet checklist blindly. A setting that is appropriate for one server may break another workload.

## 2. Baseline checklist

- Use a supported distribution release and apply security updates.
- Remove or disable unneeded services through supported tools.
- Use regular accounts for daily work and least privilege for services.
- Protect SSH keys and verify host identities.
- Restrict inbound network access to required sources and ports.
- Use strong authentication and organization-approved access controls.
- Protect secrets and sensitive files.
- Configure logging, monitoring, backups, and restore testing.
- Maintain time synchronization and certificate renewal.
- Record changes and review configuration drift.
- Limit physical and console access where relevant.

## 3. Review accounts and services

Read-only inspection can include:

~~~bash
id
getent passwd
systemctl --type=service --state=running
ss -tuln
~~~

These commands may reveal account and service details. Do not publish full output. A running service may be required; identify its purpose and owner before disabling it.

## 4. Updates and vulnerability management

Use the distribution's security advisories and package repositories. Track which systems are affected, apply updates through change management, and verify service health afterward. Vulnerability scanners can produce false positives and require interpretation.

Do not infer “secure” from a clean scan. Security depends on configuration, software versions, exposed services, identity controls, and operational processes.

## 5. Audit safely

A useful review records:

- Scope, date, system role, and owner.
- Distribution and supported release status.
- Accounts and privileges.
- Services and listening ports.
- Update and backup status.
- Logging and monitoring coverage.
- Exceptions and compensating controls.
- Findings, priority, owner, and remediation date.

Use approved tools and authorization. Do not conduct intrusive scans against systems you do not own or manage.

## 6. Exercises

1. What does hardening attempt to reduce?
2. Why should an unknown service not be disabled immediately?
3. What should be monitored alongside updates?
4. Does a clean vulnerability scan prove a system is secure?
5. Name five baseline hardening areas.
6. Why record exceptions?
7. What should you confirm before a security audit?

### Answers

1. Unnecessary exposure and weaknesses that could enable misuse.
2. It may support a required application, backup, monitoring, or management task.
3. Service health, logs, backups, and capacity after updates.
4. No. Scanners have limits and do not cover every configuration or operational risk.
5. Supported release, updates, least privilege, SSH, firewall, secrets, logs, backups, monitoring, or change records.
6. To document risk, owner, rationale, and compensating controls.
7. Scope, authorization, system owner, method, impact, and data-handling rules.

## 8. Hands-on challenge

Create a paper audit for a test VM using read-only checks for distribution, users/groups, running services, listening sockets, updates, backups, and logs. Do not disable or alter anything.

### Example solution

Collect cat /etc/os-release, id, a systemd service listing if available, ss -tuln, and backup/monitoring records. For each item write what is known, what needs verification, who owns the risk, and the next approved action. Redact identifiers before sharing.

## Key takeaways

- Hardening is specific to a system's purpose and threat model.
- Reduce unnecessary services and privilege only after identifying dependencies.
- Security requires updates, monitoring, backups, and recovery.
- Audit scope and authorization matter.
- A checklist or scanner cannot guarantee security.

## Further reading

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [NIST SP 800-123: Guide to General Server Security](https://csrc.nist.gov/pubs/sp/800/123/final)
- [Ubuntu security documentation](https://ubuntu.com/security)
- [Red Hat security hardening documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
