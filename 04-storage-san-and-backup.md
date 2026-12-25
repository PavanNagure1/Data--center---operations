# 04 — Storage Arrays, SAN Switches & Tape Backup

This guide covers **every SAN Fibre Channel switch, enterprise storage array, expansion enclosure, and tape backup device** in the inventory (**27 assets** across Racks `5`, `6`, `7`, `8`, `9`, and `10`).

> **Golden Rule of Storage:** Servers (**Compute**) do *calculations*. Storage Arrays (**SAN**) hold *persistent data*. SAN Fibre Channel Switches are the **dedicated ultra-low-latency lossless highway** connecting the two!

---

## 1. Storage Tiers in This Data Center (Pyramid View)

```mermaid
flowchart TB
    T0["Tier-0: Mission-Critical All-NVMe (Rack 7)<br/>HPE Alletra 9000 (4-way NVMe) + 2x IBM FlashSystem 7300<br/>Latency: <50-100 µs | Best for: Core Databases, ERP, High IOPS"]
    T1["Tier-1: All-Flash SAN (Rack 10)<br/>IBM FlashSystem 7200 (2076-824) + 2x Storwize V7000F (2076-AF6 + AFF)<br/>Latency: Sub-ms | Best for: Production VMs, Analytics, App Data"]
    T2["Tier-2: Hybrid / Capacity SAS (Rack 10)<br/>IBM Storwize V5000 (2077-112) + V5100/V7000 Expansions (SAS/HDD)<br/>Best for: File Shares, Dev/Test, Logs, Warm Backups"]
    T3["Tier-3: Cold Archive / Air-Gapped Backup (Racks 5, 6, 8, 9)<br/>2x HP MSL4048 Tape Libraries + 2x IBM LTO5 Tape Drives<br/>Best for: Ransomware-Proof Offline Retention & Compliance"]

    T0 --> T1 --> T2 --> T3
```

---

## Part A: SAN Fibre Channel (FC) Switches (8 Switches — 2 Generations)

Unlike Ethernet (which can drop packets and retransmit), **Fibre Channel (FC)** uses **Buffer-to-Buffer Credit flow control** so storage frames **never drop** under load!

### 1. HPE StoreFabric SN6500B (`HP SAN6500B`) — 16Gb FC Switch

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (Fabric A in `R6`, Fabric B in `R8`) |
| **Power** | `1.15 kVA` each (`2.30 kVA` total) |

- **About:** High-density **2U 16 Gbps Fibre Channel switch** (Brocade B-series / Fabric OS), scaling from **48 to 96 ports** (`1.536 Tbps` aggregate bandwidth, ~700 ns latency, ISL trunking up to 128 Gbps).
- **Why it is needed:** Serves as the **primary high-port-count SAN backbone** for the 18 servers in Rack 6 and 17 servers in Rack 8 to reach storage arrays and tape libraries.
- **Inventory:**
  - SL 48 | `6/3rd` | Asset: `73482` | Serial: `USB7078029` | `1.15 kVA`
  - SL 77 | `8/3rd` | Asset: `73500` | Serial: `USB707B02F` | `1.15 kVA`

### 2. HPE SN6000B (`HP SAN600B` — typo) — 16Gb FC Switch

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (Fabric A in `R6`, Fabric B in `R8`) |
| **Power** | `0.58 kVA` each (`1.16 kVA` total) |
| **Audit Note** | PDF spells **`SAN600B`** — almost certainly **`SN6000B`** (dropped zero). |

- **About:** Compact **1U 16 Gbps Fibre Channel switch** (24–48 ports, Brocade Fabric OS, ISL encryption & compression).
- **Why it is needed:** Provides **dedicated secondary/backup/expansion FC ports** (often separating tape/replication traffic or secondary server HBAs from main production fabric).
- **Inventory:**
  - SL 49 | `6/3rd` | Asset: `73483` | Serial: `CZC729HFT7` | `0.58 kVA`
  - SL 78 | `8/3rd` | Asset: `73501` | Serial: `CZC729HFTH` | `0.58 kVA`

### 3. IBM SAN64B-6 (`8960-F65` & `8960-F64`) — Gen6 32Gb FC Switches

| Field | Detail |
| :--- | :--- |
| **Quantity** | **4** (`2× 8960-F65` in **Rack 7**, `2× 8960-F64` in **Rack 10**) |
| **Power** | `R7`: `0.23 kVA` each (`0.46 kVA`) · `R10`: `0.81 kVA` each (`1.62 kVA`) |

- **About:** Ultra-dense **1U Gen6 32 Gbps Fibre Channel switches** (IBM OEM **Brocade G620**): **48× SFP+ ports (4/8/16/32 Gb/s) + 4× QSFP ports (up to 128 Gbps)**, **100 million IOPS**, **<70 ns latency** (with no contention), and **Fabric Vision IO Insight**.
  - **`8960-F64`**: Gen6 SAN64B-6 (v1), port-side exhaust airflow.
  - **`8960-F65`**: Updated Gen6 SAN64B-6 (v2) hardware revision, port-side exhaust airflow.
- **Why it is needed:** Modern NVMe arrays (`Alletra 9000`, `FlashSystem 7300`) are *so fast* that older 16Gb switches bottleneck them. Gen6 **32Gb FC** unlocks full NVMe-over-FC speed!
- **Inventory:**
  - SL 71 | `7/3rd` | `8960-F65` | Asset: `EV002683` | Serial: `754312R` | `0.23 kVA`
  - SL 72 | `7/3rd` | `8960-F65` | Asset: `EV002684` | Serial: `7543136` | `0.23 kVA`
  - SL 111 | `10/3rd` | `8960-F64` | Asset: `102852` | Serial: `780865X` | `0.81 kVA`
  - SL 112 | `10/3rd` | `8960-F64` | Asset: `102851` | Serial: `780866L` | `0.81 kVA`

---

## Part B: Tier-0 All-NVMe Storage Arrays (`Rack 7`)

### 1. HPE Alletra 9000 (4-Way NVMe Storage)

| Field | Detail |
| :--- | :--- |
| **Quantity** | **1** |
| **Location** | `7/3rd floor` (SL 75) |
| **Power** | `1.78 kVA` |

- **About:** HPE's **flagship Tier-0 mission-critical all-NVMe storage array** (evolved from 3PAR/Primera) in a **4U chassis** featuring **4 active-active controller nodes** (`4-way`), up to **48 internal SFF NVMe SSDs** (scales to 144 NVMe / ~1.9 PiB raw), **1–3 TiB mirrored cache**, up to **48 host ports (16/32Gb FC or 10/25GbE)**, and a **100% availability guarantee**.
- **Why it is needed:** If a single controller node dies, the other **3 nodes** instantly keep serving I/O with **zero outage and zero slowdown**. Built for your absolute most critical databases and ERP systems.
- **Inventory:** SL 75 | `7/3rd` | Asset: `CV003187` | Serial: `CZ23110888` | `1.78 kVA`

### 2. IBM FlashSystem 7300

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** |
| **Location** | `7/3rd floor` (SL 73, 74) |
| **Power** | `1.21 kVA` each (`2.42 kVA` total) |

- **About:** Enterprise **2U all-NVMe control enclosure** powered by **IBM Storage Virtualize** and **FlashCore Modules (FCM)** with hardware-accelerated compression & ransomware detection inside every drive! Delivers up to **3.5M IOPS**, **<50 µs latency**, **45 GB/s bandwidth**, up to **24× 16/32Gb FC host ports**, and **HyperSwap** active-active high availability.
- **Why two units?** Having **two FlashSystem 7300 arrays** enables **active-active clustering / replication** (HyperSwap or FlashCopy) so even a total chassis failure keeps applications running!
- **Inventory:**
  - SL 73 | `7/3rd` | Asset: `EV002685` | Serial: `78E3G0A` | `1.21 kVA`
  - SL 74 | `7/3rd` | Asset: `EV002686` | Serial: `78E3G0L` | `1.21 kVA`

---

## Part C: IBM All-Flash & Hybrid Storage (`Rack 10`)

Rack 10 is an **IBM Storage Virtualize powerhouse** containing **4 controller enclosures** + **8 expansion enclosures** (`13.25 kVA` total including the two SAN64B-6 switches!).

### How Control Enclosures & Expansion Enclosures Connect

```mermaid
flowchart TB
    subgraph R10["Rack 10: IBM Storage Architecture"]
        C1["IBM FlashSystem 7200<br/>MTM 2076-824 (SL 118)<br/>NVMe Controller"]
        C2["IBM Storwize V7000F #1<br/>MTM 2076-AF6 (SL 119)<br/>All-Flash Controller"]
        E2["V7000F Expansion #1<br/>MTM 2076-AFF (SL 120)"]
        C3["IBM Storwize V7000F #2<br/>MTM 2076-AF6 (SL 123)<br/>All-Flash Controller"]
        E3["V7000F Expansion #2<br/>MTM 2076-AFF (SL 124)"]
        C4["IBM Storwize V5000 (V5010)<br/>MTM 2077-112 (SL 114)<br/>12-Bay LFF Hybrid Controller"]
        E4["V5100 Expansion<br/>MTM 2077-12G (SL 113)<br/>12-Bay LFF"]
        E5["4x V7000 SFF Expansions<br/>MTM 2076-24G (SL 115,116,117,121)<br/>+ 1x 2076-824* (SL 122)"]
    end

    C2 ===|12Gb SAS| E2
    C3 ===|12Gb SAS| E3
    C4 ===|12Gb SAS| E4
    C1 & C2 & C3 ===|12Gb SAS Daisy-Chain| E5
```

*\*SL 122 is labeled `"V7000 Expansion"` in the PDF, but **`MTM 2076-824`** is officially a **control enclosure** (FlashSystem 7200). Check rear node canisters physically!*

### Model-by-Model Guide (Rack 10)

| Model / MTM | Role | Drive Bays / Specs | Qty | Power Each | SL No. |
| :--- | :--- | :--- | :---: | ---: | :--- |
| **`2076-824` (FlashSystem 7200)** | All-NVMe Control Enclosure | 2U, 24× NVMe/FCM bays, dual active-active canisters, 256GB–1.5TB cache, ~2.3M IOPS | 1 *(+1?)* | `0.69 kVA` | 118, *(122?)* |
| **`2076-AF6` (Storwize V7000F)** | All-Flash Control Enclosure | 2U, 24× 2.5" SAS Flash bays, dual active-active RAID controllers, 16Gb FC / 10GbE | 2 | `1.84 kVA` | 119, 123 |
| **`2076-AFF` (Storwize V7000F Exp)** | All-Flash Expansion Shelf | 2U, 24× 2.5" SFF flash drives via redundant 12Gb SAS ESM canisters | 2 | `1.04 kVA` | 120, 124 |
| **`2076-24G` (V7000 Expansion)** | SFF SAS Expansion Shelf | 2U, 24× 2.5" SFF drive bays scaling capacity cheaply via 12Gb SAS | 4 | `0.69 kVA` | 115–117, 121 |
| **`2077-112` (Storwize V5000 / V5010)** | Entry/Midrange Hybrid Controller | 2U, 12× 3.5" LFF bays, 16GB cache, dual active-active canisters, DRAID | 1 | `1.04 kVA` | 114 |
| **`2077-12G` (V5100 Expansion)** | LFF SAS Expansion Shelf | 2U, 12× 3.5" LFF high-capacity drives for V5000 | 1 | `0.69 kVA` | 113 |

**Why do expansion enclosures exist?** Instead of buying expensive new CPU controllers just to add more disks, you daisy-chain **expansion shelves** (dumb disk enclosures with dual SAS expander modules) onto an existing controller!

---

## Part D: Tape Backup & Archival Systems (`Racks 5, 6, 8, 9`)

### 1. HP MSL4048 Tape Library

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (one in `6/3rd`, one in `8/3rd`) |
| **Power** | `1.15 kVA` each (`2.30 kVA` total) |

- **About:** Automated **4U robotic LTO tape library** holding **48 LTO tape cartridges** with barcode scanner, mail-slot eject, and up to 2–4 tape drives (LTO-5/6/7/8 depending on installed drive generation).
- **Why tape in an all-NVMe era?**
  1. **Ransomware defense (Air Gap):** Once a tape cartridge is unloaded/taken offsite, **no hacker on Earth can encrypt it over the network!**
  2. **Cheapest cost per TB** for 7–10 year legal/regulatory retention.
  3. **30-year archival lifespan** without consuming electricity while sitting on a shelf!
- **Inventory:**
  - SL 54 | `6/3rd` | Asset: `67811` | Serial: `MXA41120KP` | `1.15 kVA`
  - SL 83 | `8/3rd` | Asset: `CV004311` | Serial: `MXA808Z0SY` | `1.15 kVA`

### 2. IBM LTO5 Tape Drive *(SL 39 printed as `"LTOS"`)*

| Field | Detail |
| :--- | :--- |
| **Quantity** | **2** (one in `5/3rd` Frame-1, one in `9/3rd` Frame-4) |
| **Power** | `0.00 kVA` (unrecorded inside IBM frame power) |

- **About:** Standalone **Linear Tape-Open Generation 5** tape drive (**1.5 TB native / 3.0 TB compressed** per cartridge, ~140 MB/s native speed).
- **Used for:** Dedicated OS backups (`mksysb` / SAVSYS), database exports, and offline recovery media for the **IBM Power Systems frames**.
- **Inventory:**
  - SL 39 | `5/3rd` | Asset: `67762` | Serial: `68NA830` | `0.00 kVA`
  - SL 103 | `9/3rd` | Asset: `67763` | Serial: `68NA828` | `0.00 kVA`
