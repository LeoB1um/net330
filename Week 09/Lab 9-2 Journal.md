# Tech Journal: Lab 9-2, BGP Between Foster 202 and the ISPs

**Goal:** Use OSPF inside Foster 202 (AS 3033) and BGP between the autonomous systems so the Customer PC (10.200.24.2) can ping the DataCenter-Station (172.16.6.2). The only static route allowed is the default route on BTV-Router.

## Topology and AS Numbers

| Router | AS | Neighbors (peer IP) |
|---|---|---|
| BTV-Router (Foster 202) | 3033 | Vermont-ISP 192.168.2.1 |
| Vermont-ISP | 1010 | BTV 192.168.2.2, Pacific 192.168.1.2 |
| Pacific-ISP | 2054 | Vermont 192.168.1.1, Partner 192.168.3.2, Customer 192.168.4.2 |
| Partner Co | 34908 | Pacific 192.168.3.1 |
| Customer Co | 5132 | Pacific 192.168.4.1 |

| Network | Where | AS that advertises it |
|---|---|---|
| 192.168.1.0/30, 192.168.2.0/30 | Vermont links | 1010 |
| 192.168.3.0/30, 192.168.4.0/30 | Pacific links | 2054 |
| 10.15.6.0/24 | Partner LAN | 34908 |
| 10.200.24.0/24 | Customer LAN | 5132 |
| 172.16.x.x networks | Foster 202 | 3033 (via redistribution from OSPF) |

## How the pieces fit together

- **OSPF** (already running from Lab 9) handles routing inside Foster 202: BTV, MTL, and the MLS.
- **BGP** (eBGP) handles routing between the different autonomous systems.
- **BTV is the border router.** It speaks both protocols, so it has to move routes between them.
  - **Default route to the ISP:** BTV has a static default route toward Vermont-ISP. It hands that default to the rest of Foster 202 through OSPF, so MTL and the MLS know where to send anything they don't recognize (this is also the return path for replies).
  - **Foster 202 routes to the ISP:** `redistribute ospf 1` inside BGP gives Vermont-ISP all the Foster 202 networks, and Vermont passes them on to everyone else.

## Steps

1. Make sure OSPF works inside Foster 202 (Lab 9) and every directly connected link pings.
2. On BTV, add the static default route to Vermont-ISP.
3. On BTV, add `default-information originate` under OSPF.
4. Start a BGP process on every router with `router bgp <its own AS>`.
5. Define each BGP peer with `neighbor <peer IP> remote-as <peer AS>`.
6. Advertise the networks that belong to each AS with `network <address> mask <mask>`.
7. On BTV, add `redistribute ospf 1` under BGP instead of listing the 172.16 networks.
8. Verify neighbors (`show ip bgp summary`) and routes (`show ip route`), then ping end to end.

## Configuration Commands

**BTV-Router (AS 3033)**
```
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router ospf 1
 default-information originate
exit
router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
end
write memory
```
- `ip route 0.0.0.0 0.0.0.0 192.168.2.1` is the one allowed static route. It sends anything BTV doesn't know toward Vermont-ISP.
- `default-information originate` advertises that default into OSPF. MTL and the MLS then learn it as an `O*E2` route.
- `redistribute ospf 1` advertises all the Foster 202 OSPF routes into BGP.

**Vermont-ISP (AS 1010)**
```
enable
configure terminal
router bgp 1010
 neighbor 192.168.2.2 remote-as 3033
 neighbor 192.168.1.2 remote-as 2054
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
end
write memory
```

**Pacific-ISP (AS 2054)**
```
enable
configure terminal
router bgp 2054
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
end
write memory
```

**Partner Co (AS 34908)**
```
enable
configure terminal
router bgp 34908
 neighbor 192.168.3.1 remote-as 2054
 network 10.15.6.0 mask 255.255.255.0
end
write memory
```

**Customer Co (AS 5132)**
```
enable
configure terminal
router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 10.200.24.0 mask 255.255.255.0
end
write memory
```

## What each BGP command does

| Command | Purpose |
|---|---|
| `router bgp <AS>` | Starts the BGP process using that router's own AS number. |
| `neighbor <IP> remote-as <AS>` | Names a peer by its IP and tells the router which AS it is in. Both ends must be configured. A different remote AS makes it an eBGP session. |
| `network <address> mask <mask>` | Advertises a prefix. It only works if that exact prefix and mask is already in the routing table. |
| `redistribute ospf 1` | Copies OSPF routes into BGP so Foster 202 doesn't need a `network` line per subnet. |

## Verification Commands

```
show ip bgp summary
show ip bgp
show ip route
show run | section bgp
```

- `show ip bgp summary`: every neighbor should show a number (prefixes received) in the last column. `Active` or `Idle` means the session is not up.
- `show ip route` on **Pacific-ISP** and **Vermont-ISP**: `B` routes for the Foster 202 networks, 10.15.6.0, and 10.200.24.0.
- `show ip route` on **BTV**: `S* 0.0.0.0/0 via 192.168.2.1`, `O` routes for Foster 202, and `B` routes for the outside networks.
- `show ip route` on **MTL** and the **MLS**: an `O*E2 0.0.0.0/0` default from BTV.
- Ping from the Customer PC (10.200.24.2) to DataCenter-Station (172.16.6.2). The first ping can time out while ARP resolves, so ping again.

## Troubleshooting

| Step | What I did | What I found |
|---|---|---|
| 1 | Ran `show ip bgp summary` on all five routers. | Every session was up and receiving prefixes. |
| 2 | Compared `show ip route` on BTV and Pacific against what should be there. | BTV had no route to 192.168.1.0/30, and Pacific had none for 192.168.2.0/30. Those are the Vermont-ISP links. |
| 3 | Ran `show run | section bgp` on Vermont-ISP. | Both neighbors were there but there were no `network` statements, so Vermont was not advertising its own links. |
| 4 | Added the two `network` lines on Vermont-ISP and ran `clear ip bgp *`. | After about a minute, 192.168.2.0/30 appeared on Pacific and 192.168.1.0/30 appeared on BTV. |
| 5 | Ran `show run | section bgp` on BTV, Pacific, Partner, and Customer. | All matched the intended config. BTV correctly has no `network` lines, because it uses `redistribute ospf 1`. |
| 6 | Checked `show ip route` on MTL and the MLS. | Both had the `O*E2 0.0.0.0/0` default from BTV. |
| 7 | Pinged from the Customer PC to DataCenter-Station. | Replies came back. |

Commands used while troubleshooting:
```
show ip bgp summary
show ip route
show run | section bgp
show ip bgp
clear ip bgp *
```

## Takeaways

- Each router needs the right `network` lines for the networks it owns. If one is missing, the other ASes never learn that network, even though the BGP session shows as up.
- A BGP neighbor must be configured on both ends, with the correct peer IP and AS number.
- A `network` statement only advertises a prefix that is already in the routing table with the same mask.
- OSPF handles routing inside Foster 202, and BGP handles routing between ASes. BTV is the router that connects the two, using the default route going out and `redistribute ospf 1` going in.
- For a ping to work in both directions, every router on the path needs a route back. The OSPF default route from BTV provides that for MTL and the MLS.
- After changing BGP config, run `clear ip bgp *` and wait about a minute for the sessions to re-establish.
- Packet Tracer shows BGP route ages as `00:00:00`. That's a display quirk and not a problem.
- The only static route in this lab is the default route on BTV.
