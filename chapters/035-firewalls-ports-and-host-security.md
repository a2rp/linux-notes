# Chapter 035: Firewalls, Ports, and Host Security

## Goals

Understand ports and firewall rules, inspect listening services, learn common firewall front ends, and avoid locking yourself out or exposing a service accidentally.

## 1. Ports and services

A network service listens on an address and port. TCP and UDP are separate transport protocols. A port number alone does not identify a process universally; assignments are conventions, and services can use other ports.

Inspect local listeners:

~~~bash
ss -tuln
~~~

The output shows local listening sockets on common iproute2 versions. A service bound only to loopback may be reachable only from the same machine; a service bound to all interfaces may be reachable from other networks if routing and firewall rules allow it.

## 2. Firewalls

A firewall applies rules to network traffic. Linux systems may use nftables directly or a higher-level management tool such as ufw or firewalld. Cloud providers and network appliances may add separate firewall layers.

Inspect which tools are available and their status using your distribution documentation. Example read-only commands may include:

~~~bash
command -v ufw
command -v firewall-cmd
sudo nft list ruleset
~~~

The last command may require administrative privileges and reveals security policy. Do not copy commands that flush or replace rulesets.

## 3. Allow only required traffic

A safe firewall design allows only necessary services from intended sources. Before adding a rule, identify:

- The service and listening port.
- The interface and network scope.
- Whether the service needs public access.
- Other firewall layers.
- How to revert the rule.
- Whether remote access depends on that path.

Do not expose SSH, databases, or admin dashboards publicly without an explicit security design. A firewall rule is not a substitute for authentication, updates, or service hardening.

## 4. Remote-access warning

Changing firewall rules over a remote session can disconnect you. Before administrative changes, ensure console access or a tested rollback mechanism. Confirm the current SSH port and source IP. Follow organizational change-control rules.

This chapter intentionally focuses on inspection; do not alter firewall rules as a beginner exercise.

## 5. Host security basics

- Install security updates through trusted repositories.
- Use least privilege and separate service accounts.
- Disable services that are not needed, using the supported service manager.
- Use strong authentication and protected SSH keys.
- Review logs and monitor disk capacity.
- Keep backups and test restore procedures.
- Avoid unnecessary public listeners.
- Record system changes and who approved them.

## 6. Exercises

1. What does a listening port represent?
2. Is port 443 guaranteed to be HTTPS on every machine?
3. What is the difference between a host firewall and a cloud firewall?
4. Why can a firewall change over SSH lock you out?
5. If ss shows a listener on 127.0.0.1, what does that commonly imply?
6. Does a firewall replace authentication?
7. Name three things to verify before exposing a service.

### Answers

1. An endpoint where an application may accept network traffic over a transport protocol.
2. No. It is a convention; services can use different ports.
3. A host firewall filters on the machine; a cloud firewall or security group filters at the provider/network layer. Both can apply.
4. The rule may block the current connection or future administrative access.
5. The service is bound to loopback and commonly accepts connections only from the same host.
6. No. Authentication and application security remain necessary.
7. Service identity, port, interface, intended source networks, authentication, other firewall layers, rollback, and approval.

## 8. Hands-on challenge

Inspect listening sockets and identify one service you recognize. Do not change firewall settings or probe any external host.

### Example solution

~~~bash
ss -tuln
~~~

Write down the protocol, local address, and port for a known service. If the output is unclear, check the service's configuration and documentation. Redact internal addresses before sharing.

## Key takeaways

- Services listen on addresses and ports; bindings determine where they accept traffic.
- Multiple firewall layers may filter a connection.
- Allow only required traffic from intended networks.
- Firewall changes can disconnect remote administrators.
- Security also requires updates, authentication, least privilege, and backups.

## Further reading

- [nftables documentation](https://www.netfilter.org/projects/nftables/)
- [UFW documentation](https://help.ubuntu.com/community/UFW)
- [firewalld documentation](https://firewalld.org/documentation/)
- [OpenSSH security guidance](https://www.openssh.com/security.html)
