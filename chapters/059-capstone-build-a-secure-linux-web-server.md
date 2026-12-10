# Chapter 059: Capstone — Plan a Secure Linux Web Server

## Capstone brief

Plan and build a small web server in a disposable VM. The goal is a static site reachable only from the lab network until security checks are complete. This capstone ties together users, packages, networking, services, logs, backups, and monitoring.

Do not use an internet-facing production server for this exercise. Follow your distribution's current official installation and hardening documentation; package names and service defaults vary.

## 1. Requirements

Your design should:

- Use a supported Linux distribution release.
- Run the web server as a dedicated low-privilege service identity.
- Serve a small static page without secrets.
- Restrict network exposure to the intended lab clients.
- Use HTTPS if the lab includes a trusted certificate setup.
- Log requests and errors with a defined retention policy.
- Have a backup and restore test.
- Document how to update, verify, and roll back.

## 2. Plan before installing

Write down:

- VM name and distribution release.
- CPU, memory, and disk allocation.
- Host-only, private, or other lab network design.
- Intended listening address and port.
- Firewall layers and permitted source.
- Web server package and official documentation.
- Administrative account and recovery access.
- Backup destination and retention.
- How to remove the test environment.

The service should not be exposed publicly by default. Check both the VM firewall and the hypervisor or cloud network controls.

## 3. Build in stages

### Stage A: Prepare the VM

Install the distribution in a disposable VM. Create a regular administrator account, apply supported security updates, record the release, and take a clean snapshot. Confirm you can access the VM console if networking breaks.

### Stage B: Install a web server

Use the distribution package manager and official package name. Review the transaction before confirming. Learn the package's default configuration and document the service identity.

Do not download a random installation script and pipe it into a shell.

### Stage C: Create static content

Create a small page containing no personal data or credentials. Put it in the distribution's documented document root or a clearly managed path. Ensure the service can read files but cannot modify application code unnecessarily.

### Stage D: Configure network access

Bind the service only to the intended lab interface or local loopback while testing. Configure the firewall using the documented tool. Keep console access and a rollback procedure. Verify from an authorized client only.

### Stage E: Verify service and logs

Check service status, listening address, response headers, page content, and logs. Redact private details before sharing output. Confirm the service is not listening on unexpected interfaces.

### Stage F: Back up and restore

Archive the site content and relevant configuration according to distribution guidance. Store the backup separately from the VM disk if possible. Restore to a separate test path and compare files.

## 4. Verification checklist

- [ ] Supported OS release and updates recorded.
- [ ] Service runs without root privileges.
- [ ] Only intended ports and interfaces are listening.
- [ ] Firewall allows only the lab source required.
- [ ] No secrets or private content in the site.
- [ ] Logs are accessible to authorized administrators and retained appropriately.
- [ ] Backup exists outside the primary VM disk.
- [ ] Restore was tested to a separate path.
- [ ] Update and rollback procedures are documented.
- [ ] VM can be shut down or removed without affecting other systems.

## 5. Exercises

1. Why start with a disposable VM?
2. Why should static site files not be writable by the web service without need?
3. What two firewall layers may exist around a VM?
4. Why verify the listening address as well as the port?
5. Why back up configuration as well as site content?
6. What does a restore test prove?
7. Why should HTTPS certificates and private keys be handled carefully?

### Answers

1. It limits the impact of mistakes and makes reset easier.
2. If the service is compromised, write access could let an attacker alter served content.
3. The guest OS firewall and hypervisor/cloud network firewall.
4. A service may listen on every interface even if the administrator intended local or lab-only access.
5. Configuration determines how the service behaves and may be needed to reproduce or recover it.
6. That the backup can be read and the documented recovery process works for the tested data.
7. Certificates identify a server and private keys must remain protected; leakage can enable impersonation.

## 6. Troubleshooting guide

- **Service fails to start:** inspect status and logs; check configuration syntax using the web server's documented test command.
- **Local request fails:** confirm the service is running and listening, then test loopback.
- **Local works but lab client fails:** review interface binding, routes, and both firewall layers.
- **HTTP works but HTTPS fails:** check certificate path, permissions, name, chain, and server configuration.
- **Disk fills:** inspect df and logs; follow log rotation policy instead of deleting active files.
- **Permission denied:** inspect ownership and mode; grant only the minimum needed access.

## 7. Sample solution outline

A reasonable completed design records a supported distro and web server from official repositories; serves a static page in the documented content path; runs the server as its packaged service user; binds it only to the private lab interface; permits connections from one test client; checks service status and logs; and saves configuration/content backups outside the VM. The learner verifies the page from the authorized client and restores it into a separate directory.

Exact package names, service names, file locations, and firewall commands depend on the distribution and chosen server. The project is complete only when the local documentation, test results, and rollback procedure are recorded.

## Hands-on challenge and sample answer

For a disposable VM, complete the verification checklist above and write a short evidence report. Confirm the web service responds from the intended lab client, check its listening address, review recent logs, create a backup, and restore the site into a separate directory. Do not expose the VM publicly during this exercise.

### Sample answer

- I used a supported Linux release in a disposable VM and noted the version.
- The web service runs as its packaged unprivileged account.
- ss output shows only the intended private interface and port.
- The lab firewall permits only the test client; the VM is not publicly exposed.
- curl from the authorized client returns the expected page.
- Recent service logs show the request; any private fields are redacted.
- A timestamped backup is stored outside the VM's primary disk.
- The archive was restored to a separate path and compared with the source.
- I recorded the update process, service verification, and snapshot/configuration rollback steps.

Exact output and commands depend on distribution, server, and network design. Keep the exercise evidence and credentials private.
## Key takeaways

- Build a secure server in stages and verify each boundary.
- Use a low-privilege service account and trusted packages.
- Restrict exposure at both host and network layers.
- Monitor logs and capacity.
- Test backups and document rollback before calling the capstone complete.

## Further reading

- [Nginx documentation](https://nginx.org/en/docs/)
- [Apache HTTP Server documentation](https://httpd.apache.org/docs/)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [Red Hat Enterprise Linux documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)

