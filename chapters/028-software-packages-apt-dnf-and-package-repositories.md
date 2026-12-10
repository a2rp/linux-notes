# Chapter 028: Software Packages, apt, dnf, and Repositories

## Goals

Understand packages and repositories, identify the package manager for a distribution, search and inspect packages safely, and distinguish read-only queries from system-changing operations.

## 1. Packages and repositories

A package is a software unit containing files and metadata such as version, dependencies, and maintainer information. A package manager installs, updates, verifies, and removes packages.

A repository is a source of packages and metadata. Use repositories trusted by your distribution or organization. Adding an unknown repository can install code with system privileges.

## 2. Identify your package manager

Read distribution details:

~~~bash
cat /etc/os-release
command -v apt
command -v dnf
command -v pacman
~~~

Debian and Ubuntu commonly use apt. Fedora and modern RHEL-family systems commonly use dnf. Arch Linux uses pacman. Other systems use other tools. Do not run instructions for a different distribution family.

## 3. apt examples

These examples show common commands; check your system's man apt and distribution documentation:

~~~bash
apt search package-name
apt show package-name
apt list --installed
~~~

These commands inspect package data. Installing or removing packages changes the machine and typically requires privileges:

~~~text
sudo apt install package-name
sudo apt remove package-name
~~~

Do not run those commands on production systems without authorization. Review package names, dependencies, disk impact, and source before confirming.

## 4. dnf examples

On Fedora and related systems:

~~~bash
dnf search package-name
dnf info package-name
dnf list installed
~~~

A package installation is a state-changing operation and may require administration. Use current distribution guidance; package-manager syntax and support can change.

## 5. Updating software

Refreshing repository metadata and upgrading packages are distinct actions. They may change local state and can install substantial updates. In production, follow change management, backups, maintenance windows, and vendor guidance. Read transaction summaries before accepting.

A security update policy should specify who applies updates, how they are tested, and how rollback is handled. Do not disable updates because a package operation failed; investigate the repository and error.

## 6. Repositories and trust

Before adding a repository:

1. Confirm it is official or explicitly approved.
2. Check who controls its signing key and how the key is verified.
3. Confirm distribution and release compatibility.
4. Review package names and versions it will provide.
5. Understand how to remove the repository safely.

A signing key helps authenticate repository metadata according to the package manager's trust model. It does not make an untrusted publisher trustworthy. Avoid old tutorials that recommend globally trusting arbitrary keys.

## 7. Package files versus source builds

Packages integrate software with system paths, dependencies, and updates. Building from source can be useful but requires tracking dependencies and future updates. Avoid mixing unmanaged source installs with package-managed files in system directories.

Container images and language-specific package managers are separate layers. For example, installing a Python library with pip does not necessarily install or update a system package.

## 8. Exercises

1. What is a repository?
2. Which package manager is common on Ubuntu?
3. Which package manager is common on Fedora?
4. Why should you not use package commands copied from a different distribution?
5. What should you check before adding a repository?
6. Are apt search and sudo apt install equivalent in impact?
7. Does a repository signing key prove that the publisher is benevolent?

### Answers

1. A source that provides packages and package metadata.
2. apt.
3. dnf.
4. Syntax, package names, defaults, and supported versions differ.
5. Publisher identity, trust, distribution compatibility, packages offered, and removal procedure.
6. No. Search is informational; installation changes system state and may require privileges.
7. No. It can authenticate the repository according to a trust configuration, but it does not guarantee the publisher's intent or software quality.

## 9. Hands-on challenge

Identify your distribution and inspect package-manager help and one installed-package listing. Do not install, remove, or upgrade anything.

### Example solution

On Debian or Ubuntu, run cat /etc/os-release, apt --help, and apt list --installed. On Fedora, use dnf --help and dnf list installed. If your system uses another tool, read its official documentation. Avoid publishing private repository URLs or internal package names.

## Key takeaways

- Packages bundle software and metadata; repositories provide packages and updates.
- Use the package manager for your actual distribution.
- Search and information commands differ from install/remove/update operations.
- Repositories and signing keys are part of the system trust boundary.
- Read transaction summaries and follow change-control policy.

## Further reading

- [Debian Administrator's Handbook: Debian package management](https://debian-handbook.info/browse/stable/apt.html)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [Fedora DNF documentation](https://dnf.readthedocs.io/en/latest/)
- [Arch Linux pacman documentation](https://wiki.archlinux.org/title/Pacman)
