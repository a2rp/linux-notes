# Chapter 054: Locale, Time Zones, and Date/Time Tools

## Goals

Inspect system date, timezone, and locale settings, format dates for scripts, and understand that timestamps and local time have different roles.

## 1. Current date and time

~~~bash
date
date -u
date +%F
date +%T
~~~

The first prints a local date and time; -u requests UTC. %F is a common ISO-style date format, and %T is a time format on GNU date. Formatting options vary by implementation.

Use UTC for some logs and distributed systems to simplify comparison, while user-facing applications may display local time.

## 2. Time zones

A time zone maps UTC instants to local civil time rules, including daylight-saving transitions where applicable. View the configured timezone:

~~~bash
timedatectl status
~~~

This command is available on systemd systems. Other systems use different tools and configuration. Do not change the system timezone without authorization; it can affect scheduled jobs and logs.

## 3. Locale

Locale settings influence language, character handling, sorting, and number/date formatting. Inspect environment settings:

~~~bash
locale
printf '%s\n' "$LANG"
~~~

For reproducible machine-oriented sorting, some commands use LC_ALL=C for one invocation. Do not change a system locale globally without understanding the effects on users and applications.

## 4. Epoch time and timestamps

Unix epoch time counts seconds from a defined origin, usually 1970-01-01 UTC, with details and limitations. File timestamps can mean modification, access, or metadata-change time. Use stat to inspect a file; exact fields vary.

## 5. Exercises

1. How do you request UTC output from GNU date?
2. What does locale affect?
3. Why can changing timezone affect scheduled tasks?
4. What does %F commonly format?
5. Are all file timestamps the same kind?
6. Why can LC_ALL=C be useful for machine sorting?
7. Should system time be changed casually on a server?

### Answers

1. date -u.
2. Language, character handling, sorting, and formatting behavior.
3. A schedule may run at a different local time or be affected by clock-rule transitions.
4. A year-month-day date such as 2026-12-11.
5. No; modification, access, and metadata-change timestamps differ.
6. It selects a predictable byte-oriented locale for tools whose ordering depends on locale.
7. No. It can affect authentication, logs, certificates, distributed services, and schedules.

## 6. Hands-on challenge

Record local time, UTC time, timezone status if systemd is available, and locale. Do not change settings.

### Example solution

~~~bash
date
date -u
timedatectl status
locale
~~~

If timedatectl is unavailable, use the distribution's documented read-only timezone check. Redact usernames and host details if sharing.

## Key takeaways

- UTC represents a common reference; local time follows timezone rules.
- Locale changes sorting and formatting behavior.
- Date formatting directives can vary by implementation.
- Timezone changes affect logs, jobs, and applications.
- Inspect settings before modifying them.

## Further reading

- [GNU Coreutils: date](https://www.gnu.org/software/coreutils/manual/html_node/date-invocation.html)
- [systemd timedatectl](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html)
- [Linux locale documentation](https://man7.org/linux/man-pages/man7/locale.7.html)
