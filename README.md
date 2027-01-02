# Network Security with Multi-Vendor Firewalls

![GNS3](https://img.shields.io/badge/GNS3-49%20Nodes%20%7C%2054%20Links-2563eb?style=flat-square)
![FortiGate](https://img.shields.io/badge/FortiGate-7.0.9%20Active--Passive%20HA-ef4444?style=flat-square)
![Palo%20Alto](https://img.shields.io/badge/Palo%20Alto-PAN--OS%2010.1.0-f97316?style=flat-square)
![Cisco%20IPS](https://img.shields.io/badge/Cisco%20IPS-7.1%20Inline%20Sensor-0891b2?style=flat-square)
![IPsec](https://img.shields.io/badge/IPsec%20VPN-Exact%20Subnets%20(No%200.0.0.0%2F0)-16a34a?style=flat-square)
![Remote%20Access](https://img.shields.io/badge/Remote%20Access-IPsec%20Dialup%20(FortiClient)-0ea5e9?style=flat-square)
![Windows%20Server](https://img.shields.io/badge/Windows%20Server-2022%20AD%2FDNS%2FNPS%2FFSSO-0284c7?style=flat-square)

A hands-on enterprise network security lab built in **GNS3** and **VMware Workstation**, integrating **FortiGate 7.0.9 Active-Passive HA**, **Palo Alto `PA-VM1` (PAN-OS 10.1.0)**, **Cisco IPS 7.1(11)E4 Inline Sensor (`IPS1`)**, **exact-subnet site-to-site IPsec VPN (zero `0.0.0.0/0` Phase 2 wildcards)**, **IPsec Remote Access Dialup VPN (`RA-VPN-IPsec` for FortiClient)**, **Cisco `ISRv1` SD-WAN edge**, **multi-area OSPF (Areas 0–9, MD5, `/31` links)**, and **Windows Server 2022 (`sec.lab`) AD / DNS / NPS (RADIUS) / FSSO / IIS / Visual Syslog**.

> **Interactive Portal:** Open [`index.html`](index.html) locally (or enable **GitHub Pages** on `main` / `/ (root)`) for tabbed navigation, click-to-zoom lightbox screenshots, searchable 49-node inventory, and an interactive config viewer.
>
> **Sanitized Public Edition:** All lab passwords, PSKs, secret hashes, and raw disk images are excluded or replaced with `<REDACTED>`.

## Table of Contents

- [1. Full Topology](#1-full-topology)
- [2. Addressing & Security Zones](#2-addressing--security-zones)
- [3. FortiGate 7.0.9 Active-Passive HA (`FGT-HQ-HA`)](#3-fortigate-709-active-passive-ha-fgt-hq-ha)
- [4. Palo Alto `PA-VM1` (PAN-OS 10.1.0 — Area 8)](#4-palo-alto-pa-vm1-pan-os-1010--area-8)
- [5. Cisco IPS 7.1 Inline Sensor (`IPS1` — Area 5)](#5-cisco-ips-71-inline-sensor-ips1--area-5)
- [6. Site-to-Site IPsec VPN (Exact Phase 2 — Zero `0.0.0.0/0`)](#6-site-to-site-ipsec-vpn-exact-phase-2--zero-00000)
- [7. Remote Access IPsec VPN (`RA-VPN-IPsec` & FortiClient)](#7-remote-access-ipsec-vpn-ra-vpn-ipsec--forticlient)
- [8. Windows Server 2022 (`sec.lab`) & Live Audit](#8-windows-server-2022-seclab--live-audit)
- [9. Cisco `ISRv1` SD-WAN & Routers](#9-cisco-isrv1-sd-wan--routers)
- [10. Change Log](#10-change-log)

---

## 1. Full Topology

![Full 49-Node GNS3 Topology](screenshots/01_gns3_topology_full.png)

**Focused Security Zones — Area 6 (`FGT1`/`FGT2` HA, `WinServer` DMZ, `PC12`), Area 7 (L2 Sec), & Area 8 (`PA-VM1`, `PC5`):**

![Security Zones Zoom](screenshots/02_gns3_topology_firewalls_zoom.png)

---

## 2. Addressing & Security Zones

| Zone / Area | Key Devices | Subnets / IPs | Primary Controls |
|---|---|---|---|
| **Edge (SD-WAN)** | `ISRv1`, `WE`, `Vodafone` | `Gi1` `.97/31` · `Gi2` `192.168.122.111/24` · `Gi3` `192.168.1.250/24` | Dual-WAN NAT overload, IP SLA failover, OSPF default originate |
| **Area 0 (Core)** | `R10`, `R12`, `R9`, `R8` | `.96/31`, `.98/31`, `.100/31`, `.102/31`, `.104/31` | OSPF backbone with MD5 authentication |
| **Area 1** | `R1`, `S`, `PC0` | `10.10.10.40/29` · uplink `.106/31` | DHCP, SSHv2 VTY, OSPF MD5 |
| **Area 2 ↔ Area 3** | `R2`, `R11`, `PC1`, `PC11` | `.48/29` ↔ `.80/29` · uplinks `.108/31`, `.110/31` | IOS Site-to-Site IPsec (AES-256 / SHA-256 / DH14 / PFS14) |
| **Area 4 (Mgmt/AAA)** | `R3`, `S4`, `Win10` | `10.10.10.32/29` (`Win10` `.35`) · uplink `.112/31` | RADIUS login (`R3` → `10.10.10.66:1812`) |
| **Area 5 (Inline IPS)** | `R4`, `IPS1`, `NAT4`, `S1`, `PC2` | `10.10.10.56/29` (`.57`/`.58`) · uplink `.114/31` · MGMT `192.168.122.104/24` | **Cisco IPS 7.1 Inline (`pair-1` Gi0/0↔Gi0/1, `vs0`)**, Sig `2004:0` inline block, `ALLOW_AREA5_OUT` filter |
| **Area 6 (HQ NGFW)** | `FGT1`, `FGT2`, `S7`, `WinServer`, `SW-FGT-IN`, `PC12` | DMZ `.64/29` (`.66`) · IN `.88/29` (`.90`) · OUT `.116/31` | FortiGate 7.0.9 A-P HA, LDAP, FSSO, IPsec S2S & RA, Syslog, NTP |
| **Area 7 (L2 Sec)** | `R5`, `S2`, `S3`, `S6`, `PC3`, `PC4` | V10 `.16/29` · V20 `.24/29` · V99 `192.168.99.0/24` | Router-on-a-stick, DHCP pools, RPVST+, DAI, Snooping |
| **Area 8 (Branch NGFW)** | `R8`, `PA-VM1`, `S8`, `PC5` | IN `.72/29` (`.74`) · OUT `.120/31` · MGMT `192.168.122.103/24` | Palo Alto PAN-OS 10.1.0, exact IPsec to `FGT1`, App-ID policies & NAT |
| **Area 9 (Campus)** | `R7`, `S9`, `PC6`–`PC10` | `10.10.10.0/28` · uplink `.122/31` | SSHv2 VTY, login quiet-mode ACL |

---

## 3. FortiGate 7.0.9 Active-Passive HA (`FGT-HQ-HA`)

- **Mode:** Active-Passive (`a-p`), Group ID `10`, `session-pickup enable`, `sync-config enable`
- **Primary:** `FGT-HQ-1` (Priority `200`, `FGVMEV0000000000`, HA-MGMT `192.168.122.28`)
- **Secondary / Standby:** `FGT-HQ-2` (Priority `100`, `FGVMEVDIF3X8MI7D`, HA-MGMT `192.168.122.30`)
- **Dual Heartbeats:** `port5` (50) & `port7` (50) · **Monitored:** `port2` (`INSIDE`), `port4` (`DMZ-WinServer`)

<table>
<tr><td><img src='screenshots/fgt1_12_ha_primary.png' width='100%' alt='FGT1 HA Primary'><br><sub><b>FGT-HQ-1 HA Monitor</b> — Primary (Priority 200), Synchronized</sub></td><td><img src='screenshots/fgt2_02_ha_standby.png' width='100%' alt='FGT2 HA Standby'><br><sub><b>FGT-HQ-2 HA Monitor</b> — Standby (Priority 100), Synchronized</sub></td></tr>
<tr><td><img src='screenshots/fgt1_14_ha_config.png' width='100%' alt='HA Cluster Config'><br><sub><b>HA Cluster Settings</b> — Active-Passive, session pickup, dual heartbeats</sub></td><td><img src='screenshots/fgt1_01_dashboard.png' width='100%' alt='FGT1 Dashboard'><br><sub><b>FGT-HQ-1 Dashboard</b> — HA: Primary, v7.0.9 build0444</sub></td></tr>
<tr><td><img src='screenshots/fgt1_02_interfaces.png' width='100%' alt='FGT1 Interfaces'><br><sub><b>FGT-HQ-1 Interfaces</b> — INSIDE, OUTSIDE, DMZ-WinServer, HA-MGMT</sub></td><td><img src='screenshots/fgt1_15_ospf.png' width='100%' alt='FGT1 OSPF'><br><sub><b>OSPF Area 0.0.0.6</b> — MD5 auth, neighbor 10.10.10.116 (R9)</sub></td></tr>
<tr><td><img src='screenshots/fgt1_04_firewall_policies.png' width='100%' alt='FGT1 Policies'><br><sub><b>Firewall Policies</b> — Strict tunnel-only DENY rules, S2S VPN, active RA-IPsec-to-Lab (SSL-VPN removed)</sub></td><td><img src='screenshots/fgt1_09_ldap_servers.png' width='100%' alt='FGT1 LDAP'><br><sub><b>LDAP Integration</b> — WinServer-LDAP (10.10.10.66:389, dc=sec,dc=lab)</sub></td></tr>
</table>

---

## 4. Palo Alto `PA-VM1` (PAN-OS 10.1.0 — Area 8)

Replaced `SophosXG1` on **2026-12-28**. Out-of-band management is isolated on `192.168.122.103/24` (HTTPS only, `permitted-ip 192.168.122.0/24`).

- **Data Interfaces & OSPF:** `ethernet1/1` (`10.10.10.121/31`, `OUT`, **OSPF Area `0.0.0.8` MD5 `FULL` with `R8` `8.8.8.8`**), `ethernet1/2` (`10.10.10.73/29`, `IN`, passive), `tunnel.1` (`VPN`)
- **Static Routes (5):** `0.0.0.0/0` via `R8` (`10.10.10.120`), `10.10.10.64/29` & `.88/29` via `tunnel.1` (metric `10` to beat OSPF AD `110` and force encryption), plus floating `discard` backups (metric `254`).
- **Exact Security Policies:** Removed legacy `any → any` rules; replaced with 7 App-ID rules with `log-end` enabled.
- **NAT Policies:** Explicit `No-NAT` for encrypted VPN & internal `10.10.10.0/24` lab traffic, plus DIPP PAT (`NAT-Branch-Outbound-DIPP`) for outbound Internet.

<table>
<tr><td><img src='screenshots/pa_01_dashboard.png' width='100%' alt='PA-VM1 Dashboard'><br><sub><b>PA-VM1 Dashboard</b> — PAN-OS 10.1.0, 2 vCPU / 4 GB RAM</sub></td><td><img src='screenshots/pa_04_interfaces.png' width='100%' alt='PA-VM1 Interfaces'><br><sub><b>Interfaces</b> — ethernet1/1 (OUT), ethernet1/2 (IN), tunnel.1 (VPN)</sub></td></tr>
<tr><td><img src='screenshots/pa_02_security_policies.png' width='100%' alt='PA-VM1 Security Policies'><br><sub><b>Security Policies</b> — Exact App-ID rules (zero any→any)</sub></td><td><img src='screenshots/pa_03_nat_policies.png' width='100%' alt='PA-VM1 NAT Policies'><br><sub><b>NAT Policies</b> — No-NAT VPN/Lab + DIPP PAT</sub></td></tr>
<tr><td><img src='screenshots/pa_07_ipsec_tunnels.png' width='100%' alt='PA-VM1 IPsec'><br><sub><b>IPSec Tunnels</b> — HQ-VPN LIVE UP with exact Proxy IDs</sub></td><td><img src='screenshots/pa_08_ike_gateways.png' width='100%' alt='PA-VM1 IKEv2'><br><sub><b>IKEv2 Gateway</b> — GW-FGT1-HQ (peer 10.10.10.117, DH14)</sub></td></tr>
</table>

---

## 5. Cisco IPS 7.1 Inline Sensor (`IPS1` — Area 5)

Dedicated **Cisco IPS 7.1(11)E4** inline intrusion prevention sensor deployed transparently between `R4` and Area 5 LAN (`R4[Fa0/0] ↔ IPS1[Gi0/0–Gi0/1, pair-1, vs0] ↔ S1[e0/0] ↔ PC2`), managed out-of-band via **Cisco IPS Device Manager (IDM 7.3)** on `https://192.168.122.104` (`NAT4`).

- **Sensor & Interfaces:** `Management0/0` (`192.168.122.104/24`, Telnet disabled, SSH + HTTPS IDM enabled), `GigabitEthernet0/0` & `GigabitEthernet0/1` (`1000 Mbps`, `paired-with-interface` as `pair-1` assigned to Virtual Sensor `vs0`), `Analysis Engine Status: Running Normally`.
- **Signature `2004:0` (`ICMP Echo Request`, `atomic-ip`):** Unretired & enabled in `sig0` with `event-action produce-alert|deny-packet-inline` to drop inbound ICMP scans inline.
- **Event Action Filter `ALLOW_AREA5_OUT` (`rules0`, Active #1):** Matches Area 5 hosts (`10.10.10.58–10.10.10.62`) on Sig `2004–2004` and **subtracts `deny-packet-inline`** (`actions-to-remove deny-packet-inline`) so outbound Area 5 pings succeed while preserving full alert telemetry.
- **Live Bidirectional Verification ([`configs/IPS1_live_config_and_show.txt`](configs/IPS1_live_config_and_show.txt)):**
  - `PC2 (10.10.10.58) → R4 (10.10.10.57)`: **`4/4` replies (`7–29 ms`) — ALLOWED via `ALLOW_AREA5_OUT`**
  - `R4 (10.10.10.57) → PC2 (10.10.10.58)`: **`0/4` (`0%`) — BLOCKED INLINE by Sig `2004:0`** with live `evIdsAlert` entries recorded in Event Store.

<table>
<tr><td><img src='screenshots/ips1_01_idm_home.png' width='100%' alt='Cisco IDM Home'><br><sub><b>Cisco IDM Home Dashboard</b> — IPS1 7.1(11)E4, Analysis Engine Running Normally, Gi0/0 & Gi0/1 UP</sub></td><td><img src='screenshots/ips1_05_ips_policies_and_rules.png' width='100%' alt='IPS Policies and Rules'><br><sub><b>IPS Policies & Event Action Rules</b> — vs0, sig0, HIGHRISK override & active <code>ALLOW_AREA5_OUT</code> filter</sub></td></tr>
<tr><td><img src='screenshots/ips1_02_interfaces.png' width='100%' alt='IPS Interfaces Summary'><br><sub><b>Interfaces Summary</b> — Inline Interface Pair <code>pair-1</code> assigned to <code>vs0</code></sub></td><td><img src='screenshots/ips1_03_physical_interfaces.png' width='100%' alt='IPS Physical Interfaces'><br><sub><b>Physical Interfaces</b> — GigabitEthernet0/0 & 0/1 Enabled, Management0/0 OOB Mgmt</sub></td></tr>
<tr><td><img src='screenshots/ips1_04_inline_pairs.png' width='100%' alt='IPS Inline Pair'><br><sub><b>Inline Interface Pairs</b> — <code>pair-1</code> binding <code>GigabitEthernet0/0 ↔ GigabitEthernet0/1</code></sub></td><td><img src='screenshots/ips1_07_monitoring_events.png' width='100%' alt='IPS Monitoring Events'><br><sub><b>Sensor Monitoring → Events</b> — Live Event Store alert & inline-drop inspection</sub></td></tr>
</table>

---

## 6. Site-to-Site IPsec VPN (Exact Phase 2 — Zero `0.0.0.0/0`)

| Tunnel | Peers | IKE | Phase 2 Selector | Exact Local | Exact Remote | Crypto | Status |
|---|---|---|---|---|---|---|---|
| `FGT1 ↔ PA-VM1` | `10.10.10.117 ↔ 10.10.10.121` | IKEv2 (PSK + DPD) | `Branch-DMZ` | `10.10.10.64/29` | `10.10.10.72/29` | DES/SHA1, DH14 | **UP** |
| `FGT1 ↔ PA-VM1` | `10.10.10.117 ↔ 10.10.10.121` | IKEv2 (PSK + DPD) | `Branch-LAN` | `10.10.10.88/29` | `10.10.10.72/29` | DES/SHA1, DH14 | **UP** |
| `R2 ↔ R11` | `10.10.10.109 ↔ 10.10.10.111` | IKEv1 (PSK) | `ACL-VPN-R2-R11` | `10.10.10.48/29` | `10.10.10.80/29` | AES-256/SHA-256, DH14, PFS14 | Configured |

### Strict Tunnel-Only Enforcement (Zero Cleartext Fallback)

Both firewalls explicitly **DENY** cleartext inter-site routing outside the IPsec tunnel in **both directions** and include high-distance **blackhole / discard** backup routes:

- **`FGT-HQ-1`:** Policies `#9 Block-ClearText-Branch-Out` (`port2/port4 → port3`) and `#10 Block-ClearText-Branch-In` (`port3 → port2/port4`) sit at the **very top** above `Web Server VIP` and `Internal Access` (logging enabled). Static route `#4` blackholes `10.10.10.72/29` (`distance 254`) if `Branch-VPN` goes down.
- **`PA-VM1`:** Security rules `Deny-ClearText-HQ-Out` (`IN → OUT`, `Branch-LAN → HQ-DMZ/HQ-LAN`) and `Deny-ClearText-HQ-In` (`OUT → IN`, `HQ-DMZ/HQ-LAN → Branch-LAN`) sit **above** `Admin-A4-to-Branch` and `Branch-to-Lab-Services` (`log-end: yes`). Backup static routes `HQ-DMZ-Blackhole` & `HQ-LAN-Blackhole` (`nexthop: discard`, `metric 254`) prevent fallback to `0.0.0.0/0` if `tunnel.1` drops.

<table>
<tr><td><img src='screenshots/fgt1_03_static_routes.png' width='100%' alt='FGT1 Static Routes'><br><sub><b>FGT-HQ-1 Static Routes</b> — Branch LAN via Branch-VPN + backup Blackhole (dist 254)</sub></td><td><img src='screenshots/pa_06_virtual_routers.png' width='100%' alt='PA-VM1 Virtual Router'><br><sub><b>PA-VM1 Virtual Router</b> — OSPF FULL (Neighbor Count: 1) + 5 static routes (Default, IPsec, Blackhole)</sub></td></tr>
</table>

---

## 7. Remote Access IPsec VPN (`RA-VPN-IPsec` & FortiClient)

Completely **removed SSL-VPN** on `FGT-HQ-1` (deleted policy `#7 SSL VPN to Lab`, deleted group `SSL-VPN-Users`, cleared `vpn.ssl/settings` bindings & disabled `full-access` portal) and replaced it with **IPsec Dialup Remote Access (`RA-VPN-IPsec`)** so modern **FortiClient** connects cleanly without hitting FortiOS 7.0.9 `vm_eval`'s TLS 1.0 restriction.

| FortiClient Setting | Value | Notes |
|---|---|---|
| **VPN Type** | `IPsec VPN` | Replaces legacy SSL-VPN (completely removed) |
| **Remote Gateway** | `10.10.10.117` | `FGT-HQ-1` `OUTSIDE (port3)` |
| **Authentication** | `Pre-Shared Key` + `XAuth` | PSK `<REDACTED>` · Group `RA-VPN-Users` (`WinServer-LDAP` + `ahmed` + `vpnadmin`) |
| **IKE Version / Mode** | `IKEv1` · `Aggressive Mode` | NAT-Traversal & DPD (`on-idle`) enabled |
| **Phase 1 / Phase 2** | `DES / SHA1` · `DH Group 14` | PFS enabled · lifetime `86400s` / `43200s` |
| **Assigned IP Pool / DNS** | `10.212.134.100–120` · DNS `10.10.10.66` | Split-Tunnel: `10.10.10.0/24` (dialup `RA-VPN-P2` narrowed by `ipv4-split-include` & policy #8; S2S `Branch-VPN` stays exact `/29`) |
| **Firewall Policy** | `RA-IPsec-to-Lab` | `RA-VPN-IPsec → port2/port4/port3`, `ACCEPT`, `NAT Enabled`, `logtraffic all` |

### FortiClient VPN 7.0.14 GUI — Parameters, Before & After Connecting

<table>
<tr><td><img src='screenshots/win10_fc_parameters.png' width='100%' alt='FortiClient Parameters'><br><sub><b>Basic Parameters</b> — IPsec VPN, GW <code>10.10.10.117</code>, PSK, XAuth <code>ahmed</code></sub></td><td><img src='screenshots/win10_fc_phase1.png' width='100%' alt='FortiClient Phase 1'><br><sub><b>Phase 1 Parameters</b> — DES/SHA1, DH 14, 86400s, DPD, NAT-T</sub></td></tr>
<tr><td><img src='screenshots/win10_fc_phase2.png' width='100%' alt='FortiClient Phase 2'><br><sub><b>Phase 2 Parameters</b> — DES/SHA1</sub></td><td><img src='screenshots/fgt1_16_ra_ipsec_detail.png' width='100%' alt='RA-VPN-IPsec Config'><br><sub><b>FGT-HQ-1 Side</b> — Mode Config, Pool <code>.100–120</code>, Split-Tunnel</sub></td></tr>
<tr><td><img src='screenshots/win10_fc_before.png' width='100%' alt='FortiClient Before Connecting'><br><sub><b>Before Connecting</b> — <code>RA-VPN-IPsec</code> ready to dial</sub></td><td><img src='screenshots/win10_fc_connected.png' width='100%' alt='FortiClient Connected'><br><sub><b>LIVE Connected</b> — Green encrypted tunnel (<code>Duration 00:01:31</code>)</sub></td></tr>
<tr><td colspan='2'><img src='screenshots/fgt1_06_ipsec_tunnels.png' width='75%' alt='FGT1 IPsec Tunnels'><br><sub><b>FGT-HQ-1 Monitor</b> — <code>Branch-VPN</code> (<b>Up</b>) + <code>RA-VPN-IPsec</code> (<b>1 dialup connection</b>)</sub></td></tr>
</table>

> **Portable GNS3 Project:** Download [`gns3-project/Network Security with Multi-Vendor Firewalls.gns3`](gns3-project/) (zero disk images / zero plaintext secrets).

---

## 8. Windows Server 2022 (`sec.lab`) & Live Audit

Central identity and logging hub (`10.10.10.66`) running **AD DS (`NTDS`/`ADWS`)**, **DNS**, **Fortinet FSSO (`Fortinet_FSAE`)**, **IIS (`W3SVC`)**, **NTP (`W32Time`)**, **Visual Syslog Server 1.6.4**, and **NPS (RADIUS)**.

<table>
<tr><td><img src='screenshots/winserver_aduc_gui.png' width='100%' alt='ADUC sec.lab'><br><sub><b>Active Directory (ADUC)</b> — sec.lab / Users (admin, Administrator, Ahmed)</sub></td><td><img src='screenshots/winserver_iis_manager.png' width='100%' alt='IIS Manager'><br><sub><b>IIS 10 Manager</b> — WIN2022-DC (Default Web Site & SecLab-Website)</sub></td></tr>
<tr><td><img src='screenshots/winserver_dns_gui.png' width='100%' alt='DNS Manager'><br><sub><b>DNS Manager</b> — WIN2022-DC / sec.lab zones</sub></td><td><img src='screenshots/winserver_nps_gui.png' width='100%' alt='NPS RADIUS'><br><sub><b>Network Policy Server (NPS)</b> — Active policies (R3 .113 & ISRv1 .97)</sub></td></tr>
<tr><td colspan='2'><img src='screenshots/winserver_syslog_gui.png' width='65%' alt='Visual Syslog'><br><sub><b>Visual Syslog Server 1.6.4</b> — 463 live syslog messages from FGT1 (10.10.10.65)</sub></td></tr>
</table>

> **Live Audit Verified ([`configs/WinServer_live_audit.txt`](configs/WinServer_live_audit.txt)):**
> - **All 8 services `Running / Automatic`:** `ADWS`, `DNS`, `Fortinet_FSAE`, **`IAS` (NPS/RADIUS)**, `Netlogon`, `NTDS`, `W32Time`, `W3SVC`.
> - **NPS RADIUS clients updated:** Removed stale `C8K1` (`.158`) and old `R3` (`.114`); added **`R3 = 10.10.10.113`** and **`ISRv1 = 10.10.10.97`** (`Enabled: True`).
> - **AD & IIS:** `NetAdmins` = `Administrator`, `admin`, `Ahmed`; IIS `Default Web Site` & `SecLab-Website` both `Started`.

### Windows 10 x64 Admin Workstation (`DESKTOP-EVUL5J4` · `10.10.10.35`)

<p align='center'><img src='screenshots/win10_01_desktop.png' width='80%' alt='Win10 Desktop'><br><sub><b>Windows 10 Desktop (GUI)</b> — <code>DESKTOP-EVUL5J4</code> (<code>10.10.10.35</code>), <code>FortiClient VPN 7.0.14</code> installed, stale Sophos shortcut removed</sub></p>

> **Live Audit Verified ([`configs/Win10_live_audit.txt`](configs/Win10_live_audit.txt)):** `FortiClient VPN 7.0.14.0585` · `RA-VPN-IPsec` (`10.10.10.117`, IKEv1 Aggressive, DH14, DES/SHA1, XAuth `ahmed`) · **0 SSL-VPN tunnels**.

---

## 9. Cisco `ISRv1` SD-WAN & Routers

All 11 router startup configs, 13 VPCS configs, Cisco IPS live config/show output, and live `show` outputs from `R8` and `R9` are stored under [`configs/`](configs/).

- **Core OSPF Verified (`R9`):** `FULL/BDR` to `R8` (`8.8.8.8`) and `FULL/-` to `FGT1` (`10.10.10.117`).
- **`ISRv1` Edge:** Dual-WAN NAT overload (`WE` `Gi2` + `Vodafone` `Gi3`), IP SLA failover, OSPF Area 0 `default-information originate` (`FULL/DR` to `R10`).

<p align='center'><img src='screenshots/isrv1_01_dashboard.png' width='80%' alt='ISRv1 WebUI Dashboard'><br><sub><b>Cisco ISRv1 (16.12.5) WebUI Dashboard</b> — CPU, Memory (Healthy), FlashMemory (78.96% Free) &amp; System Info</sub></p>

---

## 10. Change Log

- **2027-01-02:** Restored **Cisco IPS 7.1(11)E4 (`IPS1`, `192.168.122.104`)** & `NAT4` inline in Area 5 (`R4[Fa0/0] ↔ IPS1[Gi0/0–Gi0/1, pair-1, vs0] ↔ S1[e0/0]`), configured Sig `2004:0` (`produce-alert|deny-packet-inline`) + active Event Action Filter `ALLOW_AREA5_OUT`, verified live bidirectional inline enforcement (`PC2 → R4` `4/4` allowed · `R4 → PC2` `0/4` blocked inline), and added 6 Cisco IDM 7.3 GUI screenshots + full CLI show/event outputs.
- **2026-12-31:** Migrated `FGT1` Remote Access from SSL-VPN to **IPsec Dialup (`RA-VPN-IPsec` / `RA-VPN-P2`)** for FortiClient compatibility; configured exact-subnet `FGT1 ↔ PA-VM1` IPsec VPN (zero `0.0.0.0/0`), App-ID security policies, and explicit `No-NAT` + DIPP NAT on `PA-VM1`; published sanitized repo & 16:9 LinkedIn carousel PDF.
- **2026-12-28:** Removed `SophosXG1` from Area 8 and replaced with **`PA-VM1` (PAN-OS 10.1.0)**.
- **2026-12-24:** Migrated all router-to-router links to `/31` with OSPF MD5 authentication.
