# 03 — Compute Servers & IBM Power Systems Frames

This guide explains **every compute server and IBM Power Systems mainframe-class component** in the inventory (**55 entries**: **39 x86 rack servers** + **16 IBM Power Frame / CEC / Expansion entries**).

---

## Part A: x86 Rack Servers (39 Listed Assets)

| Model | Form Factor | Qty | Locations | Power / Unit | Total Power | CPU Generation |
| :--- | :---: | ---: | :--- | ---: | ---: | :--- |
| **HPE ProLiant DL360 Gen9** | 1U | **27** *(28?)* | R6 (14), R8 (13*) | `0.89 kVA` | `24.03 kVA` | Dual Intel Xeon E5-2600 v3/v4 |
| **HPE ProLiant DL360 Gen10** | 1U | **2** | R11 (2) | `0.89 kVA` | `1.78 kVA` | Dual Intel Xeon Scalable (1st/2nd Gen) |
| **HPE ProLiant DL380 Gen9** | 2U | **2** | R6 (1), R8 (1) | `0.56 kVA` | `1.12 kVA` | Dual Intel Xeon E5-2600 v3/v4 |
| **HPE ProLiant DL380 Gen8** | 2U | **4** | R6 (2), R8 (2) | `0.00 kVA`† | `0.00 kVA`† | Dual Intel Xeon E5-2600 v1/v2 |
| **Lenovo ThinkSystem SR635** | 1U | **2** | R6 (1), R8 (1) | `0.83 kVA` | `1.66 kVA` | Single AMD EPYC 7002/7003 (up to 64 cores!) |
| **Lenovo ThinkSystem SR590** | 2U | **2** | R11 (2) | `0.83 kVA` | `1.66 kVA` | Dual Intel Xeon Scalable |
| **Total x86 Servers** | — | **39** | **R6, R8, R11** | — | **`30.25 kVA`** | **~35.8% of total recorded DC power** |

*\*Asset Tag `73509` is missing in Rack 8 (`0.89 kVA` gap matches PDF Page 5!).*  
*†DL380 Gen8 power is recorded as `0.00 kVA` in the source PDF — likely legacy/powered-off OR omitted from measurement.*

---

### Understanding `1U` vs `2U` Rack Servers

```mermaid
flowchart TB
    subgraph ONE_U["1U Server (1.75 inches tall) — High Density"]
        D1["DL360 Gen9 / Gen10 & SR635<br/>Best for: VMware ESXi clusters,<br/>web/app tiers, containers, VDI"]
    end
    subgraph TWO_U["2U Server (3.50 inches tall) — High Expandability"]
        D2["DL380 Gen8 / Gen9 & SR590<br/>Best for: Local storage/drives, PCIe cards,<br/>databases, backup proxies, management hosts"]
    end
```

- **Why is Rack 6 mirrored by Rack 8?**  
  Both racks hold **identical clusters** (DL360 Gen9 farm + 1× DL380 Gen9 + 2× DL380 Gen8 + 1× SR635). If **Rack 6 loses power completely**, VMware HA / clustering automatically restarts workloads on **Rack 8** with minimal downtime!

---

### 1. HPE ProLiant DL360 Gen9 (Primary Compute Workhorse)

- **About:** Dense **1U dual-socket rack server** powered by Intel Xeon E5-2600 v3/v4, DDR4 SmartMemory, dual redundant PSUs, **iLO 4** remote management, and dual FC HBAs + 10GbE NICs.
- **Why it is needed:** Packs massive CPU & RAM into minimal rack height (`1U`) so the data center can run hundreds of Virtual Machines (VMs) inside just 2 racks.
- **Used for:** Virtualization hypervisor farm (VMware ESXi / Hyper-V / KVM), application servers, web servers, middleware, and microservices.
- **Inventory Summary:**
  - **Rack 6 (`6/3rd floor`)**: **14 servers** | SL `55–68` | Tags `73486–73499` | `14 × 0.89 = 12.46 kVA`
  - **Rack 8 (`8/3rd floor`)**: **13 listed** *(Tag `73509` skipped!)* | SL `84–96` | Tags `73503–73508`, `73510–73516` | `13 × 0.89 = 11.57 kVA`

---

### 2. HPE ProLiant DL360 Gen10 (Newer Generation Compute)

- **About:** Upgraded **1U dual-socket server** with Intel Xeon Scalable CPUs, faster DDR4 memory, **iLO 5** with **Silicon Root of Trust** (hardware firmware-tamper protection), and improved energy efficiency.
- **Why it is needed:** Supports newer workloads needing stronger hardware security, modern CPU instructions, and higher memory bandwidth.
- **Used for:** Critical production applications, security/management workloads, or newer virtualization cluster nodes paired with Rack 11's NE1032 switches.
- **Inventory:**
  - SL 129 | `11/3rd` | Asset: `97289` | Serial: `SGH916V4JV` | `0.89 kVA`
  - SL 130 | `11/3rd` | Asset: `97290` | Serial: `SGH916V4JS` | `0.89 kVA`

---

### 3. HPE ProLiant DL380 Gen9 & Gen8 (Expandable 2U Compute)

- **About:** The industry's classic **2U enterprise workhorse**. Double the height of the DL360 allows **more hard drive bays, more PCIe expansion slots (e.g., extra FC HBAs, GPUs, RAID cards), and larger cooling fans** that run quieter and cooler.
- **Why both Gen8 and Gen9?** Enterprise data centers refresh hardware in cycles. **Gen9** runs active production workloads (`0.56 kVA`), while **Gen8** (older DDR3 Xeon E5-2600 v1/v2 generation, recorded at `0.00 kVA`) is likely legacy, standby, or scheduled for decommissioning — **confirm live power state during physical rack audit!**
- **Used for:** Databases, backup/media servers (controlling the HP MSL4048 Tape Library!), Active Directory/DNS/DHCP, monitoring tools, or local-disk workloads.
- **Inventory:**
  - `DL380 Gen9`: SL 51 (`6/3rd`, Tag `85570`, `CN773205ZN`, `0.56 kVA`) & SL 80 (`8/3rd`, Tag `85569`, `CN773205ZR`, `0.56 kVA`)
  - `DL380 Gen8`: SL 52–53 (`6/3rd`, Tags `60141`, `60140`) & SL 81–82 (`8/3rd`, Tags `60136`, `60135`) — all `0.00 kVA`

---

### 4. Lenovo ThinkSystem SR635 (High-Core AMD EPYC 1U Server)

- **About:** Modern **1U single-socket AMD EPYC** server (up to **64 physical cores / 128 threads**, PCIe 4.0, NVMe drives, XClarity Controller management).
- **Why it is needed:** A single AMD EPYC CPU delivers the compute density of *two* older Intel CPUs while saving **per-socket software licensing costs** (huge savings for VMware, Oracle, or Windows/SQL licensing!) and lowering power draw.
- **Used for:** High-density virtualization, database licensing optimization, analytics, or modern container hosts.
- **Inventory:**
  - SL 50 | `6/3rd` | Asset: `102505` | Serial: `J3022ZAR` | `0.83 kVA`
  - SL 79 | `8/3rd` | Asset: `102508` | Serial: `J3022ZAW` | `0.83 kVA`

---

### 5. Lenovo ThinkSystem SR590 (General-Purpose 2U Server)

- **About:** Balanced **2U dual-socket Intel Xeon Scalable** server with hot-swap drives, redundant PSUs, and XClarity management.
- **Why it is needed:** Flexible 2U chassis for Rack 11 workloads requiring extra local storage or PCIe adapters alongside the DL360 Gen10 pair.
- **Used for:** Branch/SD-WAN management platforms, databases, backup proxies, or enterprise application services.
- **Inventory:**
  - SL 127 | `11/3rd` | Asset: `96937` | Serial: `J300VYB9` | `0.83 kVA`
  - SL 128 | `11/3rd` | Asset: `96936` | Serial: `J300VYB8` | `0.83 kVA`

---

## Part B: IBM Power Systems Frames (`Rack 5` & `Rack 9`)

Unlike commodity x86 servers (Intel/AMD), **Racks 5 and 9** house **enterprise IBM Power Systems frames** — mission-critical RISC architecture built for **core banking, ERP (SAP/Oracle), insurance, and high-availability AIX / IBM i / Linux workloads** that demand **99.999% uptime**.

### How an IBM Power Frame Is Built Inside

```mermaid
flowchart TB
    subgraph FRAME["IBM Power Frame (Rack 5: Frame-1 | Rack 9: Frame-4)"]
        CEC["CEC Enclosure (Central Electronics Complex)<br/>The 'Brain': IBM POWER CPUs, Enterprise RAM,<br/>Service Processor & Internal Backplane"]
        IO["IBM IO Expansion Drawers (x3 per rack)<br/>Adds extra PCIe slots for Fibre Channel HBAs,<br/>10/25G NICs & SAS Storage Adapters"]
        EXP["EXP-Enclosure-1 & EXP-Enclosure-2 (x3 per rack)<br/>External Disk / PCIe Storage Expansion Drawers"]
        TAPE["IBM LTO5 Tape Drive (x1 per rack)<br/>Direct/Local OS & Critical Data Backup"]
    end

    CEC <-->|High-Speed GX/PCIe Optical Cables| IO
    IO <-->|SAS / FC Connections| EXP
    IO -->|SAS / FC| TAPE
```

### Component Breakdown (What Each Term Means)

| Component | Plain-English Explanation | Qty (R5 + R9) |
| :--- | :--- | :---: |
| **`IBM Frame-1` / `Frame-4`** | The **physical enterprise cabinet/chassis** housing redundant power, cooling, and internal cabling for all drawers below. | 2 (`R5`: SL 38, `R9`: SL 102) |
| **`CEC-Enclosure-2`** | **Central Electronics Complex** — the actual **CPU + Memory brain** of the IBM Power server! Can be partitioned into many isolated **LPARs** (Logical Partitions — IBM's ultra-secure equivalent of VMs). | 2 (`R5`: SL 45, `R9`: SL 108) |
| **`IBM IO Expansion`** *(SL 40 typo: `"10"`)* | **I/O Drawer** — adds dozens of redundant PCIe slots so LPARs can connect to multiple SAN switches, network switches, and tape drives without crowding the CEC. | 6 (`R5`: SL 40–42, `R9`: SL 104–106) |
| **`EXP-Enclosure-1` / `EXP-Enclosure-2`** | **Expansion Enclosures** — disk/PCIe expansion shelves holding internal drives or extra hardware adapters attached to the IBM frame. | 6 (`R5`: SL 43,44,46, `R9`: SL 107,109,110) |
| **`IBM LTO5 Tape Drive`** *(SL 39 typo: `"LTOS"`)* | Dedicated **Linear Tape-Open Gen 5** drive (1.5 TB native / 3 TB compressed per tape) for local `mksysb` / OS image backups & archival. *(Also documented in [04-storage-san-and-backup.md](04-storage-san-and-backup.md).)* | 2 (`R5`: SL 39, `R9`: SL 103) |

### Why Are Power Values `0.00 kVA` for Racks 5 & 9?
In the source PDF, **all 20 items** across Rack 5 and Rack 9 show `0.00 kVA`. Enterprise IBM Power frames actually draw **significant power** (typically **3–8 kVA per frame** depending on CEC/drawers)! This means those two racks were simply **not metered/entered in the spreadsheet** — a top priority for your DC operations facility audit.
