# Tech Journal: Lab 11-1, Standard and Extended Named ACLs

> Source key: **[LAB]** = stated in the lab/activity text. **[OBSERVED]** = seen in my Packet Tracer results. **[OUTSIDE]** = general Cisco IOS knowledge, not from my repo (verify in PT). 

## Topology (from `show ip interface brief` and the diagram) [OBSERVED]
| Router | Interface | Address | Connects to |
|---|---|---|---|
| R2 | Fa0/0 | 192.168.10.1 | PC1/PC2 LAN |
| R2 | Fa0/1 | 192.168.11.1 | PC3/PC4 LAN |
| R2 | S0/0/0 | 10.1.1.1 | R1 |
| R1 | S0/0/0 | 10.1.1.2 | R2 |
| R1 | S0/1/0 | 10.2.2.1 | R3 |
| R1 | S0/2/0 | 200.200.200.1 | ISP |
| R1 | Fa0/0 | 192.168.20.1 | Server LAN (Mail .200, Web .201, File .210) |

## Goal 2: Standard named ACL STND-1 on R3 (block 192.168.11.0/24 inbound)
```
R3(config)# ip access-list standard STND-1
R3(config-std-nacl)# deny 192.168.11.0 0.0.0.255
R3(config-std-nacl)# permit any
R3(config-std-nacl)# exit
R3(config)# interface serial 0/0/0
R3(config-if)# ip access-group STND-1 in
```
- [LAB] Standard ACLs filter on source address only, so they go close to the destination. Every ACL ends in an implicit deny, so `permit any` is added.
- [OUTSIDE] Wildcard mask `0.0.0.255` matches the whole /24. `in` filters packets entering the interface.
- [OBSERVED] PC3 to PC5 fails. PC5 to PC3 and PC5 to PC4 also fail, because the replies from 192.168.11.0/24 are blocked inbound on R3. PC1 to PC5 works.

## Goal 3: Extended named ACL EXTEND-1 on R2 (block 192.168.10.0/24 to 200.200.200.1)
```
R2(config)# ip access-list extended EXTEND-1
R2(config-ext-nacl)# deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
R2(config-ext-nacl)# permit ip any any
R2(config-ext-nacl)# exit
R2(config)# interface serial 0/0/0
R2(config-if)# ip access-group EXTEND-1 out
```
- [LAB] Extended ACLs filter on protocol, source, destination and ports, and go close to the source. Applied outbound on R2 S0/0/0.
- [OBSERVED] PC1 ping to 200.200.200.1 returns `Reply from 192.168.10.1: Destination host unreachable` (R2 itself rejects it). PC1 can still reach PC2, PC4, PC5, the ISP, and all three servers.

## Bonus ACLs on R1 [OUTSIDE for the syntax; the requirements are [LAB]]
Requirements [LAB]: (a) deny the ISP to the File Server 192.168.20.210, allow everything else; (b) only Mail to the Mail Server 192.168.20.200; (c) only Web to the Web Server 192.168.20.201. Two of three are required. ISP network is 200.200.200.0/24 [LAB].

**Mail + Web (one ACL, outbound on the server LAN interface so it covers every source):**
```
R1(config)# ip access-list extended SERVER-ACCESS
R1(config-ext-nacl)# permit tcp any host 192.168.20.200 eq 25
R1(config-ext-nacl)# permit tcp any host 192.168.20.201 eq 80
R1(config-ext-nacl)# deny ip any host 192.168.20.200
R1(config-ext-nacl)# deny ip any host 192.168.20.201
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit
R1(config)# interface fastethernet 0/0
R1(config-if)# ip access-group SERVER-ACCESS out
```
**Optional File Server rule (ISP side, inbound on S0/2/0):**
```
R1(config)# ip access-list extended NO-ISP-TO-FILE
R1(config-ext-nacl)# deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit
R1(config)# interface serial 0/2/0
R1(config-if)# ip access-group NO-ISP-TO-FILE in
```
- Rule order matters: the first match wins, so the two `permit tcp` lines must be above the `deny ip` lines.
- Only one ACL can be applied per interface per direction, which is why Mail and Web share one ACL.

Tests [LAB]: Web via PC Web Browser to 192.168.20.201; Mail via `telnet 192.168.20.200 25` (`Open` = port open, Ctrl+] cancels); ping to the servers should fail from the PCs.

**Results [OBSERVED], from PC1, before vs after SERVER-ACCESS:**
| Test | Before | After |
|---|---|---|
| Web browser to 192.168.20.201 | Loads | Loads |
| `telnet 192.168.20.200 25` | Open | Open |
| Ping 192.168.20.200 (Mail) | Replies | `Destination host unreachable` from 10.1.1.2 |
| Ping 192.168.20.201 (Web) | Replies | `Destination host unreachable` from 10.1.1.2 |
| Ping 192.168.20.210 (File) | Replies | Replies |

10.1.1.2 is R1's S0/0/0, so R1 itself rejected the pings, which points to its ACL as the cause.

## Verification commands [OUTSIDE]
```
show access-lists
show ip interface serial 0/0/0
show running-config | section access
copy running-config startup-config
```

## Issues uncovered and troubleshooting
The configs worked on the first try, but two things needed checking.

**Issue 1: Wrong ACL name on R2.**
- *Symptom:* My R2 ACL was named `EXT-1`. The activity text names it `EXTEND-1`. I only noticed after reading the task text, and the activity's Check Results looks for ACLs by name.
- *Steps:* Removed the ACL from the interface, deleted the old ACL, created the correctly named one, re-applied it, and saved.
```
R2(config)# interface serial 0/0/0
R2(config-if)# no ip access-group EXT-1 out
R2(config-if)# exit
R2(config)# no ip access-list extended EXT-1
R2(config)# ip access-list extended EXTEND-1
R2(config-ext-nacl)# deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
R2(config-ext-nacl)# permit ip any any
R2(config-ext-nacl)# exit
R2(config)# interface serial 0/0/0
R2(config-if)# ip access-group EXTEND-1 out
R2# write memory
```
- *Result:* Check Results shows R2 `EXTEND-1` and `Access-group Out` as Correct. PC1 to 200.200.200.1 still fails.

**Issue 2: Check Results showed only 40%.**
- *Symptom:* 4 of 10 points.
- *Steps:* Opened the Assessment Items tab to see which items were red.
- *Finding:* The six incorrect items are all from the VTY task: R1 ACL `STND-2` and VTY Lines 0 to 4 `Access Control In`. The assignment says to skip that task. The four items I was meant to do (R2 `EXTEND-1` and its S0/0/0 Out, R3 `STND-1` and its S0/0/0 In) are all Correct.

**Behavior worth noting (not an error):** After `STND-1`, PC5 pinging PC3 or PC4 also fails, not just PC3 to PC5. The request gets through, but the reply has a source in 192.168.11.0/24 and is blocked inbound on R3 S0/0/0.

Commands used while checking:
```
show ip interface brief
show access-lists
show running-config | section access
show running-config | section interface FastEthernet0/0
write memory
```

## Takeaways
- Standard ACLs match source only, so they go close to the destination. Extended ACLs match protocol, source, destination and ports, so they go close to the source.
- Every ACL ends with an implicit deny, so the last line needs `permit any` or `permit ip any any`.
- ACL names must match the activity exactly, or Check Results marks them wrong.
- Order matters: the first matching line wins. The `permit tcp` lines in `SERVER-ACCESS` have to be above the `deny ip` lines.
- Only one ACL can be applied per interface per direction, so Mail and Web share one ACL on R1 Fa0/0 out.
- A standard ACL on inbound traffic also blocks replies from the denied network, so pings fail in both directions.
- `Destination host unreachable` from a router address means that router refused the packet. A plain timeout would point at routing instead.
