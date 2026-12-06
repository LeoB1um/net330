# NET 330 Final Project, Part 2

Builds on Part 1. Addressing comes from the Part 1 subnet table.

## 1. Changes to the Packet Tracer File

**Part 2 change:** Part 1 used one `NS-Border-MLS` for North and South (Part 1 is left as submitted). Part 2 needs three border devices (Main, South, North), each with its own public network and its own VLAN 1 public IP. For Part 2, replace `NS-Border-MLS` with two 3560 switches: **South-MLS** (South VLANs 210-230) and **North-MLS** (North VLANs 310-330).

**Devices to add:**

| Device | Model | Notes |
|---|---|---|
| South-MLS | 3560 | Replaces NS-Border-MLS |
| North-MLS | 3560 | New |
| DHCP-Main | Server | 172.16.13.11, on DC-Edge, VLAN 130 |
| Web-Main | Server | 172.16.13.12, on DC-Edge, VLAN 130 (static NAT target) |
| DHCP-South | Server | 172.16.16.10, on South-Edge, VLAN 210 |
| DHCP-North | Server | 172.16.19.10, on North-Edge, VLAN 310 |
| PC-Clinic-South, PC-Guest-South | PC | DHCP clients |
| PC-Clinic-North, PC-Guest-North | PC | DHCP clients |

**Cabling:**

| From | Port | To | Port | Type |
|---|---|---|---|---|
| ISP-Router | Gi0/1 | South-MLS | Gi0/1 | Public 212.232.16.0/24 (ISP .1, South .2), access VLAN 1 |
| ISP-Router | Gi0/2 | North-MLS | Gi0/1 | Public 89.25.202.0/24 (ISP .1, North .2), access VLAN 1 |
| South-MLS | Fa0/1 | South-Edge | Fa0/24 | Trunk |
| North-MLS | Fa0/1 | North-Edge | Fa0/24 | Trunk |
| DC-Edge | Fa0/4 | DHCP-Main | NIC | Access VLAN 130 |
| DC-Edge | Fa0/5 | Web-Main | NIC | Access VLAN 130 |
| South-Edge | Fa0/1 | DHCP-South | NIC | Access VLAN 210 |
| South-Edge | Fa0/2 | PC-Clinic-South | NIC | Access VLAN 210 |
| South-Edge | Fa0/3 | PC-Guest-South | NIC | Access VLAN 220 |
| South-Edge | Fa0/4 | (spare) | | Access VLAN 230 |
| North-Edge | Fa0/1 | DHCP-North | NIC | Access VLAN 310 |
| North-Edge | Fa0/2 | PC-Clinic-North | NIC | Access VLAN 310 |
| North-Edge | Fa0/3 | PC-Guest-North | NIC | Access VLAN 320 |
| North-Edge | Fa0/4 | (spare) | | Access VLAN 330 |

North and South are not in OSPF (Part 2 does not ask for it). They reach Main only through the ISP, using public addresses.

## 2. Public Addressing

| Site | Shared network | ISP side | Border side | Static NAT (public to private) |
|---|---|---|---|---|
| Main | 152.16.10.0/24 | 152.16.10.1 (Gi0/0) | 152.16.10.2 (Border Gi0/0) | 152.16.10.10 to 172.16.13.12 (Web-Main) |
| South | 212.232.16.0/24 | 212.232.16.1 (Gi0/1) | 212.232.16.2 (South-MLS Vlan1) | none |
| North | 89.25.202.0/24 | 89.25.202.1 (Gi0/2) | 89.25.202.2 (North-MLS Vlan1) | none |

## 3. DHCP

### 3.1 Server IP settings (static)

| Server | IP | Mask | Gateway |
|---|---|---|---|
| DHCP-Main | 172.16.13.11 | 255.255.255.0 | 172.16.13.1 |
| Web-Main | 172.16.13.12 | 255.255.255.0 | 172.16.13.1 |
| DHCP-South | 172.16.16.10 | 255.255.255.0 | 172.16.16.1 |
| DHCP-North | 172.16.19.10 | 255.255.255.0 | 172.16.19.1 |

### 3.2 DHCP pools

Create in each server under **Services > DHCP**, service **On**. Use **Save** (not Add) to edit `serverPool`; use **Add** for new pools. DNS 0.0.0.0 and TFTP/WLC 0.0.0.0 throughout.

**DHCP-Main:**

| Pool name | Default gateway | Start IP | Mask | Max users |
|---|---|---|---|---|
| serverPool (Backbone, VLAN 100) | 172.16.10.1 | 172.16.10.100 | 255.255.255.0 | 100 |
| Clinic (10) | 172.16.0.1 | 172.16.0.20 | 255.255.252.0 | 1000 |
| Guest (20) | 172.16.4.1 | 172.16.4.10 | 255.255.252.0 | 1000 |
| Building-Control (30) | 172.16.8.1 | 172.16.8.10 | 255.255.254.0 | 500 |
| Production (130) | 172.16.13.1 | 172.16.13.50 | 255.255.255.0 | 200 |
| Development (140) | 172.16.14.1 | 172.16.14.10 | 255.255.255.0 | 200 |
| Health-Records (150) | 172.16.15.1 | 172.16.15.10 | 255.255.255.0 | 200 |
| Psych (110) | 172.16.11.1 | 172.16.11.20 | 255.255.255.0 | 200 |
| Counseling (120) | 172.16.12.1 | 172.16.12.20 | 255.255.255.0 | 200 |

Psych and Counseling are not "Central" VLANs, but their workstations also need DHCP, so I added them.

**DHCP-South:**

| Pool name | Default gateway | Start IP | Mask | Max users |
|---|---|---|---|---|
| serverPool (South-Clinic, 210) | 172.16.16.1 | 172.16.16.50 | 255.255.255.0 | 150 |
| South-Guest (220) | 172.16.17.1 | 172.16.17.10 | 255.255.255.0 | 200 |

**DHCP-North:**

| Pool name | Default gateway | Start IP | Mask | Max users |
|---|---|---|---|---|
| serverPool (North-Clinic, 310) | 172.16.19.1 | 172.16.19.50 | 255.255.255.0 | 150 |
| North-Guest (320) | 172.16.20.1 | 172.16.20.10 | 255.255.255.0 | 200 |

Pool starts avoid the static addresses already used (.1 gateways, .10 to .12 servers and PCs).

### 3.3 Helper addresses

Add under each SVI (3560 CLI). Main points to 172.16.13.11.

**Central-MLS:**
```
interface Vlan10
 ip helper-address 172.16.13.11
interface Vlan20
 ip helper-address 172.16.13.11
interface Vlan30
 ip helper-address 172.16.13.11
interface Vlan100
 ip helper-address 172.16.13.11
interface Vlan140
 ip helper-address 172.16.13.11
interface Vlan150
 ip helper-address 172.16.13.11
```
VLAN 130 does not need one; the server is on that VLAN.

**East-MLS:**
```
interface Vlan110
 ip helper-address 172.16.13.11
```

**West-MLS:**
```
interface Vlan120
 ip helper-address 172.16.13.11
```

South and North helpers are in their full configs in Section 4.

### 3.3a North and South DHCP summary

The PCs do not have fixed IPs. They get an address from the server's pool. The first client on a pool normally receives the pool's start IP (expected, not guaranteed).

| PC | VLAN | Server | Pool | Expected IP | Gateway |
|---|---|---|---|---|---|
| PC-Clinic-South | 210 | DHCP-South (172.16.16.10) | serverPool | 172.16.16.50 | 172.16.16.1 |
| PC-Guest-South | 220 | DHCP-South | South-Guest | 172.16.17.10 | 172.16.17.1 |
| PC-Clinic-North | 310 | DHCP-North (172.16.19.10) | serverPool | 172.16.19.50 | 172.16.19.1 |
| PC-Guest-North | 320 | DHCP-North | North-Guest | 172.16.20.10 | 172.16.20.1 |

What each part needs:
- **Server:** set the static IP (3.1), then create the pools (3.2). Set the PC to **DHCP** in its IP Configuration tab.
- **Clinic PCs:** no helper address. The server is on the same VLAN, so the broadcast reaches it directly.
- **Guest PCs:** need `ip helper-address` on Vlan220 (South, to 172.16.16.10) and Vlan320 (North, to 172.16.19.10). These are already in the South-MLS and North-MLS configs in Section 4.

### 3.4 Switch change on DC-Edge
```
interface range FastEthernet0/4 - 5
 switchport mode access
 switchport access vlan 130
```

### 3.5 Clients

Switch the Part 1 PCs (PC-Clinic-Central, PC-Clinic-West, PC-Psych-East, PC-Counseling-West) from Static to **DHCP** in the IP Configuration tab. Set the new North and South PCs to DHCP. Server-Production can stay static.

## 4. Routing Through the ISP

### ISP-Router (add to Part 1 config)
```
interface GigabitEthernet0/1
 description To South-MLS
 ip address 212.232.16.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/2
 description To North-MLS
 ip address 89.25.202.1 255.255.255.0
 no shutdown
end
write memory
```
The ISP has no static or dynamic routes. It reaches all three public networks because they are directly connected.

### Border-Router, Main (add to Part 1 config)

Default route to the ISP is already in Part 1 (`ip route 0.0.0.0 0.0.0.0 152.16.10.1`). The NAT/PAT additions are in Section 5.

### South-MLS (3560, new)
```
hostname South-MLS
ip routing
vlan 210
 name South-Clinic
vlan 220
 name South-Guest
vlan 230
 name South-Building-Control
interface GigabitEthernet0/1
 description To ISP-Router Gi0/1
 switchport mode access
 no shutdown
interface FastEthernet0/1
 description To South-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Vlan1
 description Public, to ISP
 ip address 212.232.16.2 255.255.255.0
 ip nat outside
 no shutdown
interface Vlan210
 description South Clinic gateway
 ip address 172.16.16.1 255.255.255.0
 ip nat inside
 no shutdown
interface Vlan220
 description South Guest gateway
 ip address 172.16.17.1 255.255.255.0
 ip helper-address 172.16.16.10
 ip nat inside
 no shutdown
interface Vlan230
 description South Building Control gateway
 ip address 172.16.18.1 255.255.255.0
 ip nat inside
 no shutdown
ip route 0.0.0.0 0.0.0.0 212.232.16.1
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat pool PAT-SOUTH 212.232.16.2 212.232.16.2 netmask 255.255.255.0
ip nat inside source list 1 pool PAT-SOUTH overload
end
write memory
```

### North-MLS (3560, new)
```
hostname North-MLS
ip routing
vlan 310
 name North-Clinic
vlan 320
 name North-Guest
vlan 330
 name North-Building-Control
interface GigabitEthernet0/1
 description To ISP-Router Gi0/2
 switchport mode access
 no shutdown
interface FastEthernet0/1
 description To North-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Vlan1
 description Public, to ISP
 ip address 89.25.202.2 255.255.255.0
 ip nat outside
 no shutdown
interface Vlan310
 description North Clinic gateway
 ip address 172.16.19.1 255.255.255.0
 ip nat inside
 no shutdown
interface Vlan320
 description North Guest gateway
 ip address 172.16.20.1 255.255.255.0
 ip helper-address 172.16.19.10
 ip nat inside
 no shutdown
interface Vlan330
 description North Building Control gateway
 ip address 172.16.21.1 255.255.255.0
 ip nat inside
 no shutdown
ip route 0.0.0.0 0.0.0.0 89.25.202.1
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat pool PAT-NORTH 89.25.202.2 89.25.202.2 netmask 255.255.255.0
ip nat inside source list 1 pool PAT-NORTH overload
end
write memory
```

### South-Edge and North-Edge (2960)

**South-Edge:**
```
hostname South-Edge
vlan 210
 name South-Clinic
vlan 220
 name South-Guest
vlan 230
 name South-Building-Control
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 210
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 210
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 220
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 230
interface FastEthernet0/24
 description Uplink to South-MLS
 switchport mode trunk
end
write memory
```

**North-Edge:**
```
hostname North-Edge
vlan 310
 name North-Clinic
vlan 320
 name North-Guest
vlan 330
 name North-Building-Control
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 310
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 310
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 320
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 330
interface FastEthernet0/24
 description Uplink to North-MLS
 switchport mode trunk
end
write memory
```

## 5. Static NAT and PAT on Main Border-Router

Add to the Part 1 Border-Router config:
```
interface GigabitEthernet0/0
 ip nat outside
interface GigabitEthernet0/1
 ip nat inside
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat pool PAT-MAIN 152.16.10.2 152.16.10.2 netmask 255.255.255.0
ip nat inside source list 1 pool PAT-MAIN overload
ip nat inside source static 172.16.13.12 152.16.10.10
end
write memory
```
Web-Main (172.16.13.12) is the static NAT target. Make sure its HTTP service is on (Services > HTTP).

## 6. Verification Commands

```
show ip nat translations
show ip nat statistics
show ip route
show ip interface brief
```
On clients, `ipconfig` shows the DHCP address, mask, and gateway.

## 7. Notes: What Is Working and What Is Not

### Working

- **DHCP:** the PCs on Main, South, and North received addresses from their VLAN's pool with the correct gateway. For example, PC-Clinic-South got 172.16.16.50 and PC-Clinic-North got 172.16.19.50.
- **ISP routing (ping tests, all Successful):**

  | Source | Destination | Tests |
  |---|---|---|
  | Border-Router | ISP-Router | Main shared network (152.16.10.0/24) |
  | South-MLS | ISP-Router | South shared network (212.232.16.0/24) |
  | North-MLS | ISP-Router | North shared network (89.25.202.0/24) |
  | Border-Router | North-MLS | Public to public through the ISP |
  | Border-Router | South-MLS | Public to public through the ISP |
  | North-MLS | South-MLS | Public to public through the ISP |

- **Static NAT (Main):** Border-Router shows the static entry `152.16.10.10 <-> 172.16.13.12` (Web-Main).
- **PAT on all three borders:**
  - North-MLS: `172.16.19.50:1026` becomes `89.25.202.2:1026` for `152.16.10.10:80`.
  - South-MLS: `172.16.16.50:1025` becomes `212.232.16.2:1025` for `152.16.10.10:80`.
  - Main: West-MLS, Central-MLS, and East-MLS (private addresses) pinged the ISP-Router successfully, which works only if PAT on the Border-Router is translating.
- **Final test:** PC-Clinic-North loaded `http://152.16.10.10` (the "Welcome to Cisco Packet Tracer" page), and South traffic reached the same address. This uses DHCP, PAT on North and South, the ISP, and static NAT on Main together.

### Problems found and fixed

- **Counseling DHCP pool** had gateway 172.16.16.1 and start 172.16.16.10, which is South-Clinic's subnet. Corrected to gateway 172.16.12.1 and start 172.16.12.20.
- **South-MLS NAT table was empty** on the first check even though the page loaded. The entry had most likely timed out; it appeared on a fresh load.

### Not tested or not done

- **DHCP pools with no client:** Development (140), Health-Records (150), Production (130), and Building-Control (30). No PC was placed in those VLANs, so those pools were not exercised.
- **Building Control at South and North** (VLANs 230 and 330) has no DHCP pool. Part 2 asks only for Clinic and Guest there.
- **Main internal hosts cannot be reached from the Internet** except through the static NAT address 152.16.10.10 (Web-Main). This is by design.
