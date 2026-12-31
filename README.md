# Network Security with Multi-Vendor Firewalls — Complete Lab Documentation

Hands-on enterprise network security lab built in **GNS3** and **VMware Workstation**, combining **FortiGate 7.0.9 Active-Passive HA**, **Palo Alto PA-VM1 (PAN-OS 10.1.0)**, **Cisco ISRv1 SD-WAN Edge**, **Multi-Area OSPF (Areas 0–9, MD5, `/31` links)**, **Exact-Subnet Site-to-Site IPsec VPN (zero `0.0.0.0/0` Phase 2 wildcards)**, and **Windows Server 2022 (`sec.lab`) AD/DNS/NPS/FSSO/IIS/Syslog**.

> **Active Firewall Note (Updated 2026-12-28):** `SophosXG1` has been retired from Area 8 and replaced by **Palo Alto `PA-VM1`**. `IPS1` and `NAT4` were also removed from Area 5 (`R4[Fa0/0]` connects directly to `S1[e0/0]`).

---

## 1. Full Topology

![Full GNS3 Topology](screenshots/01_gns3_topology_full.png)
![Security Zones Zoom](screenshots/02_gns3_topology_firewalls_zoom.png)

---

## 2. FortiGate 7.0.9 Active-Passive HA Cluster (`FGT-HQ-HA`)

- **Mode:** Active-Passive (`a-p`), Group ID `10`, `session-pickup enable`, `sync-config enable`
- **Primary:** `FGT-HQ-1` (Priority `200`, `FGVMEV0000000000`, OOB `http://192.168.122.28`)
- **Secondary / Standby:** `FGT-HQ-2` (Priority `100`, `FGVMEVDIF3X8MI7D`, OOB `http://192.168.122.30`)
- **Dual Heartbeats:** `port5` (50) and `port7` (50) · **Monitored:** `port2` (INSIDE), `port4` (DMZ-WinServer)

![FGT1 HA Primary](screenshots/fgt1_12_ha_primary.png)
![FGT2 HA Standby](screenshots/fgt2_02_ha_standby.png)
![FGT1 HA Config](screenshots/fgt1_14_ha_config.png)
![FGT1 Dashboard](screenshots/fgt1_01_dashboard.png)
![FGT1 Interfaces](screenshots/fgt1_02_interfaces.png)
![FGT2 Interfaces](screenshots/fgt2_03_interfaces.png)
![FGT1 Static Routes](screenshots/fgt1_03_static_routes.png)
![FGT1 OSPF](screenshots/fgt1_15_ospf.png)
![FGT1 Firewall Policies](screenshots/fgt1_04_firewall_policies.png)
![FGT1 Addresses](screenshots/fgt1_05_addresses.png)
![FGT1 IPsec Tunnels](screenshots/fgt1_06_ipsec_tunnels.png)
![FGT1 SSL-VPN Settings](screenshots/fgt1_07_ssl_vpn_settings.png)
![FGT1 LDAP Servers](screenshots/fgt1_09_ldap_servers.png)
![FGT1 User Groups](screenshots/fgt1_11_user_groups.png)
![FGT1 System Settings & NTP](screenshots/fgt1_13_settings_ntp.png)

---

## 3. Palo Alto `PA-VM1` (PAN-OS 10.1.0 — Area 8)

- **Management:** `https://192.168.122.103` (HTTPS only, `permitted-ip 192.168.122.0/24`)
- **Data Interfaces:** `ethernet1/1` (`10.10.10.121/31`, `OUT`, OSPF Area 8 MD5), `ethernet1/2` (`10.10.10.73/29`, `IN`, passive), `tunnel.1` (`VPN`)
- **Exact IPsec Proxy IDs (NO `0.0.0.0/0`):** `10.10.10.72/29 ↔ 10.10.10.64/29` (`Branch-to-HQ-DMZ`), `10.10.10.72/29 ↔ 10.10.10.88/29` (`Branch-to-HQ-LAN`)
- **Exact Security Policies:** Zero `any → any` rules; App-ID enforced with `log-end` enabled.
- **NAT Policies:** Explicit `No-NAT` rules for encrypted VPN & internal `10.10.10.0/24` lab traffic, plus DIPP PAT (`NAT-Branch-Outbound-DIPP`) for outbound Internet.

![PA-VM1 Dashboard](screenshots/pa_01_dashboard.png)
![PA-VM1 Interfaces](screenshots/pa_04_interfaces.png)
![PA-VM1 Zones](screenshots/pa_05_zones.png)
![PA-VM1 Virtual Routers](screenshots/pa_06_virtual_routers.png)
![PA-VM1 Security Policies](screenshots/pa_02_security_policies.png)
![PA-VM1 NAT Policies](screenshots/pa_03_nat_policies.png)
![PA-VM1 IPSec Tunnels](screenshots/pa_07_ipsec_tunnels.png)
![PA-VM1 IKE Gateways](screenshots/pa_08_ike_gateways.png)
![PA-VM1 Device Setup](screenshots/pa_09_device_setup.png)
![PA-VM1 HA Status](screenshots/pa_10_device_ha.png)

---

## 4. Exact Site-to-Site IPsec VPN Summary

| Tunnel | Peers | IKE | Phase 2 Selector | Exact Local | Exact Remote | Crypto |
|---|---|---|---|---|---|---|
| `FGT1 ↔ PA-VM1` | `10.10.10.117 ↔ 10.10.10.121` | IKEv2 (PSK) | `Branch-DMZ` | `10.10.10.64/29` | `10.10.10.72/29` | DES/SHA1, DH14 |
| `FGT1 ↔ PA-VM1` | `10.10.10.117 ↔ 10.10.10.121` | IKEv2 (PSK) | `Branch-LAN` | `10.10.10.88/29` | `10.10.10.72/29` | DES/SHA1, DH14 |
| `R2 ↔ R11` | `10.10.10.109 ↔ 10.10.10.111` | IKEv1 (PSK) | `ACL-VPN-R2-R11` | `10.10.10.48/29` | `10.10.10.80/29` | AES-256/SHA-256, DH14, PFS14 |

---

## 5. Windows Server 2022 (`sec.lab`) & Windows 10 Workstation

- **`WinServer` (`10.10.10.66`):** Active Directory, DNS, NPS/RADIUS (`UDP 1812/1813`), Fortinet FSSO Collector (`TCP 8000 / UDP 8002`), IIS Web & Syslog, NTP (`W32Time`).
- **`Win10` (`10.10.10.35`):** Area 4 admin workstation.

![WinServer 2022 Desktop](screenshots/winserver_01_desktop.png)
![WinServer Server Manager](screenshots/winserver_02_server_manager.png)

---

## 6. Cisco `ISRv1` SD-WAN & Core/Area Routers (`R1`–`R12`)

All startup configurations are exported under [`configs/`](configs/). Live OSPF verification from `R9` and `R8` is saved in [`configs/R9_live_show.txt`](configs/R9_live_show.txt) and [`configs/R8_live_show.txt`](configs/R8_live_show.txt).

---

## 7. Change Log

- **2026-12-31:** Configured exact-subnet IPsec VPN (`FGT1 ↔ PA-VM1`, zero `0.0.0.0/0` Phase 2 selectors), exact App-ID security policies, and `No-NAT` + DIPP NAT on `PA-VM1`. Built interactive web portal (`index.html`) with all real screenshots and configs.
- **2026-12-28:** Removed `SophosXG1` from Area 8 and replaced with `PA-VM1` (PAN-OS 10.1.0). Removed `IPS1`/`NAT4` from Area 5.
- **2026-12-24:** Migrated all router-to-router links to `/31` with OSPF MD5 authentication.
