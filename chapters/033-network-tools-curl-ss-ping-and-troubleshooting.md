# Chapter 033: Network Tools — curl, ss, ping, and Troubleshooting

## Goals

Use common tools to test name resolution, reachability, HTTP responses, and listening sockets. Learn what each test can and cannot prove.

## 1. A layered diagnosis

When a website is unreachable, check the layers in order:

1. Is the interface up and configured?
2. Is there a route?
3. Does DNS resolve the name?
4. Can the destination be reached?
5. Is the application service listening and responding?
6. Are firewalls or proxies involved?

A failed test narrows possibilities but does not always identify the root cause.

## 2. ping

ping sends ICMP echo requests:

~~~bash
ping -c 4 example.org
~~~

Some systems use different option syntax. The destination may block ICMP even when its website works, so lack of ping replies does not prove the host is down.

## 3. curl

curl transfers data using protocols such as HTTP and HTTPS. Request only response headers:

~~~bash
curl -I https://example.org
~~~

Follow a URL and display response information:

~~~bash
curl -v https://example.org
~~~

Verbose output can include sensitive headers or network details. Do not publish it without review. Avoid piping downloaded content directly into a shell. Downloading a script and executing it immediately bypasses inspection.

curl is also useful for checking local web services:

~~~bash
curl -I http://127.0.0.1:8000/
~~~

The service and port are examples; only use endpoints you control or are authorized to test.

## 4. ss and listening sockets

ss displays sockets and network connections:

~~~bash
ss -tuln
~~~

This commonly lists listening TCP and UDP sockets numerically. Add process details only when permitted; it may require elevated privileges. A listening port does not prove the service is reachable through a firewall or from another network.

## 5. Name resolution

Check system resolver output:

~~~bash
getent hosts example.org
~~~

If DNS fails, compare with a known-good network and inspect resolver status. Do not assume that manually changing DNS addresses is appropriate; organization policy and VPNs may manage them.

## 6. Troubleshooting sequence

- Confirm interface and route using ip address and ip route.
- Check name resolution using getent hosts.
- Test a permitted destination with ping, understanding ICMP may be blocked.
- Test an authorized HTTP endpoint with curl -I.
- Inspect local listeners with ss -tuln.
- Read application and system logs.
- Record timestamps and exact error messages, redacting private data.

Do not scan or probe systems you do not own or have permission to test.

## 7. Exercises

1. What protocol does ping commonly use?
2. Does failed ping prove that a website is unavailable?
3. Which curl option requests headers only?
4. What does ss -tuln show?
5. Does a listening socket guarantee outside reachability?
6. Why avoid piping a downloaded script directly to a shell?
7. What should you check before testing a remote service?

### Answers

1. ICMP.
2. No. ICMP may be blocked while the website remains available.
3. -I.
4. Listening TCP and UDP sockets with numeric addresses/ports on common iproute2 versions.
5. No. Routing, firewalls, service binding, and network policy also matter.
6. It executes content without inspection, verification, or safe review.
7. Confirm authorization and use a destination and method permitted by policy.

## 8. Hands-on challenge

Check DNS for example.org, request its HTTPS response headers, and list local listening TCP/UDP sockets. Do not scan remote ports.

### Example solution

~~~bash
getent hosts example.org
curl -I https://example.org
ss -tuln
~~~

Network access may be blocked by your environment. Record the exact error and distinguish name-resolution failure from connection or HTTP failure.

## Key takeaways

- Network tests examine different layers.
- ping uses ICMP and can fail even when an application works.
- curl can inspect authorized HTTP endpoints; redact verbose output.
- ss shows local socket state, not complete network reachability.
- Test only systems you are authorized to access.

## Further reading

- [curl documentation](https://curl.se/docs/)
- [iproute2 documentation](https://www.kernel.org/pub/linux/utils/net/iproute2/)
- [Linux man-pages: ping(8)](https://man7.org/linux/man-pages/man8/ping.8.html)
- [ss manual](https://man7.org/linux/man-pages/man8/ss.8.html)
