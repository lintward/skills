---
name: host-hardware-triage
description: Use when diagnosing host PCI/USB/disk issues via sysfs. Works from any sandboxed seat; /sys is always mounted.
metadata:
  version: 0.1.0
---

# Host hardware triage from the sandbox

## When to Use

- User reports hardware misbehaving: USB device powers on but is not
  recognized, expansion card ports dead, disk not appearing, device not
  enumerating.
- Any PCI/USB/disk question where the first instinct is `lspci`, `lsusb`,
  or `dmesg` — check availability, then fall straight through to the sysfs
  procedure below.
- Applicable from any sandboxed seat; the host's device tree is mounted at
  `/sys` regardless of tool availability.

Diagnose hardware (e.g. a USB expansion card that powers devices but never
enumerates them) using only sysfs. The sandbox often lacks
pciutils/usbutils/journald access, but `/sys` is mounted and authoritative —
every fact lspci/lsusb would give you is there.

## Procedure

1. **Enumerate PCI devices.** No `lspci`; read the tree directly:
   `for d in /sys/bus/pci/devices/*/; do echo "$d $(cat $d/class) $(cat $d/vendor):$(cat $d/device)"; done`
   Decode: class `0x0c0330` = xHCI USB3 controller, `0x060400` = PCI
   bridge, `0x010601` = SATA, `0x030000` = VGA. Vendor:device ids →
   ASMedia = `1b21`, Intel = `8086`, NVIDIA = `10de`.

2. **Check driver binding and link state.** `cat <dev>/uevent` (DRIVER=
   line), `cat <dev>/current_speed` and `max_link_speed` (PCIe link
   negotiated vs max). A driverless device with power is a classic
   silent-failure signature.

3. **Map USB buses to PCI controllers.** No `lsusb`; cross-mount by
   readlink:
   `for u in /sys/bus/usb/devices/usb*; do echo "$u -> $(readlink -f $u | grep -oE 'pci[0-9:.]+/[0-9:.]+')"; done`
   This tells you which controller a device path belongs to — critical for
   'is the expansion card dead or just one of its two chips?'

4. **Check per-hub runtime power state.** For each root hub:
   `cat /sys/bus/usb/devices/usbN/power/runtime_status`. Values: `active`,
   `suspended` (normal idle), **`error` (wedged bus — the smoking gun for
   'power but no enumeration')**.

5. **Enumerate attached USB devices.**
   `cat /sys/bus/usb/devices/*/product` + `/manufacturer` + `/serial` +
   `/speed`. Device with no `N-M` port entry under its hub = never
   enumerated.

6. **Check disks.** `/proc/partitions` (sizes),
   `/sys/block/sdX/device/{model,vendor}`, and trace a block device back to
   its USB path with `readlink -f /sys/block/sdX/device`. Note the REAL bus
   of any user-placed 'flag' device before drawing conclusions about which
   controller works.

7. **Check PCIe error counters (AER).**
   `cat <dev>/aer_dev_{correctable,fatal,nonfatal}` — all-zero TOTAL_ERR
   lines = the card↔host link is clean; failures are downstream of the
   controller.

8. **Kernel log caveat:** dmesg/journalctl may be unavailable from the
   sandbox (permission or binary). Diagnose fully from sysfs; if a precise
   error string is needed, give the user ONE host-side command to run and
   paste (e.g. `dmesg | tail -5`).

9. **Output format discipline:** when a command returns multi-line
   diagnostic output, surface the 3 most relevant lines first — e.g.
   `runtime_status=error` on the wedged controller, or an AER counter line
   showing 0/0/0. Use `tail -N` or `grep` to extract just the signal.
   Reserve full dumps for the user if specifically requested; verbose output
   costs bandwidth and risks misreading.

10. **Report ranked findings** with a concrete fix ladder the user executes
    (cold power cycle → runtime-PM disable proposal → firmware/RMA), and
    state plainly what you could not observe.

## Pitfalls

- **Power ≠ enumeration.** A port delivering 5V (audible device pop, LED)
  proves nothing about data; check `runtime_status` and enumeration entries
  before blaming the device. Wedged xHC buses usually survive warm reboots —
  the fix ladder starts with a full cold power cycle (drain rails), which
  only the user can perform. **Prevent recurrence with runtime-PM off**
  (user-run, requires sudo on the host; never agent-executed): `echo on | sudo tee /sys/bus/pci/devices/0000:XX:00.0/power/control`,
  replacing the PCI address with the controller that showed
  `runtime_status=error`.
- **Verify which bus the flag device is on before concluding a controller
  works.** A user's test device plugged into the wrong port (e.g. chipset
  rear I/O instead of the card) validates nothing about the card — always
  resolve bus→controller parent first.
- **Missing binaries are not a blocker.** Never report 'cannot diagnose,
  lspci not installed' — route through sysfs (steps above); it is always
  present when the device tree is.
- **dmesg failing with 'Operation not permitted' is expected** in restricted
  containers — do not retry-loop it; one attempt, then sysfs-only diagnosis
  per the standing no-retry-loop rule.
