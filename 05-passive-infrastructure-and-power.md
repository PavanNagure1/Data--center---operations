# 05 — Passive Infrastructure, Power & Cooling

Even the most expensive servers and firewalls fail without clean **fiber patching**, **redundant power distribution**, and **proper airflow**. This guide explains the passive & power items in the inventory plus the complete **Power Reconciliation**.

---

## 1. Fiber LIU Units (Lightguide Interface Units — 10 Entries)

| Rack | Labels in PDF | SL No. | Count |
| :--- | :--- | :--- | ---: |
| `N/W-1 3rd floor` | `R6 A`, `R7 A`, `R9 A` Fiber LIU Units | 1, 2, 3 | 3 |
| `N/W-2 3rd floor` | `R6 B`, `R7 B`, `R9 B` Fiber LIU Units | 7, 8, 9 | 3 |
| `6/3rd floor` | Fiber LIU Unit (3rd floor to 4th floor) | 47 | 1 |
| `8/3rd floor` | Fiber LIU Unit (3rd floor to 4th floor) | 76 | 1 |
| `9/3rd floor` | `R9 A`, `R9 B` Fiber LIU Units | 100, 101 | 2 |

- **About:** A **passive optical fiber patch panel** (uses **0.00 kVA** power) that terminates, protects, splices, and organizes delicate fiber-optic backbone cables (usually LC duplex connectors).
- **Why it is needed:** Imagine pulling a 24-core trunk fiber cable directly into a switch — every time you unplug a port, you risk snapping the whole trunk! An LIU **anchors the permanent trunk cable safely inside a tray** and lets technicians use short, replaceable **fiber patch cords**.
- **Look at the naming convention — it's brilliant!**
  - `R6 A` = Trunk linking **Rack 6** via **Path A** (terminates in `N/W-1`).
  - `R6 B` = Redundant trunk linking **Rack 6** via **Path B** (terminates in `N/W-2`).
  - `3rd floor to 4th floor` = Vertical **riser fiber** connecting this DC hall to the 4th-floor floor/distribution switches!

```mermaid
flowchart LR
    SW1["Nexus N9K (N/W-1)"] -- "Short Patch Cord" --> LIU_A["R6 A LIU (N/W-1)"]
    LIU_A == "Permanent Overhead Trunk Fiber (Path A)" ==> R6_LIU["Rack 6 LIU"]
    R6_LIU -- "Short Patch Cord" --> TOR6["FlexFabric 5940 (Rack 6)"]
```

---

## 2. Cisco Systems Inc. P/S (Power Supply Entries)

- **Locations:** `N/W-1` (SL 6), `N/W-2` (SL 12) | **Power:** `0.00 kVA` (accounted under chassis).
- **About:** External/modular **power supply shelf or redundant PSU unit** associated with the **Cisco Catalyst WS-C6513-E** chassis (`3.68 kVA` each).
- **Why it is needed:** Modular core switches accept **dual AC/DC power supplies** plugged into **separate UPS feeds (Feed A & Feed B)** so one tripped breaker never drops the core network.

---

## 3. APC Switch (Power / Rack Management Switch)

- **Locations:** `N/W-3` (SL 19), `N/W-4` (SL 32)
- **About:** **APC (Schneider Electric)** rack equipment — typically an **APC Switched Rack PDU** (remote outlet power cycling & per-outlet metering) or **APC NetShelter/KVM management switch**.
- **Why it is needed:** Lets admins **remotely hard-reboot a hung router or firewall** by toggling power on a single outlet over the network — saving a 2:00 AM drive to the data center!
- **Audit Alert:** Verify serials (`5A2104778193` and `5A2104T78182`) and kVA ratings against the neighboring `WAN Array 2900` and `Palo Alto PA-3220` rows due to the **suspected column shift** in `N/W-3` and `N/W-4`!

---

## 4. Complete Power Reconciliation (PDF Page 5 vs Recalculated)

> **What is kVA?** Apparent power = Voltage × Current ÷ 1,000.  
> For IT equipment with a Power Factor (PF) ≈ **0.95**, **1 kVA ≈ 0.95 kW (950 Watts)** of real power — and **1 kW of IT heat ≈ 3,412 BTU/hr** of cooling needed!

| Rack / Location | Items | Calculated Sum (kVA) | PDF Page 5 Total (kVA) | Difference | Estimated Real Power (~0.95 PF, kW) | Est. Heat Load (BTU/hr) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `N/W-1 3rd floor` | 6 | 4.07 | 4.07 | `0.00` | 3.87 kW | ~13,190 |
| `N/W-2 3rd floor` | 6 | 4.07 | 4.07 | `0.00` | 3.87 kW | ~13,190 |
| `N/W-3 3rd floor` | 12 | 6.80 | 6.80 | `0.00` | 6.46 kW | ~22,040 |
| `N/W-4 3rd floor` | 13 | 6.06 | 6.06 | `0.00` | 5.76 kW | ~19,640 |
| `5/3rd floor` *(IBM Frame-1)* | 9 | 0.00 | *(Not listed)* | — | *Unrecorded* | *Unrecorded* |
| `6/3rd floor` | 24 | 19.03 | 19.03 | `0.00` | 18.08 kW | ~61,680 |
| `7/3rd floor` | 5 | 4.66 | *(Not listed)* | — | 4.43 kW | ~15,100 |
| **`8/3rd floor`** | 24 | **18.60** | **19.49** | **`−0.89`** | **17.67 kW** | **~60,290** |
| `9/3rd floor` *(IBM Frame-4)* | 11 | 0.00 | *(Not listed)* | — | *Unrecorded* | *Unrecorded* |
| `10/3rd floor` | 14 | 13.25 | 13.25 | `0.00` | 12.59 kW | ~42,950 |
| `11/3rd floor` | 9 | 7.86 | *(Not listed)* | — | 7.47 kW | ~25,480 |
| **TOTAL (Recorded)** | **133** | **84.40 kVA** | — | — | **~80.18 kW** | **~273,570 BTU/hr** |

*Note: **273,570 BTU/hr ≈ 22.8 Tons of Refrigeration (TR)** of CRAC/PAC cooling capacity **before** adding Rack 5, Rack 9, the 4× DL380 Gen8 servers, and the missing Rack 8 `73509` server!*

### Key Power Engineering Rules for Operations
1. **Never Exceed 80% of Breaker Rating** (NEC continuous-load rule). For example, a single `32A 230V` PDU (~7.36 kVA max) should stay under **~5.9 kVA**. High-density racks like `6/3rd` (`19.03 kVA`) require **three-phase PDUs** or **multiple A/B feeds**!
2. **A+B Redundancy Rule (2N):** Keep *each* feed under **40–50%** load so if **Feed A dies**, **Feed B can carry 100% of the rack** without tripping!
3. **Hot Aisle / Cold Aisle Airflow:** Front of servers = **cold air intake** (18–27°C ASHRAE recommended); rear of servers = **hot air exhaust**. Check airflow direction on switches (`8960-F64/F65` are **port-side exhaust**!).
