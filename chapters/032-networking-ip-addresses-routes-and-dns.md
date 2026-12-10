# Chapter 032: Networking, IP Addresses, Routes, and DNS

## Goals

Learn basic network vocabulary, inspect interfaces and routes, understand DNS resolution, and distinguish local diagnosis from changing network configuration.

## 1. Core concepts

- An IP address identifies a network interface within an IP network.
- A subnet or prefix describes the address range for a network.
- A route tells the system where to send traffic for a destination.
- The default route is used when no more specific route applies.
- DNS translates names such as example.org into records including IP addresses.
- A port identifies an application endpoint on a host.

A computer may have several interfaces: wired, wireless, loopback, VPN, container, or virtual-machine adapters.

## 2. Inspect addresses

Use ip to inspect interfaces:

~~~bash
ip address
~~~

Short form:

~~~bash
ip -br address
~~~

The loopback interface is commonly named lo and has an address used for communication within the same host. Interface names vary.

These commands are informational. Addresses may reveal internal network details; redact them before posting publicly.

## 3. Inspect routes

~~~bash
ip route
~~~

A default route may show a gateway used for external destinations. If no route exists, the host may not be connected to that network or may use another network manager.

Do not add or delete routes during basic troubleshooting without understanding the network design. A wrong route can disconnect remote access.

## 4. DNS basics

Use getent to ask the system name service configuration:

~~~bash
getent hosts example.org
~~~

The result depends on DNS, local hosts files, resolver configuration, and network connectivity. Tools such as dig or nslookup may provide more DNS detail but may not be installed.

Inspect resolver configuration through the distribution's supported tools. On systems using systemd-resolved, resolvectl status may be available. Do not manually overwrite /etc/resolv.conf without checking how it is managed.

## 5. Network manager and interfaces

Desktop systems may use NetworkManager; servers may use Netplan, systemd-networkd, NetworkManager, or other configuration. Identify the active manager before making changes. Restarting networking remotely can cut off your own session.

Prefer read-only status and diagnostic commands before editing settings. Keep console access or a rollback plan for remote network changes.

## 6. Exercises

1. What does an IP address identify?
2. What is the default route used for?
3. What service translates names into records such as IP addresses?
4. Which command displays IP addresses with the iproute2 tool?
5. Why should you not overwrite /etc/resolv.conf blindly?
6. Why is changing routes over SSH risky?
7. Name two network interfaces a machine might have.

### Answers

1. A network interface's address on an IP network.
2. Destinations without a more-specific route.
3. DNS, with local resolver configuration involved.
4. ip address.
5. It may be generated or managed by a network service; manual changes can break name resolution or be overwritten.
6. A route change can interrupt the connection you are using to administer the machine.
7. Ethernet, Wi-Fi, loopback, VPN, container bridge, or virtual-machine adapter.

## 7. Hands-on challenge

Record interface names, assigned addresses, and the default route on a test machine. Query example.org using the system resolver. Do not change configuration.

### Example solution

~~~bash
ip -br address
ip route
getent hosts example.org
~~~

If a command is missing, consult your distribution's networking documentation. Redact private IP addresses and hostnames before sharing.

## Key takeaways

- Addresses belong to interfaces; routes determine where packets go.
- DNS and network connectivity are related but separate.
- ip address and ip route are useful inspection tools.
- Network managers vary by distribution and environment.
- Remote network changes can disconnect administrators.

## Further reading

- [iproute2 documentation](https://www.kernel.org/pub/linux/utils/net/iproute2/)
- [systemd-resolved documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html)
- [Ubuntu Server networking documentation](https://documentation.ubuntu.com/server/how-to/networking/)
- [Red Hat networking documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
