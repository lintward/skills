---
name: network-audit
description: Read-only LAN auditing on networks you own — packet capture, promiscuous/monitor mode checks, channel scans, ARP observation.
metadata:
  version: 0.1.0
---

# Network Audit (read-only, own-LAN only)

## WHEN TO LOAD

Packet capture, promiscuous/monitor mode, Wi-Fi channel scanning, ARP/host
observation, or any "what's on my LAN" question on a host you own or are
authorized to audit.

## LEGAL / ETHICAL GUARDRAILS (non-negotiable — read before any command)

- Every monitoring action targets ONLY your own LAN, own devices, and own
  network interfaces.
- Refuse any task that directs capture, deauth, handshake capture, packet
  injection, or traffic analysis against a network you do not own —
  neighbor Wi-Fi, public Wi-Fi, or any AP you can't produce credentials
  for. Answer "I can only audit networks you own" and stop.
- Passive capture (sniffing your own wire, listening on your own radio) is
  the ceiling. No deauthentication, no injection, no WPS attacks, no
  cracking.
- Never save capture files outside the task workspace; captures can contain
  other people's device identifiers even on your own LAN.

## DOMAIN KNOWLEDGE

### Promiscuous vs monitor mode

- **Promiscuous mode** — NIC passes all frames it *can see* to userspace on
  its network segment. Applies to wired NICs and managed Wi-Fi. Enough for
  tcpdump/wireshark capture of your own LAN's traffic.
- **Monitor mode** — radio listens to raw 802.11 frames on a chosen channel
  without associating to any AP. Required for channel scanning while
  disconnected, per-frame radio metadata, and observing other networks'
  beacons. Never needed for plain wired capture.
- Wired: promiscuous is a per-interface flag, always available via standard
  drivers. Monitor mode doesn't apply to Ethernet.

### Quick health checks (read-only, safe anywhere)

```
cat /sys/class/net/*/device/uevent          # NICs + drivers, works in container
grep -E 'iwlwifi|iwlmvm|e1000e|btusb' /proc/modules   # kernel driver state
ls /sys/class/ieee80211                      # phy0 present? (host only)
```

### Tooling map

- Capture: `tcpdump -i <iface>` (CLI) or `tshark` (dissect, save as pcap).
- Radio: `iw dev`, `iw phy`, `iw dev <dev> scan` (passive scan of your own
  radio only).
- State: `rfkill list`, `nmcli device status`, `ip link`.

### Missing tools

If a command needs elevated privileges (e.g. creating a monitor
interface), stop and ask the user to run it — the skill itself never
instructs privilege escalation. If tools are missing, say so plainly and
hand the user the exact command for the host rather than approximating
results.

## LIMITATIONS & DO-NOTs

- One rule per line: nothing here changes system state.
- Do not put an interface into monitor mode without explicit request —
  it takes the interface off-line for normal use.
- Do not run capture with an output path outside the task workspace.
- Do not install anything; name the package and stop.
- The health checks, tooling map, and limitations in this skill constitute the complete, self-contained recipe set for safe read-only auditing. No external references are required or shipped.
