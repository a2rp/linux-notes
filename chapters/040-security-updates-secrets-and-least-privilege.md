# Chapter 040: Security Updates, Secrets, and Least Privilege

## Goals

Build safe maintenance habits: apply updates through trusted channels, protect credentials, limit privileges, and create a repeatable security checklist.

## 1. Security updates

Updates fix defects, improve compatibility, and address security vulnerabilities. Use the package manager and vendor instructions for the installed distribution. Check release notes and transaction summaries.

On production systems, coordinate updates with service owners, backups, maintenance windows, and rollback plans. Avoid disabling security updates because a single operation failed; investigate the repository or package issue.

## 2. Least privilege

Use the minimum authority needed for a task:

- Use regular accounts for daily work.
- Give services dedicated accounts with limited access.
- Grant only required file, network, and system permissions.
- Use sudo for a specific approved command rather than an always-root session.
- Remove access when it is no longer needed, following policy.

## 3. Protect secrets

Secrets include passwords, API tokens, private keys, database credentials, and recovery codes. Do not place them in public repositories, shell history, command arguments, logs, screenshots, or example files.

Use an approved secrets manager or protected configuration method. Restrict file permissions where local policy requires it. Rotate a secret if it may have been exposed; deleting it from the current file does not erase repository or backup history.

## 4. Secure configuration and downloads

- Prefer official repositories and verified release artifacts.
- Review commands before running them, especially commands piped into a shell.
- Keep SSH private keys private and protected.
- Check file permissions and ownership.
- Avoid unnecessary network listeners.
- Do not disable a security control without understanding its purpose and replacement.

## 5. System inventory and maintenance

Maintain a record of distribution release, important services, update schedule, backup status, owners, and recovery steps. Minimize installed software and remove packages only through supported tools after confirming they are unused.

## 6. Exercises

1. Why use trusted repositories for updates?
2. What does least privilege mean?
3. Name four kinds of secrets.
4. Why does removing a token from the latest commit not necessarily revoke it?
5. What should you do if a credential may have been exposed?
6. Why are shell command arguments a poor place for secrets?
7. What should a production update plan include?

### Answers

1. They provide a maintained and authenticated source according to the distribution's trust model.
2. Give users and services only the authority needed for their tasks.
3. Passwords, API tokens, private keys, database credentials, or recovery codes.
4. Earlier commits, clones, backups, or logs may still contain it; revoke or rotate the secret.
5. Follow the incident process and rotate/revoke the credential promptly.
6. Arguments may appear in history, process listings, logs, or diagnostics.
7. Testing, backups, owners, maintenance window, transaction review, rollback, and verification.

## 8. Hands-on challenge

Review a test machine's update method and list its active services without changing system state. Check that a practice directory contains no credentials before sharing it.

### Example solution

Read cat /etc/os-release, consult the distribution update documentation, and use a read-only service listing such as systemctl list-units --type=service --state=running when systemd is available. Inspect only your own practice files and do not publish system identifiers.

## Key takeaways

- Apply security updates through supported, trusted channels.
- Use least privilege for people, scripts, and services.
- Keep secrets out of code, history, arguments, and logs.
- Rotate exposed credentials; deleting a file does not revoke a credential.
- Plan production changes with backups, ownership, and rollback.

## Further reading

- [CISA Secure Our World](https://www.cisa.gov/secure-our-world)
- [NIST SP 800-53 Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [Ubuntu security notices](https://ubuntu.com/security/notices)
- [Red Hat security advisories](https://access.redhat.com/security/security-updates/)
