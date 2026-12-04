# Tech Journal: Lab 12, Intro to IPv6 (Champlain to Middlebury)

> Source key: **[LAB]** = stated in the assignment text. **[OBSERVED]** = seen in my Packet Tracer results. **[OUTSIDE]** = general Cisco/Packet Tracer knowledge, not from my repo or the assignment.

## Topology [LAB] [OBSERVED]
| Device | Interface | Address | Connects to |
|---|---|---|---|
| CC-R | Fa0/1 | 2620:E4:C000::1/64 | Champlain LAN (host uses SLAAC) |
| CC-R | Fa0/0 | autoconfig (1800:2200:185::/64) | VTEL hub |
| MC-R | Fa0/1 | 2001:1890:139D::1/64 | Middlebury LAN (host uses SLAAC) |
| MC-R | Fa0/0 | autoconfig (1800:2200:185::/64) | VTEL hub |
| VTEL-R | Fa0/0 | 1800:2200:185:0:2D0:FFFF:FE07:BD01 (eui-64) | VTEL hub |

- [OBSERVED] Prefixes: Champlain 2620:E4:C000::/64, Middlebury 2001:1890:139D::/64, VTEL 1800:2200:185::/64.
- [OBSERVED] The map label for VTEL reads `1800:2200:185.0/64`. That is a typo, and the correct form is `1800:2200:185::/64`.

## Configuration
**CC-R**
```
enable
configure terminal
hostname CC-R
ipv6 unicast-routing
ipv6 general-prefix champ-pre 2620:E4:C000::/64
interface fastethernet0/1
 ipv6 address 2620:E4:C000::1/64
 no shutdown
 ipv6 rip 1 enable
exit
interface fastethernet0/0
 ipv6 address autoconfig
 no shutdown
 ipv6 rip 1 enable
end
```

**MC-R** is the same, with `midd-pre`, `2001:1890:139D::/64` and `2001:1890:139D::1/64`.

**VTEL-R**
```
enable
configure terminal
ipv6 unicast-routing
interface fastethernet0/0
 ipv6 address 1800:2200:185::/64 eui-64
 no shutdown
 ipv6 rip 1 enable
end
```

- [LAB] `ipv6 unicast-routing` is needed because Cisco won't route IPv6 between interfaces by default. `eui-64` builds the host part from the MAC address. `ipv6 address autoconfig` takes the prefix from the router advertisement.
- [LAB] Hosts use Auto Config (SLAAC) on the IPv6 section of IP Configuration.
- [OUTSIDE] On some IOS versions `ipv6 rip 1 enable` needs `ipv6 router rip 1` first.
- [OUTSIDE] Each interface gets an `exit` between configurations. Without it, IOS still accepts the next `interface` command.

## Troubleshooting log [OBSERVED]
1. **VTEL had no address.** `show ipv6 interface brief` showed Fa0/0 `up/up` but `unassigned`. CC-R and MC-R only had link-local addresses on Fa0/0 and no `1800:` address. After re-entering `ipv6 unicast-routing` and the eui-64 address on VTEL, VTEL showed a `C` and an `L` route for 1800:2200:185::/64.
2. **Routers had no connected routes for their LANs.** CC-R and MC-R had RIP routes but no `C` or `L` entries for Fa0/1, even though the addresses showed in `show ipv6 interface brief`. I had used `ipv6 address champ-pre ::1/64` (general-prefix form). The assignment's example is the plain `ipv6 address 2620:E4:C000::1/64`. After switching to the plain address, CC-R to Champlain Host and MC-R to Middlebury Host succeeded in the PDU list.
   - Cause: [OUTSIDE] inference. I believe Packet Tracer didn't install the connected route for the general-prefix address. I haven't confirmed this.
3. **Hosts.** Auto Config gave Champlain Host `2620:E4:C000:0:200:CFF:FE92:1DCD/64` and Middlebury Host `2001:1890:139D:0:202:17FF:FED9:E22B/64`. Their default gateways were each router's Fa0/1 link-local address.

## Takeaways
- SLAAC and `autoconfig` only work if the router sending advertisements has its own address and `ipv6 unicast-routing` enabled.
- RIP exchanges routes over link-local addresses, so it can look healthy while an interface still has no global address.
- A missing `C` entry in `show ipv6 route` means the address is not installed as a connected route.
