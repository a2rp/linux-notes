# Chapter 025: Processes, Jobs, Signals, and Resource Monitoring

## Goals

Learn how programs become processes, inspect processes and resource use, manage foreground/background jobs, and understand common signals without terminating important work.

## 1. Program and process

A program is stored instructions; a process is a running instance. A process has an ID (PID), an owner, state, resource usage, and relationships to other processes. One program can create multiple processes.

Inspect your shell and current processes:

~~~bash
ps
ps -ef
~~~

ps output options vary between Unix, GNU, and BSD styles. Read man ps on your system. A process may finish before you inspect it.

## 2. Resource monitors

Common interactive tools include top and htop. top is widely available; htop may need installation.

~~~bash
top
~~~

It refreshes process and CPU/memory information. Press q to quit. Monitor summaries are snapshots, not a complete diagnosis. Interpret CPU usage, memory, and load in context.

Useful read-only commands:

~~~bash
uptime
free -h
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head
~~~

The final command is GNU-specific in its sort syntax. If it fails, use top or consult ps help.

## 3. Foreground and background jobs

A command normally runs in the foreground and occupies the terminal until it exits. Press Ctrl+Z to suspend many foreground programs; this is not the same as terminating them. Use jobs to view shell-managed jobs.

Start a harmless timed command in the background:

~~~bash
sleep 30 &
jobs
~~~

The ampersand starts it as a background job. The shell prints a job number and often a PID.

Bring a job to the foreground with fg. Resume a suspended job in the background with bg. Job-control behavior applies to the current interactive shell.

## 4. Signals

Signals request that a process handle an event. Common signals include:

- SIGINT, often sent by Ctrl+C, requests interruption.
- SIGTERM asks a process to terminate gracefully.
- SIGKILL terminates a process without allowing it to handle cleanup; use only as a last resort.
- SIGHUP is associated with terminal hangup and has application-specific behavior.

Send a signal by PID with kill, whose default is usually SIGTERM:

~~~bash
kill PID
~~~

Replace PID only with the exact process identifier you intend to target. Inspect it first:

~~~bash
ps -p PID -o pid,user,stat,comm
~~~

Never use broad kill patterns as a learning shortcut. Do not send SIGKILL to important services without a recovery plan.

## 5. Stop the practice process

Find your sleep job:

~~~bash
jobs -l
~~~

Bring it to the foreground with fg and press Ctrl+C, or send SIGTERM to the exact PID after verifying it. Do not copy a placeholder PID literally.

## 6. Process trees and resource limits

Processes can create child processes. View a tree with tools such as pstree if installed, or use ps with appropriate options. Containers and cgroups may impose limits that change what resource readings mean.

A process using high CPU or memory may be doing useful work. Check its command, owner, duration, logs, and service role before stopping it.

## 7. Exercises

1. What is a PID?
2. What is the difference between a program and a process?
3. Does Ctrl+Z usually terminate a job?
4. Which signal is generally the graceful termination request?
5. Why is SIGKILL a last resort?
6. How do you view shell-managed background jobs?
7. What should you inspect before sending a signal to a PID?

### Answers

1. Process identifier, a number used to refer to a running process.
2. A program is stored instructions; a process is a running instance.
3. No. It commonly suspends the foreground job.
4. SIGTERM.
5. It cannot be handled for cleanup, so the process may not save state or release resources normally.
6. jobs, optionally jobs -l to include PIDs.
7. Confirm the exact PID, command, owner, state, and service purpose.

## 8. Hands-on challenge

Start a 30-second sleep in the background, inspect it with jobs and ps, then stop it gracefully. Do not target any process other than the one you started.

### Example solution

~~~bash
sleep 30 &
jobs -l
ps -p "$!" -o pid,comm
kill "$!"
~~~

In Bash, $! is the PID of the most recently backgrounded job. Verify jobs output afterward. If the process has already ended, there may be nothing to stop.

## Key takeaways

- Processes are running instances identified by PIDs.
- top and ps help inspect resource use.
- Background jobs belong to the current shell's job control.
- Signals request actions; SIGTERM allows graceful handling, SIGKILL does not.
- Verify a process before signaling it.

## Further reading

- [Linux man-pages: signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html)
- [Linux man-pages: kill(1)](https://man7.org/linux/man-pages/man1/kill.1.html)
- [Linux man-pages: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html)
