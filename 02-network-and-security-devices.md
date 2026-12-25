# 02 — Network, Security, WAN & Management Devices

This guide covers **every network, security, load-balancing, SD-WAN, cryptography, and out-of-band management device** in the inventory (**44 devices** across Racks `N/W-1`, `N/W-2`, `N/W-3`, `N/W-4`, `6`, `8`, and `11`).

---

## 1. Cisco Catalyst WS-C6513-E (Core Modular Chassis Switch)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (Redundant Core Pair) |
| **Locations** | `N/W-1 3rd floor` (SL 5), `N/W-2 3rd floor` (SL 11) |
| **Power** | `3.68 kVA` each (**7.36 kVA total** — highest single network power draw!) |

- **About:** A classic 13-slot enterprise modular core switch chassis (Cisco Catalyst 6500-E series). Think of it as the **central highway interchange** of the data center.
- **Why it is needed:** Aggregates all VLANs, inter-VLAN Layer-3 routing (SVIs), core links to firewalls/MPLS/Internet, and high-availability distribution across racks.
- **Used for:** Core L2/L3 routing, VSS (Virtual Switching System) pairing between `N/W-1` and `N/W-2`, high-density fiber/copper aggregation via replaceable line cards.
- **How it works:** Supervisor engines run the control plane while line cards forward packets across a high-speed backplane/fabric. Dual power supplies (`Cisco Systems Inc. P/S`, SL 6 & 12) keep it running if a PSU or grid feed fails.

```mermaid
flowchart LR
    MPLS["MPLS / Edge (N/W-3/4)"] --> C1["WS-C6513-E (N/W-1)"]
    FW["Firewalls (N/W-3/4)"] --> C2["WS-C6513-E (N/W-2)"]
    C1 <-->|VSS Virtual Switch Link| C2
    C1 & C2 --> N9K["Nexus N9K Leaf Switches"]
```

- **Inventory:**
  - SL 5 | `N/W-1` | Asset: `01HW507094` | Serial: `FOX1627GHAH` | `3.68 kVA`
  - SL 11 | `N/W-2` | Asset: `01HW507095` | Serial: `FOX1626GJGS` | `3.68 kVA`

---

## 2. Cisco Nexus N9K-C93180YC-FX V06 (Data Center Leaf / Aggregation Switch)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (Redundant Pair) |
| **Locations** | `N/W-1 3rd floor` (SL 4), `N/W-2 3rd floor` (SL 10) |
| **Power** | `0.39 kVA` each (`0.78 kVA` total) |

- **About:** Modern 1U Cisco Nexus 9300-FX data center switch offering **48× 10/25GbE SFP28 downlink ports** and **6× 40/100GbE QSFP28 uplink ports** (~3.6 Tbps switching capacity, NX-OS or ACI mode).
- **Why it is needed:** Built for **low-latency, high-bandwidth server/storage Ethernet traffic** — far faster and more efficient per watt than the legacy 6513-E (`0.39 kVA` vs `3.68 kVA`!).
- **Used for:** Modern spine-leaf / aggregation connecting `N/W-1`/`N/W-2` to ToR switches in Racks `6`, `8`, and `11` over Fiber LIUs, plus VXLAN/vPC high availability.
- **How it works:** Runs **vPC (Virtual Port Channel)** so downstream racks connect to *both* Nexus switches simultaneously with **active-active links** (no blocked Spanning-Tree ports!).
- **Inventory:**
  - SL 4 | `N/W-1` | Asset: `105902` | Serial: `FD025080WAW` *(verify `0` vs letter `O`)* | `0.39 kVA`
  - SL 10 | `N/W-2` | Asset: `105903` | Serial: `FDO2508149X` | `0.39 kVA`

---

## 3. Cisco 2900 Series Routers (Internet, MPLS & WAN Edge)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **5** total (2 Internet + 2 MPLS + 1 extra Cisco 2900) |
| **Locations** | `N/W-3` (SL 13, 24), `N/W-4` (SL 26, 36, 37) |
| **Power** | `0.46 kVA` each (`2.30 kVA` total) |

- **About:** Cisco **ISR G2 (Integrated Services Router Generation 2)** modular routers.
- **Why it is needed:** **Switches move traffic *inside* a network; routers connect *between* different networks** (your DC ↔ ISP ↔ MPLS carrier). They terminate ISP circuits, run **BGP/OSPF routing**, NAT, and WAN QoS.
- **Used for:**
  - **Internet Routers** (SL 13 & 26): Dual-ISP redundancy for public Internet access.
  - **MPLS Routers** (SL 24 & 37): Connect to private **MPLS (Multiprotocol Label Switching)** links for branch offices, banks, or DR sites.
  - **Additional Cisco 2900** (SL 36): Dedicated secondary WAN/partner/MPLS circuit.
- **Inventory:**
  - SL 13 | `N/W-3` | Internet Router | Asset: `55436` | Serial: `FGL161212NR` | `0.46 kVA`
  - SL 24 | `N/W-3` | MPLS Router | Asset: `60561` | Serial: `FGL162811A4` | `0.46 kVA`
  - SL 26 | `N/W-4` | Internet Router | Asset: `55426` | Serial: `FGL15461273` | `0.46 kVA`
  - SL 36 | `N/W-4` | Cisco 2900 Series | Asset: `60533` | Serial: `FTX1614AJ4Q` | `0.46 kVA`
  - SL 37 | `N/W-4` | MPLS Link 2900 | Asset: `55435` | Serial: `FGL162811A5` | `0.46 kVA`

---

## 4. Cisco 1921 & Cisco 800 Series Routers (Auxiliary / Branch / OOB)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **1× Cisco 1921** (SL 25), **1× Cisco 800** (SL 30) |
| **Location** | `N/W-4 3rd floor` |
| **Power** | `0.23 kVA` each (`0.46 kVA` total) |

- **About:** Compact fixed/semi-modular branch routers designed for smaller bandwidth links.
- **Why it is needed:** Avoids wasting expensive ports or throughput on a core router for low-speed links such as **vendor VPNs, leased lines, SMS/payment gateways, or out-of-band (OOB) emergency console access**.
- **Used for:** Point-to-point partner links, backup DSL/4G broadband management access, or test/staging WAN terminations.
- **Inventory:**
  - SL 25 | `N/W-4` | Cisco 1921 | Asset: `82290` | Serial: `FGL170925HC` | `0.23 kVA`
  - SL 30 | `N/W-4` | Cisco 800 | Asset: `—` *(missing)* | Serial: `FGL210123ZK` | `0.23 kVA`

---

## 5. Cisco Catalyst 9300-24 (Internet Edge & DMZ Switches)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **4** total (2× Internet + 2× DMZ) |
| **Locations** | `N/W-3` (SL 14, 17), `N/W-4` (SL 27, 29) |
| **Power** | `0.39 kVA` each (`1.56 kVA` total) |

- **About:** Enterprise 24-port **Layer-2/Layer-3 Catalyst 9300** switches (successor to 3850).
- **Why it is needed:** Creates **physically isolated switching zones** instead of mixing untrusted Internet traffic with internal servers.
  - **Internet Switches** (SL 14 & 27): Sit *outside* the firewall so routers can hand off ISP VLANs to *both* HA firewalls.
  - **DMZ Switches** (SL 17 & 29): Host the **DMZ (Demilitarized Zone)** — a buffer network where public-facing web servers, reverse proxies, and load balancers sit safely separated from internal databases!
- **Inventory:**
  - SL 14 | `N/W-3` | Internet Switch | Asset: `105901` | Serial: `SFOC2515L06R` | `0.39 kVA`
  - SL 17 | `N/W-3` | DMZ PRIMARY | Asset: `105900` | Serial: `SFOC2515L053` | `0.39 kVA`
  - SL 27 | `N/W-4` | Internet Switch | Asset: `105898` | Serial: `SFOC2515L01Q` | `0.39 kVA`
  - SL 29 | `N/W-4` | DMZ Switch | Asset: `105899` | Serial: `SFOC2515L02J` | `0.39 kVA`

---

## 6. Cisco Catalyst 3850-24 (MPLS Switches)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (Redundant Pair) |
| **Locations** | `N/W-3` (SL 23), `N/W-4` (SL 35) |
| **Power** | `0.39 kVA` each (`0.78 kVA` total) |

- **About:** 24-port stackable L3 enterprise switch (supports StackWise-480).
- **Why it is needed:** Terminates and fans out **MPLS WAN router handoffs** cleanly into redundant firewall / core ports so any MPLS router can reach either side (`N/W-3` or `N/W-4`).
- **Inventory:**
  - SL 23 | `N/W-3` | Asset: `95807` | Serial: `FCW2307F14Q` | `0.39 kVA`
  - SL 35 | `N/W-4` | Asset: `73548` | Serial: `FCW2132F09C` | `0.39 kVA`

---

## 7. Check Point 15600 (Quantum NGFW — High-End Firewall)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (Active/Standby or Active/Active HA Pair) |
| **Locations** | `N/W-3` (SL 15), `N/W-4` (SL 28) |
| **Power** | `0.78 kVA` each (`1.56 kVA` total) |
| **Audit Note** | PDF lists Make as `Cisco` — **actual vendor is Check Point Software Technologies!** |

- **About:** Carrier/data-center-grade **2U modular Next-Generation Firewall (NGFW)** (~41.2 Gbps enterprise FW throughput / ~76 Gbps ideal, ~10.1 Gbps Threat Prevention, 3 I/O expansion slots up to 100GbE, dual PSUs, RAID-1 storage, LOM).
- **Why it is needed:** Acts as the **heavy-duty security gatekeeper** protecting the data center from cyberattacks, unauthorized access, malware, and data exfiltration.
- **Used for:** Stateful packet filtering, IPS (Intrusion Prevention), VPN site-to-site tunnels, SandBlast zero-day protection, NAT, and strict zone segmentation (Internet ↔ DMZ ↔ Internal ↔ MPLS).
- **Inventory:**
  - SL 15 | `N/W-3` | Asset: `78491` | Serial: `LR201806004036` | `0.78 kVA`
  - SL 28 | `N/W-4` | Asset: `97785` | Serial: `LR201806004017` | `0.78 kVA`

---

## 8. Palo Alto Networks PA-3220 (Next-Generation Firewall)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (HA Pair) |
| **Locations** | `N/W-3` (SL 20), `N/W-4` (SL 33) |
| **Power** | PDF shows `0.00` (SL 20) & `0.23` (SL 33) — **see row-shift audit note!** |

- **About:** Enterprise **Next-Generation Firewall** using Palo Alto's **Single-Pass Architecture** (~4.5–5 Gbps FW, ~2.2 Gbps Threat Prevention, 1M concurrent sessions, 12× RJ45 + 4× 1G SFP + 4× 10G SFP+).
- **Why it is needed:** Provides **App-ID** (identifies applications regardless of port), **User-ID** (policies by user/AD group), and **Content-ID** (malware/URL/DNS filtering). Running **both Check Point AND Palo Alto** creates multi-vendor **defense-in-depth**.
- **Used for:** Internal segmentation firewall, VPN gateway, or secondary Internet/DMZ security layer.
- **Audit Alert:** SL 20's serial `5A2104T78182` matches APC's prefix (`5A2104...`), indicating rows 18–20 (`N/W-3`) and 31–33 (`N/W-4`) likely shifted in the source spreadsheet. Verify directly on chassis labels!
- **Inventory (as printed in PDF):**
  - SL 20 | `N/W-3` | Asset: `105862` | Serial: `5A2104T78182` | `0.00 kVA`
  - SL 33 | `N/W-4` | Asset: `77318` | Serial: `16201003245` | `0.23 kVA`

```mermaid
flowchart LR
    OUT["Untrusted ISP / MPLS"] --> FW1["Layer 1: Check Point 15600<br/>(High-Throughput Perimeter)"]
    FW1 --> DMZ["DMZ Zone"]
    DMZ --> FW2["Layer 2: Palo Alto PA-3220<br/>(App-ID / Internal Segmentation)"]
    FW2 --> INT["Trusted Internal Core"]
```

---

## 9. F5 BIG-IP 14000 (Application Delivery Controller / Load Balancer)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (Active/Standby HA Pair) |
| **Locations** | `N/W-3` (SL 22), `N/W-4` (SL 34) |
| **Power** | `1.15 kVA` each (`2.30 kVA` total) |
| **Audit Note** | F5 has no standard `"14000"` SKU (likely **`BIG-IP i4000` / `4000` series** or typo) — verify bezel! |

- **About:** Enterprise hardware **Application Delivery Controller (ADC)** and reverse proxy.
- **Why it is needed:** If 10,000 users hit one web server, it crashes. F5 spreads traffic intelligently across healthy backend servers, **takes a dead server out of rotation automatically**, and handles heavy **SSL/TLS encryption** so servers stay fast.
- **Used for:**
  - L4/L7 Server Load Balancing (SLB) & Global Server Load Balancing (GSLB)
  - SSL/TLS Offloading (certificate termination)
  - Optional Web Application Firewall (ASM/AWAF) blocking SQL injection & XSS
  - Traffic manipulation via **iRules**
- **Inventory:**
  - SL 22 | `N/W-3` | Asset: `988660` | Serial: `F5-UVOH-HVM` | `1.15 kVA`
  - SL 34 | `N/W-4` | Asset: `98661` | Serial: `F5-URLD-YXTV` | `1.15 kVA`

```mermaid
flowchart LR
    USERS["10,000 Users"] --> VIP["F5 BIG-IP VIP<br/>(SSL Offload + Health Check)"]
    VIP --> W1["Web Server 1 (UP)"]
    VIP --> W2["Web Server 2 (UP)"]
    VIP -.->|Skipped! Failed check| W3["Web Server 3 (DOWN)"]
```

---

## 10. Array Networks WAN Array 2900 (ADC / Link Load Balancer)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (HA Pair) |
| **Locations** | `N/W-3` (SL 18), `N/W-4` (SL 31) |
| **Power** | PDF shows `0.23` (SL 18) & `0.89` (SL 31) — **see row-shift audit note!** |

- **About:** Array Networks 1U hardware appliance (APV 2900 ADC / legacy WAN2900 optimizer; APV 2900 delivers ~21 Gbps L4 / 18 Gbps L7 / 10 Gbps SSL throughput, 32 GB RAM, 6× 1GbE + 6× 10GbE SFP+).
- **Why it is needed:** Optimizes and load-balances **multiple ISP WAN links (Link Load Balancing)** and provides SSL offloading, compression, and application failover so if ISP #1 goes down, inbound/outbound traffic seamlessly uses ISP #2.
- **Inventory (as printed in PDF):**
  - SL 18 | `N/W-3` | Asset: `106094` | Serial: `16201006483` | `0.23 kVA`
  - SL 31 | `N/W-4` | Asset: `75719` | Serial: `1803H2338` | `0.89 kVA`

---

## 11. Riverbed SteelHead (WAN Optimization Appliance)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **1** |
| **Location** | `N/W-3 3rd floor` (SL 21) |
| **Power** | `0.83 kVA` |

- **About:** Dedicated **WAN Optimization Controller (WOC)** that accelerates applications traveling over slow or high-latency WAN/MPLS links.
- **Why it is needed:** Sending the same big Excel file, email attachment, or database query repeatedly across a 10 Mbps branch link makes apps crawl. SteelHead caches repeated byte patterns locally (**data deduplication**), compresses payloads, and optimizes chatty TCP/SMB/HTTP protocols — often making branch apps **5×–50× faster** without paying for bigger ISP pipes!
- **Inventory:**
  - SL 21 | `N/W-3` | Asset: `—` *(missing)* | Serial: `FCBF8200874` | `0.83 kVA`

---

## 12. Dell NAC (Network Access Control Appliance)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **1** |
| **Location** | `N/W-3 3rd floor` (SL 16) |
| **Power** | `0.83 kVA` |

- **About:** Dedicated Dell server appliance running **Network Access Control (NAC)** software (e.g., Cisco ISE, Aruba ClearPass, Forescout, or PacketFence on Dell hardware).
- **Why it is needed:** Without NAC, *anyone* who plugs a rogue laptop into a wall jack gets onto the network. NAC asks **"Who are you? Is your device authorized and patched?"** before letting it join!
- **Used for:** 802.1X authentication, MAC authentication bypass (MAB) for printers/IoT, dynamic VLAN assignment, posture checks (antivirus/OS patches), and guest Wi-Fi portals.
- **Inventory:**
  - SL 16 | `N/W-3` | Asset: `106443` | Serial: `2CCGV52` | `0.83 kVA`

---

## 13. VMware VeloCloud Edge 840 (SD-WAN Appliance)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (HA Pair) |
| **Location** | `11/3rd floor` (SL 131, 132) |
| **Power** | `0.60 kVA` each (`1.20 kVA` total) |

- **About:** Enterprise **Software-Defined WAN (SD-WAN)** hub/edge appliance (up to 4 Gbps throughput, 400 tunnels, 6× 1GbE + 2× 10GbE SFP+, 32 GB RAM, 120 GB storage).
- **Why it is needed:** Traditional MPLS is expensive and rigid. SD-WAN bonds **multiple cheap broadband/4G/MPLS links** together, monitors packet loss/jitter in real time, and **automatically steers voice/video/ERP down the cleanest link** with encrypted overlays.
- **Used for:** Modern branch-to-DC connectivity, zero-touch provisioning of remote sites, and cloud/SaaS direct breakout.
- **Inventory:**
  - SL 131 | `11/3rd` | Asset: `97961` | Serial: `VCE0840005196` | `0.60 kVA`
  - SL 132 | `11/3rd` | Asset: `97962` | Serial: `VCE0840004868` | `0.60 kVA`

---

## 14. HSM Gemalto 5750 (Hardware Security Module)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **1** |
| **Location** | `11/3rd floor` (SL 133) |
| **Power** | `1.84 kVA` *(verify — unusually high for a single 1U HSM unless rack-grouped!)* |
| **Audit Note** | Gemalto was acquired by **Thales**; `"5750"` is not a standard SafeNet Luna/ProtectServer model — verify exact model plate on chassis! |

- **About:** A **tamper-resistant, FIPS 140-2/140-3 validated cryptographic vault** dedicated to generating, storing, and using encryption keys.
- **Why it is needed:** Storing private keys or banking PIN master keys on a normal server hard drive is dangerous — if hacked, attackers steal the keys. An HSM keeps keys locked inside specialized hardened silicon; if someone physically tries to open it, **it zeroizes (wipes) the keys instantly**.
- **Used for:** Banking/UPI/payment PIN encryption, PKI Certificate Authority (CA) root keys, TLS private key protection, database TDE master keys, and digital code signing.
- **Inventory:**
  - SL 133 | `11/3rd` | Asset: `98485` | Serial: `591611` | `1.84 kVA`

---

## 15. HPE FlexFabric 5940 (Data Center Top-of-Rack / Spine Switches)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **4** total (2× `JH398A` 4-slot + 2× `JH391A` 48XGT 6QSFP28) |
| **Locations** | `6/3rd floor` (SL 69, 70), `8/3rd floor` (SL 98, 99) |
| **Power** | `1.15 kVA` each (`4.60 kVA` total) |

- **About:** High-performance **1U Top-of-Rack (ToR) / Aggregation Data Center switches** running HPE Comware OS with **<1 µs latency**, **IRF clustering**, VXLAN/EVPN, and FCoE support:
  - **`JH398A` (4-slot modular)**: Up to 1.44 Tbps switching capacity; accepts custom 10G/40G/100G/FC interface cards.
  - **`JH391A` (fixed)**: **48× 10GBASE-T (RJ45 copper)** server ports + **6× 100GbE QSFP28** uplinks (2.16 Tbps capacity!).
- **Why it is needed:** Connects all 17–18 servers inside Racks `6` and `8` at **10 Gbps** with **100 Gbps uplinks** back to the core network (`N/W-1`/`N/W-2`).
- **Inventory:**
  - SL 69 | `6/3rd` | `JH398A` | Asset: `73484` | Serial: `CN77HLM01M` | `1.15 kVA`
  - SL 70 | `6/3rd` | `JH391A` | Asset: `73485` | Serial: `CN73HLD04J` | `1.15 kVA`
  - SL 98 | `8/3rd` | `JH398A` | Asset: `73518` | Serial: `CN77HLM001` | `1.15 kVA`
  - SL 99 | `8/3rd` | `JH391A` | Asset: `73517` | Serial: `CN73HLD04L` | `1.15 kVA`

---

## 16. Lenovo ThinkSystem NE1032 (RackSwitch ToR)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (Redundant Pair) |
| **Location** | `11/3rd floor` (SL 125, 126) |
| **Power** | `0.69 kVA` each (`1.38 kVA` total) |

- **About:** 1U low-latency data center switch with **32× 1/10GbE SFP+ fiber ports** (640 Gbps capacity, ~760 ns latency, dual hot-swap PSUs, Lenovo Cloud NOS with REST API/Ansible).
- **Why it is needed:** Provides redundant **10GbE Top-of-Rack switching** specifically for Rack 11's servers (`SR590`, `DL360 Gen10`), `VeloCloud Edge 840`, and `Gemalto HSM`.
- **Inventory:**
  - SL 125 | `11/3rd` | Asset: `96935` | Serial: `MM54200` | `0.69 kVA`
  - SL 126 | `11/3rd` | Asset: `96934` | Serial: `MM54350` | `0.69 kVA`

---

## 17. HPE FlexNetwork 5130 HI — iLO Switch (`JH324A`)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **1** |
| **Location** | `8/3rd floor` (SL 97) |
| **Power** | `0.46 kVA` |

- **About:** Managed **48-port 1GbE RJ45 + 4× 10GbE SFP+ + 1 expansion slot** Layer-3 switch (256 Gbps capacity, Comware OS, MACsec on ports 1–8) dedicated to **iLO (Integrated Lights-Out) Out-of-Band (OOB) management**.
- **Why it is needed:** Even if a server's **OS crashes, freezes, or loses its production network card**, admins can still remotely **see its screen (KVM), mount ISO installers, reboot it, and check fan/temperature health** via iLO — like having a permanent remote keyboard + monitor + power button!
- **Inventory:**
  - SL 97 | `8/3rd` | Asset: `73519` | Serial: `CN75HD70NC` | `0.46 kVA`
