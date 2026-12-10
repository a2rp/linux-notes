# Chapter 056: Web Server and Service Hosting Fundamentals

## Goals

Understand how HTTP requests reach a Linux web server, learn common service components, inspect listeners safely, and plan a small static-site host without exposing a real system accidentally.

## 1. Request path

A simplified web request flows through:

~~~text
Browser → DNS → network route/firewall → web server → application → response
~~~

A reverse proxy such as Nginx or Apache can accept connections and forward requests to an application. TLS certificates protect connections when configured correctly. A web server may serve static files directly or proxy to another process.

## 2. Service components

A hosted application may depend on:

- A Linux distribution and security updates.
- A web server or reverse proxy.
- Application runtime and dependencies.
- A service manager such as systemd.
- DNS and firewall configuration.
- Logs, monitoring, and backups.
- TLS certificate issuance and renewal.
- A deployment and rollback process.

Do not expose an unfinished service to the public internet.

## 3. Inspect without changing

Check listening sockets:

~~~bash
ss -tuln
~~~

Check whether Nginx or Apache commands exist:

~~~bash
command -v nginx
command -v apache2
command -v httpd
~~~

Service names vary. Use systemctl status only for a service known to exist, and do not restart it during this exercise.

## 4. Local-only test server

For temporary local learning, Python may provide a simple HTTP server. Run it only in a disposable practice directory and bind it to loopback:

~~~bash
cd "$HOME/linux-file-practice"
python3 -m http.server --bind 127.0.0.1 8000
~~~

Then, in another terminal, request the local page:

~~~bash
curl -I http://127.0.0.1:8000/
~~~

Stop the server with Ctrl+C. This example is for learning only; Python's simple server is not a production web server. Binding to 127.0.0.1 limits access to the local host, but verify behavior in your environment.

## 5. Production considerations

A production host needs supported software, limited exposure, secure configuration, TLS, least privilege, log handling, monitoring, backups, and a tested deployment process. Do not run a web application as root. Use official hardening guidance and review default sample pages and directories.

## 6. Exercises

1. What role can a reverse proxy play?
2. What does DNS do in a web request?
3. Why is Python's simple HTTP server not a production server?
4. Why bind a learning server to 127.0.0.1?
5. Name five components of a production hosting plan.
6. Should a web application run as root?
7. What should be in place before public exposure?

### Answers

1. It can accept requests and forward them to an application or serve static content.
2. It resolves a domain name to network records used to reach a server.
3. It lacks many production security, reliability, performance, and operational features.
4. It restricts the learning service to local-host access in the intended setup.
5. Supported OS, web server, app runtime, TLS, firewall, monitoring/logs, backups, and deployment/rollback.
6. No; use least privilege and a dedicated service identity.
7. Secure configuration, TLS, updates, authentication if needed, firewall review, monitoring, backups, and authorization.

## 8. Hands-on challenge

Run a local-only static server in the practice directory, request its headers from another terminal, and stop it. Do not bind to all interfaces or use real private documents.

### Example solution

In terminal one:

~~~bash
cd "$HOME/linux-file-practice"
python3 -m http.server --bind 127.0.0.1 8000
~~~

In terminal two:

~~~bash
curl -I http://127.0.0.1:8000/
~~~

Return to terminal one and press Ctrl+C. If the port is already in use or Python is unavailable, stop and use the official documentation for an alternative.

## Key takeaways

- HTTP hosting depends on DNS, networking, firewall, server, and application layers.
- A reverse proxy can route requests to an application.
- Bind learning servers to loopback and stop them after practice.
- Production requires security, monitoring, backups, and rollback.
- Do not run web applications as root or expose unfinished services.

## Further reading

- [Nginx documentation](https://nginx.org/en/docs/)
- [Apache HTTP Server documentation](https://httpd.apache.org/docs/)
- [Python http.server documentation](https://docs.python.org/3/library/http.server.html)
- [Let's Encrypt documentation](https://letsencrypt.org/docs/)
