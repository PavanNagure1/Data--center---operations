# Data Center Operations — Complete Equipment & Architecture Guide

> **A complete, beginner-friendly, diagram-driven learning repository** built from the **3rd-Floor Data Center Equipment Inventory** (**133 recorded assets across 11 racks**).  
> Every single device is explained with **What it is (About)**, **Why it exists (Purpose)**, **Where it is used**, **How it works**, **Key Specs**, **Visual Diagrams (Mermaid)**, **Redundancy/HA Pairing**, and **Exact Asset Register Details**.

---

## Quick Navigation

| File | What You Will Learn |
| :--- | :--- |
| **[01-architecture-and-diagrams.md](01-architecture-and-diagrams.md)** | End-to-end visual diagrams: full DC topology, perimeter/DMZ/MPLS traffic flow, SAN Fabric A/B, IBM Power & Tape Backup, 3rd-floor rack map, and power distribution |
| **[02-network-and-security-devices.md](02-network-and-security-devices.md)** | Deep-dive into every Router, Switch, Firewall, Load Balancer (ADC), WAN Optimizer, NAC, SD-WAN, OOB iLO Switch & HSM (Racks `N/W-1` to `N/W-4`, `6`, `8`, `11`) |
| **[03-compute-servers-and-ibm-frames.md](03-compute-servers-and-ibm-frames.md)** | Deep-dive into every Server & IBM Power Systems Frame: HP DL360 Gen9/Gen10, DL380 Gen8/Gen9, Lenovo SR635/SR590, IBM Frame-1/Frame-4, CEC & Expansion enclosures |
| **[04-storage-san-and-backup.md](04-storage-san-and-backup.md)** | Deep-dive into every SAN Fibre Channel Switch, All-NVMe & Hybrid Storage Array, and Tape Backup Library (`HPE Alletra 9000`, `IBM FlashSystem 7300`, `Storwize V7000/V5000`, `HP MSL4048`, `LTO5`) |
| **[05-passive-infrastructure-and-power.md](05-passive-infrastructure-and-power.md)** | Fiber LIU patch panels, Cisco P/S entries, APC Switch, **Power Totals Reconciliation** (PDF vs Recalculated), rack cooling & A/B redundancy design |
| **[06-complete-asset-inventory.csv](06-complete-asset-inventory.csv)** | Machine-readable register of all **133 items** with category tags and audit notes (importable into Excel, NetBox, ServiceNow, or scripts) |
| **[07-complete-asset-inventory.md](07-complete-asset-inventory.md)** | Full printable Markdown table of all 133 items + rack-by-rack breakdown + **Data Audit & Anomaly Report** (including the missing Rack 8 server!) |
| **[08-dc-operations-learning-guide.md](08-dc-operations-learning-guide.md)** | Step-by-step packet & storage I/O walkthroughs, Day-to-Day DC Operations checklist, Glossary of terms, and Self-Check Quiz |

---

## Big-Picture Data Center Architecture

This diagram shows how all **11 racks on the 3rd floor** work together in a classic **redundant A/B enterprise data center design**:

```mermaid
flowchart TB
    subgraph EXT["External Connectivity (ISP & WAN)"]
        ISP["Internet ISPs"]
        MPLS["MPLS Private WAN"]
        BR["Remote Branches (SD-WAN)"]
    end

    subgraph PERIM["Network Edge & Security — Racks N/W-3 (A) & N/W-4 (B)"]
        direction LR
        R_INT["Cisco 2900 Internet Routers (x2)<br/>Cisco 1921 / Cisco 800"]
        SW_INT["Catalyst 9300 Internet Switches (x2)"]
        FW_PA["Palo Alto PA-3220 NGFW (x2)"]
        FW_CP["Check Point 15600 NGFW (x2)"]
        SW_DMZ["Catalyst 9300 DMZ Switches (x2)"]
        ADC["F5 BIG-IP 14000 (x2)<br/>Array 2900 (x2) | Riverbed SteelHead (x1)"]
        NAC["Dell NAC (x1)"]
        R_MPLS["Cisco 2900 MPLS Routers (x3)<br/>Catalyst 3850-24 MPLS Switches (x2)"]
    end

    subgraph CORE["Core Switching — Racks N/W-1 (A) & N/W-2 (B)"]
        CORE_SW["Cisco Catalyst WS-C6513-E (x2)<br/>Modular Core Chassis"]
        NEXUS["Cisco Nexus N9K-C93180YC-FX (x2)<br/>Leaf / Aggregation Switches"]
        LIU_CORE["Fiber LIU Units (R6/R7/R9 A & B)"]
    end

    subgraph COMP["Compute & App Racks — Racks 6 (A), 8 (B) & 11"]
        TOR["HPE FlexFabric 5940 (x4)<br/>Lenovo NE1032 (x2)"]
        SRV["39 x86 Servers<br/>HP DL360 Gen9 (27) & Gen10 (2)<br/>HP DL380 Gen8 (4) & Gen9 (2)<br/>Lenovo SR635 (2) & SR590 (2)"]
        ILO["HPE 5130 iLO OOB Mgmt Switch (x1)"]
        SDWAN["VeloCloud Edge 840 SD-WAN (x2)<br/>Gemalto HSM 5750 (x1)"]
        IBM_P["IBM Power Systems<br/>Rack 5: Frame-1 | Rack 9: Frame-4<br/>CEC, IO & EXP Enclosures"]
    end

    subgraph SAN_STOR["SAN Fabric & Storage — Racks 6, 7, 8 & 10"]
        FC_HP["HP SAN6500B (x2) & SAN600B (x2)<br/>16Gb FC Fabric A/B"]
        FC_IBM["IBM 8960-F65 (x2) & 8960-F64 (x2)<br/>32Gb Gen6 FC Fabric A/B"]
        TIER0["Rack 7: Tier-0 All-NVMe<br/>HPE Alletra 9000 (x1)<br/>IBM FlashSystem 7300 (x2)"]
        TIER1["Rack 10: IBM All-Flash & Hybrid<br/>FlashSystem 7200 / V7000F / V5000<br/>+ 8 Expansion Enclosures"]
        TAPE["Backup / Archive<br/>HP MSL4048 Tape Library (x2)<br/>IBM LTO5 Tape Drive (x2)"]
    end

    ISP --> R_INT --> SW_INT --> FW_CP & FW_PA
    FW_CP & FW_PA --> SW_DMZ --> ADC
    FW_CP & FW_PA --> CORE_SW
    MPLS --> R_MPLS --> CORE_SW
    BR --> SDWAN --> TOR
    NAC -.-> CORE_SW
    CORE_SW <--> NEXUS --> LIU_CORE
    LIU_CORE --> TOR
    TOR --> SRV
    ILO -.-> SRV
    SRV --> FC_HP & FC_IBM
    IBM_P --> FC_IBM
    FC_HP & FC_IBM --> TIER0 & TIER1
    FC_HP --> TAPE
    IBM_P --> TAPE
```

---

## Rack-by-Rack Summary at a Glance

| Rack / Location | Primary Role | Paired With | Assets | Calc. Power (kVA) | PDF Reported (kVA) | Status |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- |
| **`N/W-1 3rd floor`** | Core Network & Fiber Hub (Side A) | `N/W-2` | 6 | 4.07 | 4.07 | Exact match |
| **`N/W-2 3rd floor`** | Core Network & Fiber Hub (Side B) | `N/W-1` | 6 | 4.07 | 4.07 | Exact match |
| **`N/W-3 3rd floor`** | Perimeter, Firewall, DMZ, ADC, MPLS (Side A) | `N/W-4` | 12 | 6.80 | 6.80 | Exact match |
| **`N/W-4 3rd floor`** | Perimeter, Firewall, DMZ, ADC, MPLS (Side B) | `N/W-3` | 13 | 6.06 | 6.06 | Exact match |
| **`5/3rd floor`** | IBM Power Systems Frame-1 & LTO Tape (Side A) | `9/3rd` | 9 | 0.00 | — | Power unrecorded |
| **`6/3rd floor`** | Primary Compute, ToR, FC SAN & Tape (Side A) | `8/3rd` | 24 | 19.03 | 19.03 | Exact match |
| **`7/3rd floor`** | Tier-0 All-NVMe Storage & 32G FC Fabric | Standalone HA | 5 | 4.66 | — | Not on Page 5 |
| **`8/3rd floor`** | Secondary Compute, ToR, FC SAN, Tape & iLO (Side B) | `6/3rd` | 24 | **18.60** | **19.49** | **Diff: −0.89 kVA** (1 missing DL360 Gen9!) |
| **`9/3rd floor`** | IBM Power Systems Frame-4 & LTO Tape (Side B) | `5/3rd` | 11 | 0.00 | — | Power unrecorded |
| **`10/3rd floor`** | IBM SAN, All-Flash V7000F / 7200 & Hybrid V5000 | Standalone HA | 14 | 13.25 | 13.25 | Exact match |
| **`11/3rd floor`** | SD-WAN Edge, Newer Compute & HSM Security | Standalone HA | 9 | 7.86 | — | Not on Page 5 |
| **TOTAL** | **11 Racks on 3rd Floor** | **A/B Redundant** | **133** | **84.40** | — | See Audit Report |

---

## Top Data Quality Findings Discovered During Audit

Learning real-world DC operations means **never blindly trusting a spreadsheet**. Auditing the PDF uncovered 6 important findings:

1. **Missing Server in Rack 8 (`Asset Tag 73509`)**: PDF Page 5 reports `8/3rd floor = 19.49 kVA`, but the 24 listed items sum to `18.60 kVA` — an exact gap of **`0.89 kVA`**, which is the exact rating of **one `HP DL360 Gen9`**. Asset tags jump from `73508` (SL 89) straight to `73510` (SL 90)!
2. **Wrong Vendor Name on Check Point Firewalls (SL 15 & 28)**: Listed as `Cisco` in the Make column, but the **15600** is a **Check Point Software** Quantum NGFW appliance.
3. **Likely Column Shift in `N/W-3` (SL 18–20) & `N/W-4` (SL 31–33)**: Asset tags, serials, and kVA values appear shifted between `WAN Array 2900`, `APC Switch`, and `Palo Alto PA-3220` (e.g., `5A2104...` is an APC serial prefix placed on Palo Alto row 20!).
4. **OCR / Typo Errors**:
   - `IBM LTOS Tape Drive` (SL 39) → should be **`LTO5`** (matches SL 103 in Rack 9).
   - `IBM 10 Expansion` (SL 40) → should be **`IBM IO Expansion`**.
   - `HP SAN600B FC Switch` (SL 49 & 78) → likely **`SN6000B`** (dropped zero).
   - `FD025080WAW` (SL 4) → Cisco Nexus serial prefix is usually `FDO` (letter O, not zero).
5. **Model Verification Needed**:
   - `F5 BIG-IP 14000` (SL 22 & 34) — F5 makes **4000 / i4000** (and 10000/12000/i15000); verify exact model on chassis bezel.
   - `HSM Gemalto 5750` (SL 133) — Gemalto (now **Thales**) HSMs are typically SafeNet Luna / ProtectServer; verify exact model plate.
   - `IBM V7000 Expansion (MTM 2076-824)` (SL 122) — `2076-824` is actually a **FlashSystem 7200 control enclosure**, not a passive expansion drawer.
6. **Unrecorded Power**: Racks `5/3rd` (IBM Frame-1), `9/3rd` (IBM Frame-4), 4× `HP DL380 Gen8`, and 2× `Cisco P/S` show `0.00 kVA`. Real-world facility load is higher than `84.40 kVA`.

> Full details and remediation checklist are in **[07-complete-asset-inventory.md](07-complete-asset-inventory.md)**.

---

## How to Read & Learn From This Repo

1. Start with **[01-architecture-and-diagrams.md](01-architecture-and-diagrams.md)** to see how every rack connects visually.
2. Read the three hardware guides (**[02 Network & Security](02-network-and-security-devices.md)** → **[03 Compute & IBM Power](03-compute-servers-and-ibm-frames.md)** → **[04 Storage, SAN & Backup](04-storage-san-and-backup.md)**).
3. Learn cabling, fiber LIUs, and power math in **[05-passive-infrastructure-and-power.md](05-passive-infrastructure-and-power.md)**.
4. Test yourself with the packet-flow walkthroughs, glossary, and quiz in **[08-dc-operations-learning-guide.md](08-dc-operations-learning-guide.md)**.
