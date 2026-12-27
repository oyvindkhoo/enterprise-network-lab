# Test plan

Every test with its expected and actual result. Key screenshots are in [evidence](../evidence/README.md).

**Result: 22 of 23 passed, 1 not tested.**

## Connectivity

| # | Test | Expected | Actual | Pass/Fail |
|---|---|---|---|---|
| C1 | PC in ADMIN pings PC in ENGINEERING | Success | Replies, TTL=127 (first packets lost to ARP) | Pass |
| C2 | Every HQ PC gets a DHCP address from 10.10.50.10 | Correct subnet, gateway = HSRP VIP | ADMIN .100, ENG .101, FIN .100, GUEST .100; gateway = .1 in each VLAN | Pass |
| C3 | Branch PC gets DHCP from R-BR | 10.20.x.x address | BR-STAFF 10.20.10.100, BR-GUEST 10.20.40.100 | Pass |
| C4 | HQ PC pings 8.8.8.8 | Success (via PAT) | Replies; R-HQ translates 10.10.10.103 to 203.0.113.2 | Pass |
| C5 | Branch PC pings 10.10.50.10 | Success via GRE tunnel | 4/4 replies; traceroute goes via 172.16.0.1 (Tunnel0) | Pass |
| C6 | `ping intranet.lab` from HQ PC | Resolves to 10.10.50.10 | Resolves to 10.10.50.10, 4/4 replies | Pass |

## High availability

| # | Test | Expected | Actual | Pass/Fail |
|---|---|---|---|---|
| H1 | `show standby brief` on DSW1/DSW2 | DSW1 active for 10/30/50/99, DSW2 active for 20/40 | As planned on both switches | Pass |
| H2 | Continuous ping from ADMIN PC to 8.8.8.8, then shut DSW1's uplinks | DSW2 takes over; only a few pings lost | 6 pings lost, then replies resumed through DSW2, active for all six VLANs | Pass |
| H3 | Bring DSW1 back | DSW1 pre-empts and becomes active again | DSW1 active again for 10, 30, 50 and 99 | Pass |
| H4 | Shut one EtherChannel member link | Port-channel stays up | Po1 stayed up (SU) with G1/0/2 down and G1/0/3 still bundled | Pass |
| H5 | Shut one access-switch uplink | STP reconverges; PCs keep connectivity | Covered by H2: ASW1 lost its uplink to DSW1 and PC-ADMIN stayed connected | Pass |

## Security

| # | Test | Expected | Actual | Pass/Fail |
|---|---|---|---|---|
| S1 | GUEST PC pings 8.8.8.8 | Success | Replies after ARP | Pass |
| S2 | GUEST PC pings 10.10.10.x / 10.10.50.10 | Blocked by ACL | Destination host unreachable, 0/4; ACL counted 4 denies | Pass |
| S3 | ENGINEERING PC pings FINANCE PC | Blocked by ACL | Destination host unreachable, 0/4; ACL counted 4 denies | Pass |
| S4 | SSH to a switch from ADMIN PC | Success | Logged in to ASW1 and, through the tunnel, SW-BR | Pass |
| S5 | SSH from ENGINEERING PC | Refused (VTY access-class) | Connection refused by remote host | Pass |
| S6 | Telnet to any device | Refused (SSH only) | Session closed immediately, no login prompt | Pass |
| S7 | Plug an unknown device into a port-secured port | Violation logged, port restricts | Unknown laptop blocked, 8 violations counted | Pass |
| S8 | Rogue DHCP server on an access port | Its offers are dropped (DHCP snooping) | Snooping is configured, but no rogue server was set up | Not tested |
| S9 | Connect a switch to a PortFast access port | BPDU guard err-disables the port | Port shut down when a switch was connected to ASW2 Fa0/2 | Pass |

## Routing

| # | Test | Expected | Actual | Pass/Fail |
|---|---|---|---|---|
| R1 | `show ip ospf neighbor` on R-HQ | Full with DSW1, DSW2, R-BR (over tunnel) | FULL with 1.1.1.1, 2.2.2.2 and 4.4.4.4 (Tunnel0) | Pass |
| R2 | `show ip route` on R-BR | HQ subnets learned via OSPF over Tunnel0 | All six HQ VLANs learned via 172.16.0.1, Tunnel0 | Pass |
| R3 | `show ip nat translations` on R-HQ after C4 | PAT entries present | 10.10.10.103 translated to 203.0.113.2 | Pass |
