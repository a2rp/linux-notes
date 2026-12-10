# Chapter 050: Privacy, Permissions, and Safe Downloads

## Goals

Protect personal and operational information, download software from trustworthy sources, verify artifacts, and understand why permissions and privacy settings matter.

## 1. Data exposure

Linux command output can reveal usernames, hostnames, internal paths, IP addresses, package versions, and service names. Logs can reveal more. Before sharing a screenshot or output, review and redact private information.

Do not include passwords, API tokens, SSH private keys, or recovery codes in notes, source code, or repositories.

## 2. Download software carefully

- Prefer the distribution's official repositories or vendor's official download site.
- Confirm product, version, architecture, and release.
- Check signatures or checksums when the publisher provides verification instructions.
- Avoid running downloaded scripts without inspection.
- Keep software updated through a supported process.
- Review licenses and provenance for business use.

HTTPS protects a connection to a host but does not by itself prove that the host is the intended publisher or that a program is safe.

## 3. File permissions and sensitive data

Use restrictive permissions for sensitive files according to local policy. Inspect permissions before sharing. Remember that cloud sync, backups, container images, shell history, and Git history may preserve copies.

If a secret is exposed, revoke or rotate it. Deleting it from the visible file is not sufficient.

## 4. Privacy basics

Use separate accounts where appropriate, limit retained data, secure backups, and follow organizational privacy and retention rules. Avoid pasting raw logs or configuration into public forums.

## 5. Exercises

1. Name four types of private information command output may reveal.
2. Does HTTPS prove a download is safe?
3. What does a checksum provide?
4. Why does deleting an exposed token from a file not fix the exposure?
5. Where should private SSH keys be stored?
6. Why inspect a script before running it?
7. What should you do if a secret is posted publicly?

### Answers

1. Username, hostname, internal path, IP address, package/service details, or log content.
2. No. It protects transport to a host but does not guarantee publisher identity or software safety.
3. A way to compare file bytes and detect changes against a trusted value.
4. Copies may remain in Git history, backups, logs, or clones.
5. In a protected location under your control, never in a public repository.
6. It may perform destructive operations, access data, or send information elsewhere.
7. Revoke or rotate it immediately and follow incident-response procedures.

## 8. Hands-on challenge

Select a harmless command output and prepare a redacted version suitable for sharing. Check a sample download's official verification instructions without downloading or running unknown software.

### Example solution

Run uname -a and ip -br address only on your own machine. Replace usernames, hostnames, and private IPs with placeholders before sharing. Find the vendor's official checksum or signature instructions and note what trust key is required.

## Key takeaways

- Treat system output and logs as potentially sensitive.
- Use official sources and verify downloads where possible.
- HTTPS is not a complete trust check.
- Secrets persist in history and backups; rotate if exposed.
- Review and redact before sharing.

## Further reading

- [CISA Secure Our World](https://www.cisa.gov/secure-our-world)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [OpenSSH security](https://www.openssh.com/security.html)
- [GNU Privacy Handbook](https://www.gnupg.org/gph/en/manual.html)
