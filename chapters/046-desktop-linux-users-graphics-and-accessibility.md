# Chapter 046: Desktop Linux, Users, Graphics, and Accessibility

## Goals

Learn the desktop environment's role, distinguish display server concepts at a high level, explore user accessibility settings, and troubleshoot common graphical-session problems.

## 1. Desktop components

A Linux desktop usually combines a display server or compositor, desktop environment, window manager, panels, settings tools, and applications. GNOME, KDE Plasma, and Xfce are examples of desktop environments. Distributions choose defaults, but users may install alternatives.

The terminal remains available alongside the desktop. A graphical terminal is a terminal emulator; it opens a shell session.

## 2. Display systems

Linux graphical sessions may use Wayland or X11. Wayland compositors and the X Window System have different architectures, compatibility behavior, and security models. The session type depends on distribution, desktop, and hardware. Avoid changing display-server configuration to fix an issue without checking vendor documentation.

## 3. Accessibility

Desktop environments provide tools such as screen magnification, screen readers, high contrast, larger text, keyboard navigation, sticky keys, and reduced animation. Exact names and locations vary. Explore the desktop's Accessibility settings and choose options that help the person using the computer.

Accessibility is part of usability, not an afterthought. Applications should also provide keyboard access and meaningful labels.

## 4. Inspect a desktop session

The following environment variables may identify a session:

~~~bash
printf '%s\n' "$XDG_CURRENT_DESKTOP"
printf '%s\n' "$XDG_SESSION_TYPE"
~~~

They may be empty in a terminal, server, container, or unusual desktop. Do not assume that one value fully identifies all graphical components.

## 5. Common troubleshooting

- A frozen graphical app may be only one process; save work before closing it.
- A resolution issue may involve the display server, driver, virtual machine, or monitor.
- A missing application icon may indicate a package or desktop integration issue.
- A remote desktop can have separate display and accessibility settings.
- Logs may reveal session errors but can include private information.

## 6. Exercises

1. Name two desktop environments.
2. Is a graphical terminal the same thing as the shell?
3. What are Wayland and X11?
4. Name three accessibility features.
5. Why should display-server settings not be changed casually?
6. How can you inspect the session type from a shell?
7. Is accessibility only relevant to users with permanent disabilities?

### Answers

1. GNOME and KDE Plasma; Xfce is another example.
2. No. The terminal emulator displays the shell session.
3. Technologies used for graphical display sessions; they have different architectures.
4. Screen reader, magnification, high contrast, larger text, keyboard navigation, or reduced animation.
5. A wrong change may prevent a graphical session from starting.
6. Print XDG_SESSION_TYPE, noting that it may be empty or environment-specific.
7. No. Accessibility benefits many people and situations, including temporary or situational needs.

## 7. Hands-on challenge

Explore your desktop's accessibility settings and identify one feature. Then inspect the desktop and session environment variables in a terminal. Do not change display-server configuration.

### Example solution

Open the desktop Settings application, select Accessibility, and note available features. In a terminal run printf '%s\n' "$XDG_CURRENT_DESKTOP" and printf '%s\n' "$XDG_SESSION_TYPE".

## Key takeaways

- A desktop is a collection of components, not the kernel itself.
- Wayland and X11 describe different graphical-session technologies.
- Accessibility tools are built into common desktop environments.
- Desktop defaults and settings vary by distribution.
- Consult desktop documentation before changing graphics configuration.

## Further reading

- [GNOME documentation](https://help.gnome.org/)
- [KDE Plasma documentation](https://docs.kde.org/)
- [Xfce documentation](https://docs.xfce.org/)
- [Wayland documentation](https://wayland.freedesktop.org/)
