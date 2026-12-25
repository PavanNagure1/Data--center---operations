# 08 — Data Center Operations Learning Guide

This guide turns your inventory PDF into a **hands-on study handbook** so you can confidently explain how an enterprise data center works in interviews, daily NOC shifts, or audits.

---

## 1. End-to-End Walkthrough: What Happens When a User Opens a Banking App?

1. **DNS & ISP Entry**: User hits the public domain → routed through **ISP** into **Cisco 2900 Internet Router** (`N/W-3` SL 13 or `N/W-4` SL 26).
2. **Untrusted Edge Switch**: Handed off to **Catalyst 9300 Internet Switch** (SL 14 / 27).
3. **Perimeter Firewall Inspection**: Passes through **Check Point 15600** (SL 15 / 28) — checks IP reputation, IPS signatures, allowed port (`443/HTTPS`), and NATs public IP to a DMZ VIP.
4. **DMZ & Load Balancing**: Lands on **Catalyst 9300 DMZ Switch** (SL 17 / 29) → **F5 BIG-IP 14000** (SL 22 / 34) terminates TLS/SSL, inspects HTTP payload (WAF), and chooses a healthy backend web server.
5. **Internal Segmentation**: Passes **Palo Alto PA-3220** (SL 20 / 33) confirming App-ID & strict least-privilege rule (`DMZ → App VLAN`).
6. **Core & ToR Switching**: Crosses **Catalyst WS-C6513-E** (SL 5 / 11) → **Nexus N9K-C93180YC-FX** (SL 4 / 10) → **Fiber LIU** → **HPE FlexFabric 5940** (Rack 6/8) or **Lenovo NE1032** (Rack 11).
7. **Compute Processing**: **HP DL360 Gen9/Gen10** or **IBM Power Frame** executes application logic. If encryption/PIN signing is needed, it calls **Gemalto HSM 5750** (Rack 11, SL 133)!
8. **Storage I/O (SAN)**: Server sends a database read via **dual Fibre Channel HBAs** → **HP SAN6500B / IBM 8960-F65** (Fabric A/B) → **HPE Alletra 9000** or **IBM FlashSystem 7300** (Rack 7) returns data in **<1 millisecond**!
9. **Backup (Nightly)**: Backup software writes snapshots over SAN to **HP MSL4048 Tape Library** (Racks 6/8) or **IBM LTO5** (Racks 5/9) for offline ransomware-proof recovery.

---

## 2. Day-to-Day Data Center Operations Checklist

| Frequency | Task | What to Check on *This* Inventory |
| :--- | :--- | :--- |
| **Daily** | Visual walk-through (Amber LEDs) | Check front bezels on all `DL360/DL380`, `Alletra 9000`, `FlashSystem 7300/7200`, `V7000`, `Check Point`, `Palo Alto`, `F5` |
| **Daily** | Environmental Check | Cold-aisle temp **18–27°C**, humidity **40–60% RH**, check CRAC alarms & water-leak sensors |
| **Daily** | Backup & Tape Job Verification | Confirm **MSL4048** (R6/R8) & **LTO5** (R5/R9) jobs succeeded; rotate offsite tapes |
| **Weekly** | Power & PDU Load Review | Verify **Feed A / Feed B** balance; never exceed **50% per feed** on A/B redundant racks (`R6`, `R8`, `R10`) |
| **Weekly** | HA & Failover Health | Confirm `N/W-1 ↔ N/W-2` core links, `FW` HA sync, `F5` pool status, `SAN` Fabric A & B port error counters (CRC/loss-of-sync) |
| **Monthly** | Physical Asset & Cable Audit | Reconcile **serials, asset tags, U-positions, and labels** (start with the 6 audit items in [07-complete-asset-inventory.md](07-complete-asset-inventory.md)!) |
| **Quarterly** | Firmware / Lifecycle Review | Flag **End-of-Life** gear (`Cisco 2900/1921`, `WS-C6513-E`, `HP DL380 Gen8`, `LTO5`) for refresh planning |

---

## 3. Essential Glossary (Plain English)

| Term | Meaning |
| :--- | :--- |
| **ADC / Load Balancer** | Device (`F5 BIG-IP`, `Array 2900`) that spreads user traffic across healthy servers & offloads SSL/TLS. |
| **CEC (IBM Power)** | *Central Electronics Complex* — the CPU + memory brain drawer of an IBM Power Systems frame. |
| **DMZ** | *Demilitarized Zone* — isolated buffer network between the Internet and your internal servers. |
| **FC (Fibre Channel)** | Lossless, ultra-low-latency storage network protocol (8/16/32 Gbps) used between servers and SAN arrays. |
| **HBA** | *Host Bus Adapter* — Fibre Channel network card inside a server connecting to a SAN switch. |
| **HSM** | *Hardware Security Module* (`Gemalto 5750`) — tamper-proof cryptographic vault protecting encryption keys. |
| **iLO / XClarity / LOM** | *Out-of-Band (OOB)* remote management ports letting admins control dead/frozen servers remotely. |
| **ISL** | *Inter-Switch Link* — high-speed trunk connecting two SAN switches together. |
| **kVA vs kW** | `kVA` = apparent electrical power; `kW` = real power consumed (`kW = kVA × Power Factor`). |
| **LIU** | *Lightguide Interface Unit* — passive fiber-optic patch panel organizing trunk cables safely. |
| **LPAR** | *Logical Partition* — IBM Power's hardware-isolated virtual server inside a CEC enclosure. |
| **LTO** | *Linear Tape-Open* — magnetic tape standard used for long-term air-gapped archive (`LTO5` = 1.5 TB native). |
| **MPLS** | *Multiprotocol Label Switching* — private carrier WAN linking branches securely to the DC. |
| **NAC** | *Network Access Control* (`Dell NAC`) — checks identity & compliance before letting devices onto the network. |
| **NGFW** | *Next-Generation Firewall* (`Check Point 15600`, `Palo Alto PA-3220`) — inspects apps, users & malware, not just ports. |
| **NVMe** | Ultra-fast flash storage protocol built directly for SSDs (sub-100 µs latency in `Alletra 9000` / `FS7300`). |
| **SAN** | *Storage Area Network* — dedicated high-speed network linking servers to centralized storage arrays. |
| **SD-WAN** | *Software-Defined WAN* (`VeloCloud 840`) — intelligently steers traffic across multiple ISP/MPLS/4G links. |
| **ToR** | *Top-of-Rack* switch (`FlexFabric 5940`, `NE1032`) — connects all servers in one rack to the core network. |
| **1U / 2U / 4U** | Rack height units (**1U = 1.75 inches / 44.45 mm**; standard rack = **42U**). |

---

## 4. Self-Check Quiz (Test What You Learned!)

1. **Why do Racks `N/W-1` & `N/W-2` exist separately instead of putting both `WS-C6513-E` switches in one rack?**  
   *Answer:* Physical A/B fault domain isolation — losing power, fire, or water in one rack leaves the twin rack running.

2. **Why does this DC have *both* `Check Point 15600` AND `Palo Alto PA-3220` firewalls?**  
   *Answer:* Multi-vendor defense-in-depth (e.g., perimeter vs internal segmentation) so one vendor bug cannot compromise both layers.

3. **A server's operating system freezes with a Blue Screen and loses SSH/RDP. Which device in Rack 8 lets you reboot it remotely?**  
   *Answer:* **`ILO Switch 5130 (JH324A)`** (SL 97) connecting to the server's Out-of-Band iLO management port.

4. **Why do servers connect to `HP SAN6500B` in Rack 6 *and* Rack 8 simultaneously?**  
   *Answer:* Dual-fabric (**Fabric A & B**) multipathing — zero downtime during SAN switch firmware upgrades or failures.

5. **What is the difference between a Control Enclosure (`2076-AF6`) and an Expansion Enclosure (`2076-AFF`)?**  
   *Answer:* The **Control Enclosure** holds the CPUs, cache, OS, and FC host ports; the **Expansion Enclosure** only holds extra disk drives connected via SAS.

6. **How did auditing Page 5 reveal a missing server in Rack 8?**  
   *Answer:* PDF Page 5 says `19.49 kVA`, listed items sum to `18.60 kVA` (gap = **`0.89 kVA`** = 1× `HP DL360 Gen9`), and Asset Tag **`73509`** is skipped between `73508` and `73510`.

7. **Why keep Tape Libraries (`MSL4048`, `LTO5`) when you already have ultra-fast NVMe storage?**  
   *Answer:* Air-gapped ransomware protection, lowest cost per TB, and 30-year offline archival retention.
