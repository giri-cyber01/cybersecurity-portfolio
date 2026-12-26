# Day 1 — Computer Networks, OSI Model & Packet Capture

**Date:** 2026-12-26  
**Track:** Networking Fundamentals (Security+ SY0-801 & Entry-Level SecOps Prep)  
**Environment:** Kali Linux (`7.1.5+kali-amd64`), Wireshark / Dumpcap `4.6.6`

## What I Learned
- **Computer networks & OSI 7-layer model:** Encapsulation from Application (HTTP/DNS) down to Physical (cables/RF), with MAC frames at Layer 2, IP/ICMP routing at Layer 3, and TCP/UDP ports at Layer 4.
- **DNS resolver context:** `8.8.8.8` (Google Public DNS) helps isolate LAN vs. upstream issues and spot DNS bypass/tunneling in logs.

## Hands-On Verification
- **`ip addr`:** Confirmed `lo` is up, `eth0` is `DOWN` (`NO-CARRIER`), and `wlan0` is `UP` with DHCP IPv4 `10.120.41.166/24` plus IPv6 global/link-local addresses.
- **`ip route`:** Verified default route via `10.120.41.38` (`wlan0`, metric `600`) and local subnet `10.120.41.0/24`.
- **Wireshark / Dumpcap:** Captured on `wlan0` during `ping -c 4 8.8.8.8`, observing background Google/DNS traffic (`clients6`, `signaler-pa`, `dns-admin`) mixed into the capture.

## Interview Prep Answers (Draft)
1. **OSI vs. TCP/IP:** Map symptoms to layers (e.g., `NO-CARRIER` = L1/L2, missing default route = L3).
2. **MAC vs. IP:** Switches forward frames by MAC (L2); routers forward packets across subnets by IP (L3).
3. **`ping` protocol:** ICMP (typically L3/network-layer control messaging).
4. **Missing default route:** Local `10.120.41.0/24` still works, but `8.8.8.8` fails with network unreachable.
5. **SecOps DNS bypass:** Direct `8.8.8.8` queries can indicate hardcoded resolvers, policy evasion, or C2/DNS tunneling.
