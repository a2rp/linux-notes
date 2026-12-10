# Chapter 055: Printing, Devices, and Common Desktop Tasks

## Goals

Learn where desktop device settings live, inspect printer and USB information safely, understand common print-system terms, and troubleshoot without changing system services blindly.

## 1. Desktop device settings

Desktop environments provide settings for displays, keyboard, mouse/touchpad, sound, Bluetooth, printers, and accessibility. Names and layouts vary. Use the environment's Settings application and distribution documentation.

Hardware may need drivers or firmware. Prefer supported packages from the distribution or hardware vendor.

## 2. Printing concepts

Many Linux desktop systems use CUPS, the Common UNIX Printing System, to manage printers and queues. A printer queue represents a configured destination and its options. Network printers may be reachable through IPP or another supported protocol.

Inspect available commands and queues only if installed:

~~~bash
command -v lpstat
lpstat -p
lpstat -d
~~~

If the tool is missing, use the desktop's Printers settings. Do not print private documents during practice.

## 3. USB and devices

Read-only device listing tools may include lsusb and lsblk:

~~~bash
lsusb
lsblk
~~~

These can show hardware identifiers and mounted storage. Redact sensitive details before sharing. Use the system's safe-eject procedure for removable storage.

## 4. Troubleshooting

- Confirm the device is powered and connected.
- Check desktop settings and current queue state.
- Inspect recent relevant logs without sharing private data.
- Verify that the expected driver and firmware are supported.
- Avoid restarting print or Bluetooth services without checking their impact.
- For removable disks, unmount or eject safely before disconnecting.

## 5. Exercises

1. What does a printer queue represent?
2. Which print system is common on Linux desktops?
3. Why use a safe-eject process for removable storage?
4. Where should you inspect display or keyboard settings?
5. Why redact lsusb output before sharing?
6. Should you restart a system service immediately when printing fails?
7. Where should drivers and firmware come from?

### Answers

1. A configured print destination and its options.
2. CUPS.
3. Pending writes may otherwise be lost or filesystem data may be damaged.
4. The desktop environment's Settings application or official documentation.
5. It can reveal hardware identifiers and environment details.
6. No. First check queue status, device connection, logs, and documentation.
7. Supported distribution repositories or the hardware vendor's official source.

## 6. Hands-on challenge

Inspect whether a printer queue is configured and list connected USB devices on your own machine. Do not submit or delete print jobs.

### Example solution

~~~bash
lpstat -p
lsusb
~~~

If commands are unavailable, inspect the desktop settings and note the printer state. Avoid exposing serial numbers or private network printer addresses.

## Key takeaways

- Desktop settings manage many hardware and accessibility options.
- CUPS and printer queues are common, but not universal.
- Drivers and firmware should come from trusted supported sources.
- Eject removable storage safely.
- Inspect before restarting services or changing device configuration.

## Further reading

- [CUPS documentation](https://www.cups.org/documentation.html)
- [GNOME help](https://help.gnome.org/)
- [KDE documentation](https://docs.kde.org/)
- [Linux kernel device documentation](https://docs.kernel.org/)
