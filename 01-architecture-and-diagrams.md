# 01 — Architecture & Visual Diagrams

All diagrams below use **Mermaid** so they render natively on GitHub and in VS Code. Together they explain the complete **3rd-floor Data Center** from five complementary angles.

---

## 1. Physical Rack Floorplan (A/B Redundancy Concept)

A well-designed data center separates paired equipment into **Side A** and **Side B** racks (ideally fed by separate UPS / PDU power feeds and separate fiber pathways) so losing an entire rack or power feed does **not** cause an outage.

```mermaid
flowchart LR
    subgraph ROW_NW["Network & Security Zone"]
        NW1["N/W-1 (Side A)<br/>Core + Fiber Hub<br/>4.07 kVA | 6 items"]
        NW2["N/W-2 (Side B)<br/>Core + Fiber Hub<br/>4.07 kVA | 6 items"]
        NW3["N/W-3 (Side A)<br/>Edge / FW / DMZ / MPLS<br/>6.80 kVA | 12 items"]
        NW4["N/W-4 (Side B)<br/>Edge / FW / DMZ / MPLS<br/>6.06 kVA | 13 items"]
    end

    subgraph ROW_COMP["Compute & Storage Zone"]
        R5["Rack 5 (Side A)<br/>IBM Frame-1 + LTO5<br/>Power N/R | 9 items"]
        R6["Rack 6 (Side A)<br/>HP/Lenovo + SAN + MSL<br/>19.03 kVA | 24 items"]
        R7["Rack 7 (Tier-0)<br/>Alletra 9000 + FS7300<br/>4.66 kVA | 5 items"]
        R8["Rack 8 (Side B)<br/>HP/Lenovo + SAN + iLO<br/>18.60 kVA* | 24 items"]
        R9["Rack 9 (Side B)<br/>IBM Frame-4 + LTO5<br/>Power N/R | 11 items"]
        R10["Rack 10 (IBM SAN)<br/>SAN64B-6 + V7000/V5000<br/>13.25 kVA | 14 items"]
        R11["Rack 11 (Edge/Sec)<br/>NE1032 + SD-WAN + HSM<br/>7.86 kVA | 9 items"]
    end

    NW1 ---|Fiber A| R6
    NW1 ---|Fiber A| R7
    NW1 ---|Fiber A| R9
    NW2 ---|Fiber B| R6
    NW2 ---|Fiber B| R7
    NW2 ---|Fiber B| R9
    NW3 <-->|HA Pair| NW4
    NW1 <-->|Core VPC/VSS| NW2
    R5 <-->|HA Cluster| R9
    R6 <-->|HA Cluster| R8
```

*\*Rack 8 calculates to `18.60 kVA` from listed items vs `19.49 kVA` reported in PDF Page 5 (`-0.89 kVA` = missing `HP DL360 Gen9`, Asset Tag `73509`).*

---

## 2. North–South Traffic Flow (Internet, DMZ, Security & MPLS)

**North–South traffic** flows between the outside world (users, branches, partners) and your internal servers.

```mermaid
sequenceDiagram
    autonumber
    actor User as External User / Branch
    participant ISP as ISP / MPLS Carrier
    participant RTR as Cisco 2900 Router<br/>(Internet or MPLS)
    participant ISW as Catalyst 9300<br/>Internet Switch
    participant FW as Check Point 15600 /<br/>Palo Alto PA-3220
    participant DMZ as Catalyst 9300<br/>DMZ Switch
    participant LB as F5 BIG-IP 14000 /<br/>Array 2900 ADC
    participant CORE as Catalyst 6513-E /<br/>Nexus 93180YC-FX
    participant SRV as App Server<br/>(Rack 6 / 8 / 11)

    User->>ISP: HTTPS Request (e.g., Portal / Banking App)
    ISP->>RTR: Delivers packet via BGP / MPLS
    RTR->>ISW: Hands off untrusted traffic
    ISW->>FW: Inspected at Firewall (Zone: Outside -> DMZ)
    Note over FW: Deep Packet Inspection, IPS,<br/>App-ID, Anti-Bot, SSL/TLS policy
    FW->>DMZ: Permitted traffic enters DMZ VLAN
    DMZ->>LB: Hits Virtual IP (VIP) on Load Balancer
    Note over LB: SSL Offload, Health Check,<br/>WAF & Pool Server Selection
    LB->>FW: Forwarded (Zone: DMZ -> Internal)
    FW->>CORE: Verified internal traffic
    CORE->>SRV: Routed over 10G/40G/100G to ToR & Server
    SRV-->>User: Response flows back symmetrically
```

### Why Two Firewall Brands (`Check Point 15600` + `Palo Alto PA-3220`)?
Many enterprise data centers use **Defense-in-Depth (Sandwich Architecture)** — e.g., **one brand for Perimeter/Internet-DMZ** and **another brand for Internal Segmentation / VPN / MPLS**, so a single vendor software bug or zero-day cannot bypass both security layers at once.

---

## 3. East–West Data Center Fabric (Core → Aggregation → ToR → Servers)

**East–West traffic** is server-to-server communication inside the data center (web → app → database → backup).

```mermaid
flowchart TB
    subgraph CORE["Core Layer (N/W-1 & N/W-2)"]
        C65A["Catalyst WS-C6513-E<br/>N/W-1 (SL 5)"]
        C65B["Catalyst WS-C6513-E<br/>N/W-2 (SL 11)"]
        N9KA["Nexus N9K-C93180YC-FX<br/>N/W-1 (SL 4)"]
        N9KB["Nexus N9K-C93180YC-FX<br/>N/W-2 (SL 10)"]
    end

    subgraph LIU["Structured Fiber Patching"]
        LIUA["LIU Units A (R6/R7/R9)"]
        LIUB["LIU Units B (R6/R7/R9)"]
    end

    subgraph TOR["Top-of-Rack (ToR) Switches"]
        R6T["Rack 6: FlexFabric 5940<br/>JH398A + JH391A"]
        R8T["Rack 8: FlexFabric 5940<br/>JH398A + JH391A"]
        R11T["Rack 11: Lenovo NE1032<br/>(x2 HA Pair)"]
    end

    subgraph SERVERS["Compute Hosts"]
        S6["Rack 6 Servers (18)<br/>14x DL360 G9, 1x DL380 G9<br/>2x DL380 G8, 1x SR635"]
        S8["Rack 8 Servers (17 listed*)<br/>13x DL360 G9, 1x DL380 G9<br/>2x DL380 G8, 1x SR635"]
        S11["Rack 11 Servers (4)<br/>2x DL360 G10<br/>2x Lenovo SR590"]
    end

    subgraph OOB["Out-of-Band (OOB) Management"]
        ILO["HPE 5130 HI (JH324A)<br/>Rack 8 (SL 97)"]
    end

    C65A <-->|Core Trunk| C65B
    C65A --> N9KA
    C65B --> N9KB
    N9KA <-->|vPC Peer Link| N9KB
    N9KA --> LIUA --> R6T & R8T & R11T
    N9KB --> LIUB --> R6T & R8T & R11T
    R6T --> S6
    R8T --> S8
    R11T --> S11
    ILO -.->|iLO / XClarity Mgmt| S6 & S8 & S11
```

---

## 4. Storage Area Network (SAN) — Dual-Fabric A/B Architecture

In enterprise storage, servers **never** share a single switch with storage arrays. They connect over **two completely isolated Fibre Channel (FC) fabrics** (**Fabric A** and **Fabric B**) so maintenance or failure of one switch never drops storage access (multipathing via MPIO/PowerPath/DM-Multipath keeps I/O alive!).

```mermaid
flowchart LR
    subgraph HOSTS["Servers & IBM Power Frames"]
        H6["Rack 6 Servers (18)<br/>Dual HBA: Port1=A, Port2=B"]
        H8["Rack 8 Servers (17)<br/>Dual HBA: Port1=A, Port2=B"]
        H59["Rack 5 & 9 IBM Frames<br/>Dual FC HBAs"]
    end

    subgraph FABA["SAN Fabric A (Path A)"]
        S65A["HP SAN6500B (R6)<br/>16Gb FC"]
        S60A["HP SAN600B (R6)<br/>16Gb FC"]
        I65A["IBM 8960-F65 (R7)<br/>32Gb Gen6 FC"]
        I64A["IBM 8960-F64 (R10)<br/>32Gb Gen6 FC"]
    end

    subgraph FABB["SAN Fabric B (Path B)"]
        S65B["HP SAN6500B (R8)<br/>16Gb FC"]
        S60B["HP SAN600B (R8)<br/>16Gb FC"]
        I65B["IBM 8960-F65 (R7)<br/>32Gb Gen6 FC"]
        I64B["IBM 8960-F64 (R10)<br/>32Gb Gen6 FC"]
    end

    subgraph STORAGE["Storage Arrays & Tape Backup"]
        A9K["HPE Alletra 9000<br/>4-way NVMe (Rack 7)"]
        FS73["IBM FlashSystem 7300<br/>x2 NVMe (Rack 7)"]
        IBM10["Rack 10 IBM Storage<br/>FS7200 | V7000F x2 | V5000<br/>+ 8 Expansion Drawers"]
        MSL["HP MSL4048 Tape Library<br/>x2 (Racks 6 & 8)"]
    end

    H6 & H8 -->|HBA Port 1| S65A & S60A
    H6 & H8 -->|HBA Port 2| S65B & S60B
    H59 -->|FC A| I65A & I64A
    H59 -->|FC B| I65B & I64B
    S65A & S60A --> A9K & FS73 & MSL
    S65B & S60B --> A9K & FS73 & MSL
    I65A & I64A --> FS73 & IBM10
    I65B & I64B --> FS73 & IBM10
```

---

## 5. Power Distribution Overview (Recorded kVA by Rack)

```mermaid
xychart-beta
    title "Recorded Power Load by Rack (kVA)"
    x-axis ["N/W-1", "N/W-2", "N/W-3", "N/W-4", "R5*", "R6", "R7", "R8**", "R9*", "R10", "R11"]
    y-axis "Power (kVA)" 0 --> 22
    bar [4.07, 4.07, 6.80, 6.06, 0.0, 19.03, 4.66, 18.60, 0.0, 13.25, 7.86]
```

- **Note `*`:** Racks `5/3rd` and `9/3rd` (IBM Power Frames) have `0.00 kVA` recorded in the PDF — actual draw must be measured from rack PDUs!
- **Note `**`:** Rack `8/3rd` sums to `18.60 kVA` across listed rows vs `19.49 kVA` reported on PDF Page 5 (`−0.89 kVA` gap = missing `HP DL360 Gen9`, Asset Tag `73509`).
- **Peak Load:** Compute racks (`R6` = `19.03 kVA`, `R8` = `18.60–19.49 kVA`) consume **~44.6%** of all recorded power, followed by IBM Storage (`R10` = `13.25 kVA`, **15.7%**).
