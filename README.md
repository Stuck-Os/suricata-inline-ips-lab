# Suricata Inline Intrusion Prevention System (IPS) Lab

An automated, host-based inline **Intrusion Prevention System (IPS)** built on **Ubuntu Server 26.04** using **Suricata 8.0.3** and Linux **`iptables` NFQUEUE**, validated against multi-vector reconnaissance and scanning attacks launched from **Kali Linux**.

---

## Architecture & Packet Flow

Unlike a passive Intrusion Detection System (IDS) that only logs alerts, this lab places Suricata **inline** in the kernel packet path using `NFQUEUE` (`-q 0`):

```text
[Kali Linux Attacker]
        │  (ICMP Ping / HTTP Curl / Nmap SYN Scan)
        ▼
[Ubuntu Server: iptables INPUT/OUTPUT] ──► [NFQUEUE Queue 0]
                                                  │
                                           [Suricata IPS Engine]
                                            ├── Safe Traffic  ──► ACCEPT
                                            └── Attack Match  ──► DROP (Logged to fast.log)

