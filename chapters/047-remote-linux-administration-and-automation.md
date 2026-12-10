# Chapter 047: Remote Linux Administration and Automation

## Goals

Plan safe remote administration, understand repeatable automation, protect remote access, and learn how to reduce risk when managing more than one Linux system.

## 1. Remote administration

Administrators often manage servers over SSH, using shell commands or approved management tools. Before connecting, verify the hostname, account, expected host key, network path, and authorization. Use separate accounts and least privilege.

A remote session has operational risks: a network or firewall change can disconnect you; a restart can interrupt service; an ambiguous path can modify the wrong machine. Identify the host at the start of a session and re-check before important operations.

## 2. Safe remote workflow

1. Confirm the change request, system, and maintenance window.
2. Check backups, monitoring, and recovery access.
3. Connect using verified SSH identity.
4. Inspect status and logs before changing anything.
5. Make one small change and record it.
6. Verify application and system health.
7. Document rollback and close the session.

For production systems, follow organization procedures and change approval.

## 3. Automation

Automation makes repeated tasks consistent, but it can also repeat mistakes at scale. Before automating:

- Define desired state and success criteria.
- Make operations idempotent where possible.
- Test on one disposable or staging machine.
- Limit permissions and target inventory.
- Add logging, error handling, and rollback.
- Protect credentials in an approved secrets manager.
- Review the resulting changes.

Configuration management tools such as Ansible can describe desired system state. Learn their official security and inventory practices before using them broadly.

## 4. Avoid risky automation patterns

Do not write scripts that blindly trust host lists, disable security controls, or run arbitrary shell strings from external input. Validate inventory, authenticate hosts, scope permissions, and require review for destructive actions.

Avoid putting secrets in command-line arguments or plain-text inventory files. Restrict access to automation logs.

## 5. Exercises

1. Why verify an SSH host key?
2. What can happen if a firewall is changed over the only remote session?
3. What does idempotent mean?
4. Why test automation on staging first?
5. How should automation credentials be stored?
6. What should be checked before a production change?
7. Why is automation potentially more dangerous than a one-off command?

### Answers

1. To confirm the server identity and guard against impersonation.
2. The administrator may lose access.
3. Repeating the operation produces the same intended state without harmful duplicate effects.
4. To discover mistakes before applying them to important systems.
5. In an approved secrets manager or protected credential system, not plain text or command history.
6. Authorization, target, backups, impact, maintenance window, recovery, and verification plan.
7. A bug can be applied to many systems quickly and consistently.

## 6. Hands-on challenge

Draft a checklist for a hypothetical remote package update without executing it. Include target verification, backup, test, update method, service checks, and rollback.

### Example solution

- Verify host, account, release, and maintenance window.
- Confirm backup status and recovery access.
- Review updates in a staging environment.
- Use the distribution's supported package manager.
- Inspect transaction summary and disk impact.
- Verify service status and logs after change.
- Keep rollback steps and record results.

## Key takeaways

- Verify host identity and intended target before remote changes.
- Preserve recovery access and backups.
- Automation should be tested, scoped, and least-privileged.
- Protect credentials and logs.
- Document and verify every production change.

## Further reading

- [OpenSSH manual pages](https://www.openssh.com/manual.html)
- [Ansible documentation](https://docs.ansible.com/)
- [NIST configuration management guidance](https://csrc.nist.gov/publications)
