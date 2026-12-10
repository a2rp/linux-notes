# Chapter 057: Database Client and Service Management Basics

## Goals

Understand database server versus client, inspect service and socket status, protect credentials, and learn the safe sequence for diagnosing database connectivity.

## 1. Client and server

A database server stores and processes data. A client connects to it and sends queries or administrative commands. They may run on the same host or separate systems.

A connection commonly depends on:

- Server process and service state.
- Hostname or IP address.
- Port and transport.
- Firewall and routing.
- Authentication and authorization.
- Database name and client settings.

A running service does not guarantee that authentication or queries will succeed.

## 2. Common database tools

Database systems include PostgreSQL, MySQL, MariaDB, SQLite, and others. Client commands and service names vary. Do not assume a client is installed just because the server is present.

Check for common clients without exposing credentials:

~~~bash
command -v psql
command -v mysql
command -v sqlite3
~~~

SQLite is an embedded database and does not use a separate server process in the same way as PostgreSQL or MySQL.

## 3. Service status and logs

On a systemd host, inspect a known service using its actual distribution-specific name:

~~~bash
systemctl status postgresql
~~~

The service may be named differently or not installed. Review logs with journalctl only when authorized; logs may include database names, queries, or user details.

Do not restart, stop, or change database services during this exercise.

## 4. Credentials and connections

Never place database passwords in shell command arguments or public scripts. Command lines may be saved in history or exposed in process information. Prefer a supported credential file with restrictive permissions, an interactive prompt, or an approved secret manager.

Use TLS when required by deployment policy. Verify the server identity and certificate according to the database documentation. Grant application accounts only the permissions they need.

## 5. Backups and migrations

Before schema changes, backups and tested restore plans are critical. Use database-native backup tools for consistent backups. Migrations should be reviewed, tested on staging data, and applied with rollback plans. A file copy of a live database is not necessarily consistent.

## 6. Exercises

1. What is the difference between a database client and server?
2. Does a running database service prove a client can authenticate?
3. Why should passwords not appear in command arguments?
4. What does SQLite differ from a network database server?
5. What should happen before a schema migration?
6. Why may a live database file copy be invalid?
7. What permissions should an application database account have?

### Answers

1. The server stores/processes data; the client connects and sends requests.
2. No. Network, credentials, authorization, TLS, and database settings also matter.
3. Arguments may be exposed in history, process listings, logs, or diagnostics.
4. SQLite is an embedded database and often runs inside the application process rather than a separate network server.
5. Review and test the migration, back up data, and define a rollback and maintenance plan.
6. Writes may be in progress, so the copied files can be inconsistent.
7. Only the minimum permissions necessary for its tasks.

## 8. Hands-on challenge

Check which database clients are installed and inspect the status of a database service only if you recognize it. Do not connect with credentials or modify data.

### Example solution

~~~bash
command -v psql
command -v mysql
command -v sqlite3
systemctl status postgresql
~~~

If the service is absent or named differently, record that without attempting installation. Never paste credentials into a shell command.

## Key takeaways

- Database clients and servers have separate roles.
- Service status, connectivity, authentication, and authorization are different checks.
- Protect credentials and use least privilege.
- Use database-native backups and test restores.
- Review migrations before production changes.

## Further reading

- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [MySQL documentation](https://dev.mysql.com/doc/)
- [SQLite documentation](https://www.sqlite.org/docs.html)
- [MariaDB documentation](https://mariadb.com/kb/en/documentation/)
