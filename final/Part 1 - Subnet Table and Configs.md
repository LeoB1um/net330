# NET 330 Final Design Project, Part 1: Main Campus

Scope: Main Campus only (East, Central, West). North and South are listed in the table for the design but are not implemented in Packet Tracer, per the assignment.

## 1. Subnet / VLAN Table

All internal networks use 172.16.0.0/16. "Gateway device" is the router or multilayer switch that holds the SVI.

| VLAN ID | VLAN Name | Network Address | Subnet Mask | Default Gateway | Gateway Device |
|:---:|:---|:---|:---|:---|:---|
| 10 | Main-Clinic | 172.16.0.0/22 | 255.255.252.0 | 172.16.0.1 | Central-MLS |
| 20 | Main-Guest | 172.16.4.0/22 | 255.255.252.0 | 172.16.4.1 | Central-MLS |
| 30 | Main-Building-Control | 172.16.8.0/23 | 255.255.254.0 | 172.16.8.1 | Central-MLS |
| 100 | Main-Backbone | 172.16.10.0/24 | 255.255.255.0 | 172.16.10.1 | Central-MLS |
| 110 | East-Psych | 172.16.11.0/24 | 255.255.255.0 | 172.16.11.1 | East-MLS |
| 120 | West-Counseling | 172.16.12.0/24 | 255.255.255.0 | 172.16.12.1 | West-MLS |
| 130 | DC-Production | 172.16.13.0/24 | 255.255.255.0 | 172.16.13.1 | Central-MLS |
| 140 | DC-Development | 172.16.14.0/24 | 255.255.255.0 | 172.16.14.1 | Central-MLS |
| 150 | DC-Health-Records | 172.16.15.0/24 | 255.255.255.0 | 172.16.15.1 | Central-MLS |
| 210 | South-Clinic | 172.16.16.0/24 | 255.255.255.0 | 172.16.16.1 | NS-Border-MLS (not built) |
| 220 | South-Guest | 172.16.17.0/24 | 255.255.255.0 | 172.16.17.1 | NS-Border-MLS (not built) |
| 230 | South-Building-Control | 172.16.18.0/24 | 255.255.255.0 | 172.16.18.1 | NS-Border-MLS (not built) |
| 310 | North-Clinic | 172.16.19.0/24 | 255.255.255.0 | 172.16.19.1 | NS-Border-MLS (not built) |
| 320 | North-Guest | 172.16.20.0/24 | 255.255.255.0 | 172.16.20.1 | NS-Border-MLS (not built) |
| 330 | North-Building-Control | 172.16.21.0/24 | 255.255.255.0 | 172.16.21.1 | NS-Border-MLS (not built) |

**Sizing check (usable hosts = 2^(host bits) - 2):**
- Main Clinic and Main Guest need 600: /23 gives 510 (too small), so /22 gives 1022.
- Building Control needs 400: /23 gives 510.
- Backbone needs 150: /25 gives 126 (too small), so /24 gives 254.
- All other VLANs need 150: /24 gives 254.

**Reserved for router-to-router links (all in VLAN 100):** Border .2, East-MLS .3, West-MLS .4. Central-MLS .1 is the gateway.

## 2. Cabling

Initial device layout in Packet Tracer (taken before cabling; ISP-Router not in this screenshot):

![Packet Tracer device layout](screenshots/PT%20device%20layout.png)


| From | Port | To | Port | Type |
|---|---|---|---|---|
| ISP-Router | Gi0/0 | Border-Router | Gi0/0 | Public 152.16.10.0/24 (ISP .1, Border .2) |
| Border-Router | Gi0/1 | Core-SW | Fa0/1 | Access VLAN 100 |
| Core-SW | Fa0/2 | Central-MLS | Gi0/1 | Trunk |
| Core-SW | Fa0/3 | East-MLS | Gi0/1 | Trunk |
| Core-SW | Fa0/4 | West-MLS | Gi0/1 | Trunk |
| Central-MLS | Fa0/1 | Central-Edge (users) | Fa0/24 | Trunk |
| Central-MLS | Fa0/2 | DC-Edge | Fa0/24 | Trunk |
| East-MLS | Fa0/1 | East-Edge | Fa0/24 | Trunk |
| West-MLS | Fa0/1 | West-Edge | Fa0/24 | Trunk |

Edge access ports and endpoints:

| Switch | Port | VLAN | Endpoint | IP / Mask | Gateway |
|---|---|---|---|---|---|
| Central-Edge | Fa0/1 | 10 | PC-Clinic-Central | 172.16.0.10 / 255.255.252.0 | 172.16.0.1 |
| Central-Edge | Fa0/2 | 20 | (spare) | | |
| Central-Edge | Fa0/3 | 30 | (spare) | | |
| DC-Edge | Fa0/1 | 130 | Server-Production | 172.16.13.10 / 255.255.255.0 | 172.16.13.1 |
| DC-Edge | Fa0/2 | 140 | (spare) | | |
| DC-Edge | Fa0/3 | 150 | (spare) | | |
| East-Edge | Fa0/1 | 110 | PC-Psych-East | 172.16.11.10 / 255.255.255.0 | 172.16.11.1 |
| East-Edge | Fa0/2 | 10 | (spare) | | |
| East-Edge | Fa0/3 | 20 | (spare) | | |
| East-Edge | Fa0/4 | 30 | (spare) | | |
| West-Edge | Fa0/1 | 120 | PC-Counseling-West | 172.16.12.10 / 255.255.255.0 | 172.16.12.1 |
| West-Edge | Fa0/2 | 10 | PC-Clinic-West | 172.16.0.11 / 255.255.252.0 | 172.16.0.1 |
| West-Edge | Fa0/3 | 20 | (spare) | | |
| West-Edge | Fa0/4 | 30 | (spare) | | |

Spare ports are listed so each VLAN has at least one access port, as the assignment requires.

## 3. Device Configurations

Enter `enable` then `configure terminal` before each block. Use the same key on every OSPF link: `NET330key`.

### ISP-Router (2911)
```
hostname ISP-Router
interface GigabitEthernet0/0
 ip address 152.16.10.1 255.255.255.0
 no shutdown
end
write memory
```

### Border-Router (2911)
```
hostname Border-Router
interface GigabitEthernet0/0
 description To ISP
 ip address 152.16.10.2 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 description To Core (backbone VLAN 100)
 ip address 172.16.10.2 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330key
 no shutdown
ip route 0.0.0.0 0.0.0.0 152.16.10.1
router ospf 1
 router-id 4.4.4.4
 network 172.16.10.0 0.0.0.255 area 0
 default-information originate
end
write memory
```

### Core-SW (2960)
```
hostname Core-SW
vlan 10
 name Main-Clinic
vlan 20
 name Main-Guest
vlan 30
 name Main-Building-Control
vlan 100
 name Main-Backbone
vlan 110
 name East-Psych
vlan 120
 name West-Counseling
vlan 130
 name DC-Production
vlan 140
 name DC-Development
vlan 150
 name DC-Health-Records
interface FastEthernet0/1
 description To Border-Router
 switchport mode access
 switchport access vlan 100
interface range FastEthernet0/2 - 4
 description To distribution MLS (trunks)
 switchport mode trunk
end
write memory
```

### Central-MLS (3560)
```
hostname Central-MLS
ip routing
vlan 10
 name Main-Clinic
vlan 20
 name Main-Guest
vlan 30
 name Main-Building-Control
vlan 100
 name Main-Backbone
vlan 110
 name East-Psych
vlan 120
 name West-Counseling
vlan 130
 name DC-Production
vlan 140
 name DC-Development
vlan 150
 name DC-Health-Records
interface GigabitEthernet0/1
 description To Core-SW
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface FastEthernet0/1
 description To Central-Edge (users)
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface FastEthernet0/2
 description To DC-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Vlan10
 description Main Clinic gateway
 ip address 172.16.0.1 255.255.252.0
 no shutdown
interface Vlan20
 description Main Guest gateway
 ip address 172.16.4.1 255.255.252.0
 no shutdown
interface Vlan30
 description Building Control gateway
 ip address 172.16.8.1 255.255.254.0
 no shutdown
interface Vlan100
 description Backbone
 ip address 172.16.10.1 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330key
 no shutdown
interface Vlan130
 description DC Production gateway
 ip address 172.16.13.1 255.255.255.0
 no shutdown
interface Vlan140
 description DC Development gateway
 ip address 172.16.14.1 255.255.255.0
 no shutdown
interface Vlan150
 description DC Health Records gateway
 ip address 172.16.15.1 255.255.255.0
 no shutdown
router ospf 1
 router-id 1.1.1.1
 network 172.16.0.0 0.0.3.255 area 0
 network 172.16.4.0 0.0.3.255 area 0
 network 172.16.8.0 0.0.1.255 area 0
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.13.0 0.0.0.255 area 0
 network 172.16.14.0 0.0.0.255 area 0
 network 172.16.15.0 0.0.0.255 area 0
end
write memory
```

### East-MLS (3560)
```
hostname East-MLS
ip routing
vlan 10
 name Main-Clinic
vlan 20
 name Main-Guest
vlan 30
 name Main-Building-Control
vlan 100
 name Main-Backbone
vlan 110
 name East-Psych
interface GigabitEthernet0/1
 description To Core-SW
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface FastEthernet0/1
 description To East-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Vlan100
 description Backbone
 ip address 172.16.10.3 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330key
 no shutdown
interface Vlan110
 description Psych gateway
 ip address 172.16.11.1 255.255.255.0
 no shutdown
router ospf 1
 router-id 2.2.2.2
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.11.0 0.0.0.255 area 0
end
write memory
```

### West-MLS (3560)
```
hostname West-MLS
ip routing
vlan 10
 name Main-Clinic
vlan 20
 name Main-Guest
vlan 30
 name Main-Building-Control
vlan 100
 name Main-Backbone
vlan 120
 name West-Counseling
interface GigabitEthernet0/1
 description To Core-SW
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface FastEthernet0/1
 description To West-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Vlan100
 description Backbone
 ip address 172.16.10.4 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 NET330key
 no shutdown
interface Vlan120
 description Counseling gateway
 ip address 172.16.12.1 255.255.255.0
 no shutdown
router ospf 1
 router-id 3.3.3.3
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.12.0 0.0.0.255 area 0
end
write memory
```

### Edge switches (2960, one each: Central-Edge, DC-Edge, East-Edge, West-Edge)

The 2960 uses 802.1Q automatically, so no `encapsulation` line is needed. Change the VLAN lines for each switch.

**Central-Edge:**
```
hostname Central-Edge
vlan 10
 name Main-Clinic
vlan 20
 name Main-Guest
vlan 30
 name Main-Building-Control
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 30
interface FastEthernet0/24
 description Uplink to Central-MLS
 switchport mode trunk
end
write memory
```

**DC-Edge:**
```
hostname DC-Edge
vlan 130
 name DC-Production
vlan 140
 name DC-Development
vlan 150
 name DC-Health-Records
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 130
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 140
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 150
interface FastEthernet0/24
 description Uplink to Central-MLS
 switchport mode trunk
end
write memory
```

**East-Edge:**
```
hostname East-Edge
vlan 10
 name Main-Clinic
vlan 20
 name Main-Guest
vlan 30
 name Main-Building-Control
vlan 110
 name East-Psych
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 110
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 30
interface FastEthernet0/24
 description Uplink to East-MLS
 switchport mode trunk
end
write memory
```

**West-Edge:**
```
hostname West-Edge
vlan 10
 name Main-Clinic
vlan 20
 name Main-Guest
vlan 30
 name Main-Building-Control
vlan 120
 name West-Counseling
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 120
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 30
interface FastEthernet0/24
 description Uplink to West-MLS
 switchport mode trunk
end
write memory
```

### Endpoints (static IP, set in the PC IP Configuration tab)
| Host | IP | Mask | Gateway |
|---|---|---|---|
| PC-Psych-East | 172.16.11.10 | 255.255.255.0 | 172.16.11.1 |
| PC-Counseling-West | 172.16.12.10 | 255.255.255.0 | 172.16.12.1 |
| PC-Clinic-Central | 172.16.0.10 | 255.255.252.0 | 172.16.0.1 |
| PC-Clinic-West | 172.16.0.11 | 255.255.252.0 | 172.16.0.1 |
| Server-Production | 172.16.13.10 | 255.255.255.0 | 172.16.13.1 |

## 4. Verification

Run on each router or MLS:
```
show ip route
show ip ospf neighbor
show ip ospf interface brief
show vlan brief
show interfaces trunk
```

Expected results:
- Each router on VLAN 100 shows 3 OSPF neighbors (Border, Central, East, West minus itself). VLAN 100 is a shared broadcast segment, so only the DR and BDR form `FULL` with everyone; two non-DR routers sit at `2WAY/DROTHER` with each other. That is normal, and routes still work.
- Each router shows `O` routes for every other VLAN network.
- Border-Router shows `S*` for 0.0.0.0/0 to 152.16.10.1.

Ping tests:
| From | To | Path |
|---|---|---|
| PC-Psych-East (172.16.11.10) | PC-Counseling-West (172.16.12.10) | East-MLS, Central-MLS, West-MLS over OSPF |
| PC-Psych-East (172.16.11.10) | Server-Production (172.16.13.10) | East-MLS to Central-MLS |
| PC-Clinic-Central (172.16.0.10) | PC-Clinic-West (172.16.0.11) | Same VLAN 10, Layer 2 across trunks |
| PC-Counseling-West (172.16.12.10) | Central-MLS VLAN 10 gateway (172.16.0.1) | West-MLS to Central-MLS |

## 5. Notes: What Is Working and What Is Not

### Working

- **VLANs and trunks:** VLANs exist on the switches. All trunks (Core Fa0/2-4; Central Fa0/1, Fa0/2, Gi0/1; East and West Fa0/1, Gi0/1) are up, 802.1q, carrying VLANs 1-1005. Core Fa0/1 is in VLAN 100.
- **OSPF adjacencies (Area 0, VLAN 100):** Border is DR, Central is BDR. Central shows Border `FULL/DR`, East and West `FULL/DROTHER`. East and West show each other as `2WAY/DROTHER`, which is normal between two non-DR routers.
- **OSPF routes:** Central, East, and West each have `O` routes to every VLAN network they do not own (for example, East has 172.16.0.0/22, 4.0/22, 8.0/23, 12.0, 13.0, 14.0, 15.0).
- **Default route:** Border has `S*` 0.0.0.0/0 to 152.16.10.1 and originates it into OSPF. Central, East, and West show `O*E2` 0.0.0.0/0 via 172.16.10.2.
- **OSPF authentication:** Border Gi0/1 shows "Message digest authentication enabled, Youngest key id is 1", with 3 adjacent neighbors. Captured on Border only; the other routers reaching FULL with Border (which requires matching keys) suggests they match.
- **ISP link:** ISP shows its directly connected 152.16.10.0/24.

### Ping tests (all 4/4 replies)

| From | To | TTL | Result |
|---|---|---|---|
| PC-Counseling-West | 172.16.0.1 (Central Clinic gateway) | 254 | Works |
| PC-Clinic-Central | PC-Clinic-West (172.16.0.11) | 128 | Works (same VLAN 10, Layer 2) |
| PC-Psych-East | PC-Counseling-West (172.16.12.10) | 126 | Works (routed over OSPF) |
| PC-Psych-East | Server-Production (172.16.13.10) | 126 | Works (routed over OSPF) |

PC-Counseling-West to 172.16.0.1:

![Counseling-West to 172.16.0.1](screenshots/ping%20-%20Counseling-West%20to%20Central%20gateway.png)

PC-Clinic-Central to PC-Clinic-West (172.16.0.11):

![Clinic-Central to Clinic-West](screenshots/ping%20-%20Clinic-Central%20to%20Clinic-West.png)

PC-Psych-East to Server-Production (172.16.13.10) and PC-Counseling-West (172.16.12.10):

![Psych-East to Server-Production and Counseling-West](screenshots/ping%20-%20Psych-East%20to%20Server-Production%20and%20Counseling-West.png)

### Problems found and fixed

- **East-MLS missing a route to 172.16.12.0/24 and listing itself as a neighbor.** West's OSPF configuration had not been saved and was reconfigured, so East's output was stale. After West reconverged, East had the route, a `2WAY/DROTHER` entry for West, and no self-neighbor.
- **PC-Psych-East to Server-Production timed out (4/4).** The Data Center side lost its configuration after a Packet Tracer restart because it had not been saved. Reconfiguring fixed it. Lesson: run `write memory` on every device and save the `.pkt` file.

### Not working or not done

- **Internal hosts cannot reach the ISP (152.16.10.1).** The ISP has no route to 172.16.0.0/16 and there is no NAT. Border-Router can reach the ISP. Internet access is out of scope for Part 1.
- **North and South are not implemented**, per the assignment (Part 2). They are in the table and, per the device list, drawn in the design only.
- **Not captured:** `show ip ospf interface` on Central, East, and West, and output from the edge switches.

### Notes

- `show ip route` and `show ip ospf` are invalid on Core-SW because it is a Layer 2 2960. This is expected.
- `show ip ospf interface brief` shows Nbrs F/C as 0/0 even where neighbors exist, so `show ip ospf neighbor` is used instead.
- **Design choices:** VLAN IDs, the backbone gateway at Central, the Border's link on VLAN 100, and the OSPF key are my choices. The assignment does not fix them.
