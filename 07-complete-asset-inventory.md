# 07 — Complete Asset Inventory & Audit Report

Complete transcription of all **133 equipment rows** from the 5-page **Data Center Equipment Inventory PDF**, grouped with verified counts, category totals, and a full **Data Quality Audit Report**.

## 1. Category Summary

| Category | Qty | Total Power (kVA) |
| :--- | ---: | ---: |
| Compute Server | 39 | 30.25 |
| IBM Expansion | 12 | 0.00 |
| Passive Fiber | 10 | 0.00 |
| Storage Expansion | 8 | 6.22 |
| SAN FC Switch | 8 | 5.54 |
| Storage Array | 7 | 9.61 |
| ToR / DC Switch | 6 | 5.98 |
| Backup / Tape | 4 | 2.30 |
| Security / Firewall | 4 | 1.79 |
| Core Chassis Switch | 2 | 7.36 |
| ADC / Load Balancer | 2 | 2.30 |
| SD-WAN Edge | 2 | 1.20 |
| ADC / WAN Optimizer | 2 | 1.12 |
| WAN/Internet Router | 2 | 0.92 |
| MPLS Router | 2 | 0.92 |
| Power / Mgmt Switch | 2 | 0.89 |
| Core/Leaf Switch | 2 | 0.78 |
| Edge Switch | 2 | 0.78 |
| DMZ Switch | 2 | 0.78 |
| MPLS Switch | 2 | 0.78 |
| Power Supply | 2 | 0.00 |
| IBM Power Frame | 2 | 0.00 |
| IBM Power CEC | 2 | 0.00 |
| Security / HSM | 1 | 1.84 |
| Security / NAC | 1 | 0.83 |
| WAN Optimizer | 1 | 0.83 |
| WAN/MPLS Router | 1 | 0.46 |
| OOB Mgmt Switch | 1 | 0.46 |
| Branch/Edge Router | 1 | 0.23 |
| Branch/Mgmt Router | 1 | 0.23 |
| **TOTAL** | **133** | **84.40** |

---

## 2. Full Asset Register (SL 1 – 133)

| SL | Rack / Location | Equipment Description | Make / Model (PDF) | Asset Tag | Serial Number | Power (kVA) | Category | Audit Notes |
| ---: | :--- | :--- | :--- | :--- | :--- | ---: | :--- | :--- |
| 1 | N/W-1 3rd floor | R6 A Fiber LIU Unit - 01 | — | — | — | 0.00 | Passive Fiber | Links to Rack 6 (Path A) |
| 2 | N/W-1 3rd floor | R7 A Fiber LIU Unit - 02 | — | — | — | 0.00 | Passive Fiber | Links to Rack 7 (Path A) |
| 3 | N/W-1 3rd floor | R9 A Fiber LIU Unit - 03 | — | — | — | 0.00 | Passive Fiber | Links to Rack 9 (Path A) |
| 4 | N/W-1 3rd floor | CISCO NEXUS N9K C93180YC-FX V06 | Cisco | 105902 | FD025080WAW | 0.39 | Core/Leaf Switch | Note: printed serial has 'FD0' (zero); standard Cisco prefix is 'FDO' (letter O) |
| 5 | N/W-1 3rd floor | Cisco WS-C6513-E | Cisco | 01HW507094 | FOX1627GHAH | 3.68 | Core Chassis Switch | Primary Catalyst 6513-E chassis |
| 6 | N/W-1 3rd floor | Cisco Systems Inc. P/S | Cisco | — | — | 0.00 | Power Supply | Chassis power supply entry (power counted under parent chassis or omitted) |
| 7 | N/W-2 3rd floor | R6 B Fiber LIU Unit - 01 | — | — | — | 0.00 | Passive Fiber | Links to Rack 6 (Path B) |
| 8 | N/W-2 3rd floor | R7 B Fiber LIU Unit - 02 | — | — | — | 0.00 | Passive Fiber | Links to Rack 7 (Path B) |
| 9 | N/W-2 3rd floor | R9 B Fiber LIU Unit - 03 | — | — | — | 0.00 | Passive Fiber | Links to Rack 9 (Path B) |
| 10 | N/W-2 3rd floor | CISCO NEXUS N9K C93180YC-FX V06 | Cisco | 105903 | FDO2508149X | 0.39 | Core/Leaf Switch | Redundant pair to N/W-1 SL 4 |
| 11 | N/W-2 3rd floor | Cisco WS-C6513-E | Cisco | 01HW507095 | FOX1626GJGS | 3.68 | Core Chassis Switch | Redundant pair to N/W-1 SL 5 |
| 12 | N/W-2 3rd floor | Cisco Systems Inc. P/S | Cisco | — | — | 0.00 | Power Supply | Chassis power supply entry |
| 13 | N/W-3 3rd floor | Cisco Internet Router (Cisco 2900) | Cisco | 55436 | FGL161212NR | 0.46 | WAN/Internet Router | Primary Internet edge router |
| 14 | N/W-3 3rd floor | Catalyst 9300 24 Internet Switch | Cisco Catalyst 9300 | 105901 | SFOC2515L06R | 0.39 | Edge Switch | Internet-facing L2/L3 switch |
| 15 | N/W-3 3rd floor | Checkpoint Firewall 15600 | Cisco | 78491 | LR201806004036 | 0.78 | Security / Firewall | AUDIT: Make listed as 'Cisco' in PDF; actual vendor is Check Point Software |
| 16 | N/W-3 3rd floor | Dell NAC | Dell | 106443 | 2CCGV52 | 0.83 | Security / NAC | Network Access Control appliance (Dell hardware) |
| 17 | N/W-3 3rd floor | Cisco C9300 24 DMZ PRIMARY | Cisco | 105900 | SFOC2515L053 | 0.39 | DMZ Switch | DMZ Primary switch |
| 18 | N/W-3 3rd floor | WAN Array 2900 | Array Networks | 106094 | 16201006483 | 0.23 | ADC / WAN Optimizer | AUDIT: Verify serial/tag/power against rows 19-20 (possible row shift) |
| 19 | N/W-3 3rd floor | APC Switch | APC | 75720 | 1803H2339 | 0.89 | Power / Mgmt Switch | AUDIT: Verify serial/tag/power against rows 18 & 20 (possible row shift) |
| 20 | N/W-3 3rd floor | Palo Alto PA-3220 | Palo Alto | 105862 | 5A2104T78182 | 0.00 | Security / Firewall | AUDIT: '5A2104...' resembles APC serial prefix; likely shifted from row 19 |
| 21 | N/W-3 3rd floor | Riverbed SteelHead | Riverbed | — | FCBF8200874 | 0.83 | WAN Optimizer | WAN optimization appliance; asset tag missing in PDF |
| 22 | N/W-3 3rd floor | F5 BIG-IP 14000 | F5 | 988660 | F5-UVOH-HVM | 1.15 | ADC / Load Balancer | AUDIT: Verify exact model (e.g. i4000/4000 vs 14000) on chassis bezel |
| 23 | N/W-3 3rd floor | Cisco MPLS Switch (Catalyst 3850-24) | Cisco | 95807 | FCW2307F14Q | 0.39 | MPLS Switch | MPLS distribution/access switch |
| 24 | N/W-3 3rd floor | Cisco MPLS Router (Cisco 2900) | Cisco | 60561 | FGL162811A4 | 0.46 | MPLS Router | Primary MPLS WAN router |
| 25 | N/W-4 3rd floor | Cisco 1921 Device | Cisco 1921 | 82290 | FGL170925HC | 0.23 | Branch/Edge Router | Small ISR G2 router |
| 26 | N/W-4 3rd floor | Cisco Internet Router (Cisco 2900) | Cisco 2900 | 55426 | FGL15461273 | 0.46 | WAN/Internet Router | Secondary Internet edge router |
| 27 | N/W-4 3rd floor | Catalyst 9300 24 Internet Switch | Catalyst 9300 | 105898 | SFOC2515L01Q | 0.39 | Edge Switch | Secondary Internet-facing switch |
| 28 | N/W-4 3rd floor | Checkpoint Firewall 15600 | Cisco | 97785 | LR201806004017 | 0.78 | Security / Firewall | AUDIT: Make listed as 'Cisco' in PDF; actual vendor is Check Point Software |
| 29 | N/W-4 3rd floor | Catalyst 9300 24 DMZ Switch | Cisco Catalyst 9300 | 105899 | SFOC2515L02J | 0.39 | DMZ Switch | DMZ Secondary switch |
| 30 | N/W-4 3rd floor | Cisco 800 | Cisco | — | FGL210123ZK | 0.23 | Branch/Mgmt Router | Compact branch/OOB router; asset tag missing in PDF |
| 31 | N/W-4 3rd floor | WAN Array 2900 | Array Networks | 75719 | 1803H2338 | 0.89 | ADC / WAN Optimizer | AUDIT: Verify serial/tag/power against rows 32-33 (possible row shift) |
| 32 | N/W-4 3rd floor | APC Switch | APC | 105861 | 5A2104778193 | 0.00 | Power / Mgmt Switch | Redundant APC unit (matches 5A2104... prefix) |
| 33 | N/W-4 3rd floor | Palo Alto PA-3220 | Palo Alto | 77318 | 16201003245 | 0.23 | Security / Firewall | AUDIT: Verify serial/tag/power against rows 31-32 (possible row shift) |
| 34 | N/W-4 3rd floor | F5 BIG-IP 14000 | F5 | 98661 | F5-URLD-YXTV | 1.15 | ADC / Load Balancer | AUDIT: Verify exact model on chassis bezel; pair to SL 22 |
| 35 | N/W-4 3rd floor | Cisco MPLS Switch (Catalyst 3850-24) | Cisco | 73548 | FCW2132F09C | 0.39 | MPLS Switch | Secondary MPLS switch |
| 36 | N/W-4 3rd floor | Cisco 2900 Series | Cisco 2900 | 60533 | FTX1614AJ4Q | 0.46 | WAN/MPLS Router | Additional Cisco 2900 router |
| 37 | N/W-4 3rd floor | Cisco MPLS Link 2900 | Cisco 2900 | 55435 | FGL162811A5 | 0.46 | MPLS Router | Secondary MPLS WAN router |
| 38 | 5/3rd floor | IBM Frame-1 | IBM | 60302 | 06A40AR | 0.00 | IBM Power Frame | Mainframe/Power Systems rack frame (power not listed individually) |
| 39 | 5/3rd floor | IBM LTOS Tape Drive | IBM | 67762 | 68NA830 | 0.00 | Backup / Tape | AUDIT: 'LTOS' is OCR/source typo for 'LTO5' (Linear Tape-Open 5) |
| 40 | 5/3rd floor | IBM 10 Expansion | IBM | — | 9K8F326 | 0.00 | IBM Expansion | AUDIT: '10' is OCR/source typo for 'IO' (I/O Expansion drawer) |
| 41 | 5/3rd floor | IBM IO Expansion | IBM | — | 9K8C972 | 0.00 | IBM Expansion | I/O Expansion drawer for IBM Frame-1 |
| 42 | 5/3rd floor | IBM IO Expansion | IBM | — | 9K8E063 | 0.00 | IBM Expansion | I/O Expansion drawer for IBM Frame-1 |
| 43 | 5/3rd floor | EXP-Enclosure-2 | IBM | — | DBJ0616 | 0.00 | IBM Expansion | Storage/PCIe expansion enclosure |
| 44 | 5/3rd floor | EXP-Enclosure-1 | IBM | — | DBJY917 | 0.00 | IBM Expansion | Storage/PCIe expansion enclosure |
| 45 | 5/3rd floor | CEC-Enclosure-2 | IBM | — | DBJ0611 | 0.00 | IBM Power CEC | Central Electronics Complex (CPU/RAM) enclosure |
| 46 | 5/3rd floor | EXP-Enclosure-2 | IBM | — | DBJ0609 | 0.00 | IBM Expansion | Storage/PCIe expansion enclosure |
| 47 | 6/3rd floor | Fiber LIU Unit (3rd floor to 4th floor) | — | — | — | 0.00 | Passive Fiber | Inter-floor fiber patch panel |
| 48 | 6/3rd floor | HP SAN6500B FC Switch | HP | 73482 | USB7078029 | 1.15 | SAN FC Switch | 16Gb FC switch (HPE SN6500B / Brocade B-series) |
| 49 | 6/3rd floor | HP SAN600B FC Switch | HP | 73483 | CZC729HFT7 | 0.58 | SAN FC Switch | AUDIT: Likely 'SN6000B' (typo dropped one zero) |
| 50 | 6/3rd floor | Lenovo SR635 | Lenovo | 102505 | J3022ZAR | 0.83 | Compute Server | 1U AMD EPYC rack server |
| 51 | 6/3rd floor | HP DL380 Gen9 | HP | 85570 | CN773205ZN | 0.56 | Compute Server | 2U Intel Xeon rack server |
| 52 | 6/3rd floor | HP DL380 Gen8 | HP | 60141 | SGH237C1B7 | 0.00 | Compute Server | 2U legacy rack server; power recorded as 0.00 |
| 53 | 6/3rd floor | HP DL380 Gen8 | HP | 60140 | SGH237C1B6 | 0.00 | Compute Server | 2U legacy rack server; power recorded as 0.00 |
| 54 | 6/3rd floor | HP MSL4048 Tape Library | HP | 67811 | MXA41120KP | 1.15 | Backup / Tape | Automated 48-slot LTO tape library |
| 55 | 6/3rd floor | HP DL360 Gen9 | HP | 73486 | SGH732T36M | 0.89 | Compute Server | 1U dual-socket rack server |
| 56 | 6/3rd floor | HP DL360 Gen9 | HP | 73487 | SGH732T35C | 0.89 | Compute Server | 1U dual-socket rack server |
| 57 | 6/3rd floor | HP DL360 Gen9 | HP | 73488 | SGH732T36H | 0.89 | Compute Server | 1U dual-socket rack server |
| 58 | 6/3rd floor | HP DL360 Gen9 | HP | 73489 | SGH732T364 | 0.89 | Compute Server | 1U dual-socket rack server |
| 59 | 6/3rd floor | HP DL360 Gen9 | HP | 73490 | SGH732T355 | 0.89 | Compute Server | 1U dual-socket rack server |
| 60 | 6/3rd floor | HP DL360 Gen9 | HP | 73491 | SGH732T352 | 0.89 | Compute Server | 1U dual-socket rack server |
| 61 | 6/3rd floor | HP DL360 Gen9 | HP | 73492 | SGH732T35K | 0.89 | Compute Server | 1U dual-socket rack server |
| 62 | 6/3rd floor | HP DL360 Gen9 | HP | 73493 | SGH732T36P | 0.89 | Compute Server | 1U dual-socket rack server |
| 63 | 6/3rd floor | HP DL360 Gen9 | HP | 73494 | SGH732T36S | 0.89 | Compute Server | 1U dual-socket rack server |
| 64 | 6/3rd floor | HP DL360 Gen9 | HP | 73495 | SGH732T36K | 0.89 | Compute Server | 1U dual-socket rack server |
| 65 | 6/3rd floor | HP DL360 Gen9 | HP | 73496 | SGH732T358 | 0.89 | Compute Server | 1U dual-socket rack server |
| 66 | 6/3rd floor | HP DL360 Gen9 | HP | 73497 | SGH732T36V | 0.89 | Compute Server | 1U dual-socket rack server |
| 67 | 6/3rd floor | HP DL360 Gen9 | HP | 73498 | SGH732T354 | 0.89 | Compute Server | 1U dual-socket rack server |
| 68 | 6/3rd floor | HP DL360 Gen9 | HP | 73499 | SGH732T368 | 0.89 | Compute Server | 1U dual-socket rack server |
| 69 | 6/3rd floor | FlexFabric 5940 4-slot JH398A | HP | 73484 | CN77HLM01M | 1.15 | ToR / DC Switch | Modular 4-slot 10/40/100GbE DC switch |
| 70 | 6/3rd floor | FlexFabric 5940 48XGT 6QSFP28 JH391A | HP | 73485 | CN73HLD04J | 1.15 | ToR / DC Switch | 48x10GBASE-T + 6x100G QSFP28 ToR switch |
| 71 | 7/3rd floor | IBM 8960-F65 | IBM | EV002683 | 754312R | 0.23 | SAN FC Switch | IBM SAN64B-6 Gen6 32Gb FC switch (Fabric A) |
| 72 | 7/3rd floor | IBM 8960-F65 | IBM | EV002684 | 7543136 | 0.23 | SAN FC Switch | IBM SAN64B-6 Gen6 32Gb FC switch (Fabric B) |
| 73 | 7/3rd floor | IBM FlashSystem 7300 | IBM | EV002685 | 78E3G0A | 1.21 | Storage Array | All-NVMe enterprise storage array #1 |
| 74 | 7/3rd floor | IBM FlashSystem 7300 | IBM | EV002686 | 78E3G0L | 1.21 | Storage Array | All-NVMe enterprise storage array #2 |
| 75 | 7/3rd floor | HPE Alletra 9000 4-way NVMe Storage | HPE | CV003187 | CZ23110888 | 1.78 | Storage Array | Tier-0 mission-critical 4-node NVMe storage |
| 76 | 8/3rd floor | Fiber LIU Unit (3rd floor to 4th floor) | — | — | — | 0.00 | Passive Fiber | Inter-floor fiber patch panel (mirror of Rack 6) |
| 77 | 8/3rd floor | HP SAN6500B FC Switch | HP | 73500 | USB707B02F | 1.15 | SAN FC Switch | 16Gb FC switch (redundant pair to Rack 6 SL 48) |
| 78 | 8/3rd floor | HP SAN600B FC Switch | HP | 73501 | CZC729HFTH | 0.58 | SAN FC Switch | AUDIT: Likely 'SN6000B'; pair to Rack 6 SL 49 |
| 79 | 8/3rd floor | Lenovo SR635 | Lenovo | 102508 | J3022ZAW | 0.83 | Compute Server | 1U AMD EPYC rack server (pair to SL 50) |
| 80 | 8/3rd floor | HP DL380 Gen9 | HP | 85569 | CN773205ZR | 0.56 | Compute Server | 2U Intel Xeon rack server (pair to SL 51) |
| 81 | 8/3rd floor | HP DL380 Gen8 | HP | 60136 | SGH237C185 | 0.00 | Compute Server | 2U legacy rack server; power recorded as 0.00 |
| 82 | 8/3rd floor | HP DL380 Gen8 | HP | 60135 | SGH237C1B4 | 0.00 | Compute Server | 2U legacy rack server; power recorded as 0.00 |
| 83 | 8/3rd floor | HP MSL4048 Tape Library | HP | CV004311 | MXA808Z0SY | 1.15 | Backup / Tape | Automated 48-slot LTO tape library (pair to SL 54) |
| 84 | 8/3rd floor | HP DL360 Gen9 | HP | 73503 | SGH732T366 | 0.89 | Compute Server | 1U dual-socket rack server |
| 85 | 8/3rd floor | HP DL360 Gen9 | HP | 73504 | SGH732T35X | 0.89 | Compute Server | 1U dual-socket rack server |
| 86 | 8/3rd floor | HP DL360 Gen9 | HP | 73505 | SGH732T362 | 0.89 | Compute Server | 1U dual-socket rack server |
| 87 | 8/3rd floor | HP DL360 Gen9 | HP | 73506 | SGH732T35P | 0.89 | Compute Server | 1U dual-socket rack server |
| 88 | 8/3rd floor | HP DL360 Gen9 | HP | 73507 | SGH732T36E | 0.89 | Compute Server | 1U dual-socket rack server |
| 89 | 8/3rd floor | HP DL360 Gen9 | HP | 73508 | SGH732T360 | 0.89 | Compute Server | 1U dual-socket rack server |
| 90 | 8/3rd floor | HP DL360 Gen9 | HP | 73510 | SGH732T36A | 0.89 | Compute Server | NOTE: Asset tag 73509 skipped in source |
| 91 | 8/3rd floor | HP DL360 Gen9 | HP | 73511 | SGH732T36C | 0.89 | Compute Server | 1U dual-socket rack server |
| 92 | 8/3rd floor | HP DL360 Gen9 | HP | 73512 | SGH732T35A | 0.89 | Compute Server | 1U dual-socket rack server |
| 93 | 8/3rd floor | HP DL360 Gen9 | HP | 73513 | SGH732T35H | 0.89 | Compute Server | 1U dual-socket rack server |
| 94 | 8/3rd floor | HP DL360 Gen9 | HP | 73514 | SGH732T35M | 0.89 | Compute Server | 1U dual-socket rack server |
| 95 | 8/3rd floor | HP DL360 Gen9 | HP | 73515 | SGH732T35E | 0.89 | Compute Server | 1U dual-socket rack server |
| 96 | 8/3rd floor | HP DL360 Gen9 | HP | 73516 | SGH732T356 | 0.89 | Compute Server | 1U dual-socket rack server |
| 97 | 8/3rd floor | ILO Switch 5130 48G 4SFP+ 1-slot HI JH324A | HP | 73519 | CN75HD70NC | 0.46 | OOB Mgmt Switch | Dedicated Out-of-Band (iLO) management switch |
| 98 | 8/3rd floor | FlexFabric 5940 4-slot JH398A | HP | 73518 | CN77HLM001 | 1.15 | ToR / DC Switch | Modular 4-slot DC switch (pair to Rack 6 SL 69) |
| 99 | 8/3rd floor | FlexFabric 5940 48XGT 6QSFP28 JH391A | HP | 73517 | CN73HLD04L | 1.15 | ToR / DC Switch | 48x10GBASE-T + 6x100G QSFP28 ToR (pair to SL 70) |
| 100 | 9/3rd floor | R9 A Fiber LIU Unit - 03 | — | — | — | 0.00 | Passive Fiber | Fiber patch panel (Path A) |
| 101 | 9/3rd floor | R9 B Fiber LIU Unit - 03 | — | — | — | 0.00 | Passive Fiber | Fiber patch panel (Path B) |
| 102 | 9/3rd floor | IBM Frame-4 | IBM | 60304 | 06A3FER | 0.00 | IBM Power Frame | Redundant IBM Power Systems rack frame |
| 103 | 9/3rd floor | IBM LTO5 Tape Drive | IBM | 67763 | 68NA828 | 0.00 | Backup / Tape | LTO-5 tape drive (correct spelling vs Rack 5 'LTOS') |
| 104 | 9/3rd floor | IBM IO Expansion | IBM | — | 9K8D985 | 0.00 | IBM Expansion | I/O Expansion drawer for IBM Frame-4 |
| 105 | 9/3rd floor | IBM IO Expansion | IBM | — | 9K8F078 | 0.00 | IBM Expansion | I/O Expansion drawer for IBM Frame-4 |
| 106 | 9/3rd floor | IBM IO Expansion | IBM | — | 9K8C804 | 0.00 | IBM Expansion | I/O Expansion drawer for IBM Frame-4 |
| 107 | 9/3rd floor | EXP-Enclosure-2 | IBM | — | DBJZ142 | 0.00 | IBM Expansion | Storage/PCIe expansion enclosure |
| 108 | 9/3rd floor | CEC-Enclosure-2 | IBM | — | DBJZ157 | 0.00 | IBM Power CEC | Central Electronics Complex enclosure |
| 109 | 9/3rd floor | EXP-Enclosure-1 | IBM | — | DBJ0608 | 0.00 | IBM Expansion | Storage/PCIe expansion enclosure |
| 110 | 9/3rd floor | EXP-Enclosure-2 | IBM | — | DBJZ145 | 0.00 | IBM Expansion | Storage/PCIe expansion enclosure |
| 111 | 10/3rd floor | IBM SAN Switch (8960-F64) | IBM | 102852 | 780865X | 0.81 | SAN FC Switch | IBM SAN64B-6 Gen6 FC switch (Fabric A) |
| 112 | 10/3rd floor | IBM SAN Switch (8960-F64) | IBM | 102851 | 780866L | 0.81 | SAN FC Switch | IBM SAN64B-6 Gen6 FC switch (Fabric B) |
| 113 | 10/3rd floor | IBM V5100 Expansion (MTM 2077-12G) | IBM | 102857 | 781A8K9 | 0.69 | Storage Expansion | 12-bay LFF SAS expansion enclosure |
| 114 | 10/3rd floor | IBM Storwize V5000 (MTM 2077-112) | IBM | 95400 | 781FR56 | 1.04 | Storage Array | Entry/midrange hybrid storage controller (V5010) |
| 115 | 10/3rd floor | IBM V7000 Expansion (MTM 2076-24G) | IBM | 102856 | 781ZW70 | 0.69 | Storage Expansion | 24-bay SFF SAS expansion enclosure |
| 116 | 10/3rd floor | IBM V7000 Expansion (MTM 2076-24G) | IBM | 102855 | 781ZW55 | 0.69 | Storage Expansion | 24-bay SFF SAS expansion enclosure |
| 117 | 10/3rd floor | IBM V7000 Expansion (MTM 2076-24G) | IBM | 102858 | 781ZW28 | 0.69 | Storage Expansion | 24-bay SFF SAS expansion enclosure |
| 118 | 10/3rd floor | IBM V7200 Controller (MTM 2076-824) | IBM | 102850 | 78E34PK | 0.69 | Storage Array | FlashSystem 7200 NVMe control enclosure |
| 119 | 10/3rd floor | IBM Storwize V7000 Controller (MTM 2076-AF6) | IBM | 95396 | 7825C2K | 1.84 | Storage Array | All-Flash Storwize V7000F control enclosure #1 |
| 120 | 10/3rd floor | IBM Storwize V7000 Expansion (MTM 2076-AFF) | IBM | 95399 | 7825KMA | 1.04 | Storage Expansion | All-Flash 24-bay expansion for AF6 #1 |
| 121 | 10/3rd floor | IBM V7000 Expansion (MTM 2076-24G) | IBM | 102853 | 781ZW25 | 0.69 | Storage Expansion | 24-bay SFF SAS expansion enclosure |
| 122 | 10/3rd floor | IBM V7000 Expansion (MTM 2076-824) | IBM | 102854 | 781A1K1 | 0.69 | Storage Expansion | AUDIT: MTM 2076-824 is a control enclosure (7200); verify if controller or expansion |
| 123 | 10/3rd floor | IBM Storwize V7000 Controller (MTM 2076-AF6) | IBM | 95397 | 7825KYV | 1.84 | Storage Array | All-Flash Storwize V7000F control enclosure #2 |
| 124 | 10/3rd floor | IBM Storwize V7000 Expansion (MTM 2076-AFF) | IBM | 95398 | 7825KPM | 1.04 | Storage Expansion | All-Flash 24-bay expansion for AF6 #2 |
| 125 | 11/3rd floor | Lenovo NE1032 Switch | Lenovo | 96935 | MM54200 | 0.69 | ToR / DC Switch | 32x 1/10GbE SFP+ RackSwitch #1 |
| 126 | 11/3rd floor | Lenovo NE1032 Switch | Lenovo | 96934 | MM54350 | 0.69 | ToR / DC Switch | 32x 1/10GbE SFP+ RackSwitch #2 |
| 127 | 11/3rd floor | Lenovo Server SR590 | Lenovo | 96937 | J300VYB9 | 0.83 | Compute Server | 2U ThinkSystem dual-socket rack server #1 |
| 128 | 11/3rd floor | Lenovo Server SR590 | Lenovo | 96936 | J300VYB8 | 0.83 | Compute Server | 2U ThinkSystem dual-socket rack server #2 |
| 129 | 11/3rd floor | HP DL360 Gen10 | HP | 97289 | SGH916V4JV | 0.89 | Compute Server | 1U Gen10 Intel Xeon Scalable server #1 |
| 130 | 11/3rd floor | HP DL360 Gen10 | HP | 97290 | SGH916V4JS | 0.89 | Compute Server | 1U Gen10 Intel Xeon Scalable server #2 |
| 131 | 11/3rd floor | VeloCloud Edge 840 | VeloCloud | 97961 | VCE0840005196 | 0.60 | SD-WAN Edge | VMware VeloCloud SD-WAN appliance #1 |
| 132 | 11/3rd floor | VeloCloud Edge 840 | VeloCloud | 97962 | VCE0840004868 | 0.60 | SD-WAN Edge | VMware VeloCloud SD-WAN appliance #2 |
| 133 | 11/3rd floor | HSM Gemalto 5750 | Gemalto | 98485 | 591611 | 1.84 | Security / HSM | AUDIT: Hardware Security Module (now Thales); verify exact SafeNet Luna/ProtectServer model |

---

## 3. Data Quality Audit & Physical Verification Checklist

During reconciliation of the PDF screenshots, OCR text, and Page 5 totals, the following discrepancies were identified for **physical rack-side verification**:

### High Priority
1. **Missing Server in Rack `8/3rd floor` (`Asset Tag 73509`)**: Page 5 reports `19.49 kVA`, but the 24 listed rows sum to `18.60 kVA` (diff **`-0.89 kVA`**). Asset tags jump from `73508` (SL 89) to `73510` (SL 90). Confirm whether a **14th `HP DL360 Gen9` (`0.89 kVA`)** is physically installed in Rack 8!
2. **Suspected Column Shift in `N/W-3` (SL 18–20) and `N/W-4` (SL 31–33)**: Asset tags, serials, and kVA values appear shifted between `WAN Array 2900`, `APC Switch`, and `Palo Alto PA-3220`. Notably, serial `5A2104T78182` (matching APC prefix `5A2104...`) is placed on Palo Alto row 20 (`0.00 kVA`), while `1803H2339` / `1803H2338` (`0.89 kVA`) are split across APC (SL 19) and WAN Array (SL 31).
3. **Unmetered Power on Active Critical Racks**: `5/3rd floor` (IBM Frame-1), `9/3rd floor` (IBM Frame-4), and 4× `HP DL380 Gen8` servers (SL 52, 53, 81, 82) all show `0.00 kVA`. Capture live kVA/Amps from rack PDUs before capacity planning.

### Medium Priority (Vendor / Model / Typo Fixes)
4. **Wrong Vendor on Check Point Firewalls (SL 15 & 28)**: Make column says `Cisco`; actual manufacturer is **Check Point Software Technologies** (`Quantum 15600`).
5. **Model Verification**:
   - `F5 BIG-IP 14000` (SL 22 & 34): Verify chassis bezel (likely `BIG-IP i4000` / `4000` series).
   - `HSM Gemalto 5750` (SL 133): Verify chassis label (Gemalto/Thales SafeNet Luna / ProtectServer); also confirm `1.84 kVA` power draw.
   - `IBM V7000 Expansion (MTM 2076-824)` (SL 122): `2076-824` is a **FlashSystem 7200 control enclosure** — check rear canisters.
6. **OCR / Spelling Typos**:
   - SL 39: `IBM LTOS Tape Drive` → **`IBM LTO5 Tape Drive`** (matches SL 103).
   - SL 40: `IBM 10 Expansion` → **`IBM IO Expansion`** (matches SL 41, 42).
   - SL 49 & 78: `HP SAN600B FC Switch` → verify **`SN6000B`** on bezel.
   - SL 4: `FD025080WAW` → verify digit `0` vs letter `O` (`FDO...`).

### Low Priority (Asset Governance)
- **28 items missing Asset Tags**: SL `1–3, 6–9, 12, 21, 30, 40–47, 76, 100–101, 104–110`.
  - *Actionable active devices missing tags*: **SL 21 (`Riverbed SteelHead`)** and **SL 30 (`Cisco 800`)**, plus IBM expansion drawers.
- **12 items missing Serial Numbers**: Passive Fiber LIUs (`SL 1–3, 7–9, 47, 76, 100–101`) and Cisco P/S entries (`SL 6, 12`).
- **Duplicate Serial Numbers / Asset Tags**: **None** found (`0` duplicates across all populated fields).
