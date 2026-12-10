# Chapter 001: Linux Basics — What Linux Is and Where It Is Used

## Goals

By the end of this chapter, you will be able to explain what Linux is, distinguish the kernel from a distribution, identify common uses of Linux, describe a few strengths and trade-offs, and run safe commands that report basic system information. No earlier Linux experience is required.

## 1. What is Linux?

Linux is a family of operating systems built around the Linux kernel. An operating system manages a computer's hardware and provides services that programs use. It coordinates memory, processor time, storage, devices, and network connections so applications do not each need to control the hardware directly.

A useful layered picture is:

~~~text
People
  ↓
Applications: browser, editor, database, web server
  ↓
System tools and libraries: shell, package manager, C library
  ↓
Linux kernel: processes, memory, devices, filesystems, networking
  ↓
Computer hardware or virtual hardware
~~~

The kernel is the central part that communicates with hardware and coordinates resources. Technically, Linux names this kernel. In everyday conversation, people also say “Linux” when they mean a complete operating system built around it.

A kernel alone is not the whole desktop or server experience. A usable system also needs tools for logging in, running commands, managing files, installing software, and, on a desktop, drawing windows. These pieces are assembled and maintained together as a Linux distribution, often shortened to distro.

## 2. What is a distribution?

A Linux distribution combines the kernel with system utilities, libraries, an installer, a package manager, default settings, and a way to receive updates. Some distributions include a desktop environment. A server installation may start with a command line only.

Common distributions include:

- Ubuntu and Debian: widely used general-purpose distributions. Ubuntu is based on Debian and has regular and long-term-support releases.
- Fedora: a community distribution with relatively recent software and close ties to Red Hat technologies.
- Red Hat Enterprise Linux (RHEL): a commercially supported enterprise distribution.
- Linux Mint: a desktop-focused distribution based on Ubuntu or Debian editions.
- Arch Linux: a flexible rolling-release distribution that expects users to assemble and maintain more of the system.
- Alpine Linux: a small distribution often used in containers and minimal environments.

Names and defaults differ, but the core ideas—files, processes, users, permissions, and commands—transfer between distributions. Later chapters identify distribution-specific commands.

### An analogy

Think of the kernel as an engine design and a distribution as a complete vehicle assembled around it. Different vehicles may use the same kind of engine but have different controls, tools, maintenance schedules, and intended uses. The analogy is not exact, but it helps explain why Linux does not refer to only one downloadable product.

## 3. Where is Linux used?

Linux runs in many kinds of devices and environments:

- Web servers and cloud machines host websites, APIs, databases, and background jobs.
- Android uses a Linux kernel, with a different user interface and application framework above it. Routers, televisions, cameras, and appliances may also use Linux.
- Supercomputers and research systems use Linux where administrators need control over software and compute resources.
- Developer workstations use Linux tools, terminals, programming languages, containers, and local services.
- Personal computers can run distributions such as Ubuntu, Fedora, and Mint with a graphical desktop.
- Virtual machines and containers often use Linux images for isolated development or deployment environments.

The same command-line foundations appear across these settings, although an Android phone, desktop, and cloud server do not necessarily expose the same commands or administrative access.

## 4. Why learn Linux?

Linux skills are useful because the command line is available in many environments; Linux is common in software and infrastructure; commands can be scripted and repeated; users can choose distributions and inspect many system tools; and the concepts transfer to other computing environments.

Linux also has trade-offs. Some commercial applications and games may not support every distribution. Hardware support can vary. Distributions use different package managers and defaults. A command line is powerful, so a mistaken command can have a large effect. Learn what a command does before using administrator privileges or changing important files.

## 5. Open source and licenses

Linux and many programs commonly used with it are open source. In general, open-source licenses grant rights to inspect, use, modify, and share source code under stated conditions. Different projects use different licenses, so “open source” does not mean every program has identical rules or that all software is free of cost.

When using software in a project or business, read its license and follow its requirements. The Linux kernel is licensed under the GNU General Public License version 2, with a system-call exception. Other components of a distribution may use different licenses.

## 6. Try safe, read-only commands

Open a terminal in your Linux installation, virtual machine, or WSL distribution. These commands print information; they do not change your system.

~~~bash
uname -s
~~~

Prints the kernel name. On Linux the result is usually Linux.

~~~bash
uname -r
~~~

Prints the running kernel release.

~~~bash
cat /etc/os-release
~~~

Displays distribution identification fields, often including its name and version. The exact fields depend on the distribution.

~~~bash
whoami
~~~

Prints the current user name.

~~~bash
pwd
~~~

Prints the current working directory. We study directories in detail later.

~~~bash
date
~~~

Displays the system date and time. The timezone depends on system configuration.

Run one command at a time and read each result. Do not paste unfamiliar commands into an administrator terminal without understanding them.

## 7. A first look at command structure

Many commands follow this general pattern:

~~~text
command [options] [arguments]
~~~

For example:

~~~bash
uname -r
~~~

Here uname is the command and -r is an option requesting the kernel release. Options change how a command behaves. Arguments identify what it should act on. Not every command uses both. Chapter 005 explains this more fully.

Uppercase and lowercase letters can matter. The options -r and -R may mean different things. Copy commands carefully.

## 8. Distribution does not mean desktop

A distribution can be installed with a graphical desktop, as a command-line server, or as a minimal base system. The desktop environment is another component. Examples include GNOME, KDE Plasma, and Xfce. Two machines can both run Ubuntu and look different because they have different desktop environments or installed software.

Likewise, seeing a terminal does not tell you which shell is running. Bash is common, but other shells exist. Later chapters identify shells and teach their basics.

## 9. Troubleshooting your first checks

- If /etc/os-release is missing, you may be using a very minimal or unusual environment. Try uname -a for kernel information or check your distribution documentation.
- If a command is “not found,” check spelling and capitalization. Minimal systems may omit optional utilities.
- If output differs from a tutorial, the example may use another distribution, version, or shell. Compare the underlying idea and consult the manual page.
- In Windows Subsystem for Linux, Linux commands run inside the chosen WSL distribution, while Windows files and tools are a separate environment. Not every Linux desktop or hardware feature is available there.
- In a virtual machine, reported hardware is virtual hardware presented by the hypervisor. That is expected.

## 10. Exercises

Try these before checking the answers.

1. Explain the difference between the Linux kernel and a Linux distribution.
2. Name three places Linux is used.
3. Which command prints the kernel name?
4. Which file commonly identifies the installed distribution?
5. Run whoami and pwd. What does each command report?
6. Give one advantage and one trade-off of learning or using Linux.
7. Is Android exactly the same as a desktop Linux distribution? Explain.

### Exercise answers

1. The kernel manages hardware and system resources. A distribution packages it with tools, libraries, software, defaults, and updates to make a complete operating system.
2. Examples include cloud servers, phones, routers, research computers, developer workstations, and virtual machines.
3. uname -s.
4. /etc/os-release.
5. whoami prints the current account name; pwd prints the current directory.
6. Example advantage: Linux is widely used on servers and offers scriptable tools. Example trade-off: application or hardware support can vary.
7. No. Android uses the Linux kernel but has its own framework, application model, and user interface. A desktop distribution includes different system components and applications.

## 11. Hands-on challenge

Create a small system-facts note by collecting the kernel name, kernel release, distribution information, current username, and current directory. Do this without installing anything or changing system settings.

### One possible solution

Run these commands individually:

~~~bash
uname -s
uname -r
cat /etc/os-release
whoami
pwd
~~~

Write the output in your own notes. Do not publish machine-specific details such as usernames, internal hostnames, or private network information unless you intend to share them.

## Key takeaways

- Linux technically names the kernel; everyday usage often means the whole operating system.
- A distribution combines the kernel with tools, libraries, packages, defaults, and updates.
- Linux is used on servers, desktops, phones, embedded devices, research systems, and development environments.
- Distributions differ, but many foundational concepts transfer.
- Read-only information commands are a safe way to begin exploring.

## Further reading

- [The Linux Kernel documentation](https://docs.kernel.org/)
- [Linux man-pages project](https://www.kernel.org/doc/man-pages/)
- [Ubuntu documentation](https://help.ubuntu.com/)
- [Debian documentation](https://www.debian.org/doc/)
- [Fedora documentation](https://docs.fedoraproject.org/)
