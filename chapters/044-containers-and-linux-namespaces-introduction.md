# Chapter 044: Containers and Linux Namespaces — Introduction

## Goals

Understand the difference between a container and a virtual machine, learn the kernel features behind container isolation, inspect container images safely, and recognize that containers are not a complete security boundary by themselves.

## 1. What is a container?

A container packages an application and its user-space dependencies so it can run consistently in an environment. Linux containers share the host kernel. They are not full virtual machines with a separate kernel.

A VM virtualizes hardware and runs its own guest kernel. Containers are usually lighter, but isolation and security depend on configuration, kernel, runtime, and host controls.

## 2. Namespaces and cgroups

Linux namespaces isolate views of system resources such as process IDs, network interfaces, mount points, and users. Control groups (cgroups) account for and limit resource use such as CPU and memory.

Container runtimes combine these and other mechanisms, including capabilities, seccomp, filesystem controls, and networking. Configuration matters: a privileged container or one with sensitive host mounts can weaken isolation substantially.

## 3. Images and containers

A container image is a template made of filesystem layers and metadata. A container is a running instance created from an image. Images should come from trusted publishers and be scanned or verified according to policy.

Avoid running unknown images with root privileges, host networking, privileged mode, or broad host-directory mounts.

## 4. Inspect local tools

A container runtime such as Podman or Docker may or may not be installed:

~~~bash
command -v podman
command -v docker
~~~

If available, read the runtime's documentation and inspect local images. Do not install a runtime or run a remote image for this introductory exercise.

## 5. Security boundaries

Containers share the host kernel; a kernel vulnerability or unsafe configuration can affect the host. Use least privilege, minimal images, trusted sources, limited capabilities, read-only filesystems when appropriate, resource limits, and timely updates.

Do not place secrets in image layers or bake credentials into Dockerfiles. Removing a secret in a later layer does not necessarily remove it from earlier image history.

## 6. Exercises

1. Do Linux containers normally run a separate guest kernel?
2. What do namespaces isolate?
3. What do cgroups help manage?
4. Why is privileged mode risky?
5. Does an image become trustworthy because it runs in a container?
6. Why should secrets not be baked into image layers?
7. Name two ways a VM differs from a container.

### Answers

1. No. They usually share the host kernel.
2. Views of resources such as processes, networks, mounts, and users.
3. Resource accounting and limits such as CPU and memory.
4. It may grant broad host-level capabilities and weaken isolation.
5. No. Source trust, vulnerabilities, configuration, and runtime behavior still matter.
6. Earlier layers may retain the secret even if a later layer deletes it.
7. A VM typically has a guest kernel and virtual hardware; a container shares the host kernel and isolates processes using kernel features.

## 8. Hands-on challenge

Check whether Podman or Docker is installed and read its version/help output. Do not pull or run an untrusted image.

### Example solution

~~~bash
command -v podman
command -v docker
~~~

If one runtime is installed, consult its official documentation for a read-only version command. Record which runtime is available and whether it needs a daemon or rootless configuration.

## Key takeaways

- Containers package applications but generally share the host kernel.
- Namespaces isolate views; cgroups manage resource limits.
- A container runtime's configuration determines much of the security posture.
- Use trusted images and least privilege.
- Do not put secrets into image layers.

## Further reading

- [Linux kernel namespaces documentation](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [Linux kernel cgroup v2 documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Podman documentation](https://docs.podman.io/)
- [Docker documentation](https://docs.docker.com/)
