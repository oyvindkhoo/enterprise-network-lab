# IP and VLAN plan

## HQ VLANs (gateway = HSRP virtual IP)

| VLAN | Name | Subnet | HSRP VIP (gateway) | DSW1 | DSW2 | HSRP active | DHCP range |
|---|---|---|---|---|---|---|---|
| 10 | ADMIN | 10.10.10.0/24 | 10.10.10.1 | .2 | .3 | DSW1 | .100–.200 |
| 20 | ENGINEERING | 10.10.20.0/24 | 10.10.20.1 | .2 | .3 | DSW2 | .100–.200 |
| 30 | FINANCE | 10.10.30.0/24 | 10.10.30.1 | .2 | .3 | DSW1 | .100–.200 |
| 40 | GUEST | 10.10.40.0/24 | 10.10.40.1 | .2 | .3 | DSW2 | .100–.200 |
| 50 | SERVERS | 10.10.50.0/24 | 10.10.50.1 | .2 | .3 | DSW1 | static only |
| 99 | MGMT | 10.10.99.0/24 | 10.10.99.1 | .2 | .3 | DSW1 | static only |
| 999 | BLACKHOLE | (none) | (none) | | | | Native VLAN on trunks; unused ports |

Active role is split across DSW1 and DSW2 to load-share. Match the Rapid PVST+ root bridge to the HSRP active switch for each VLAN.

## Branch VLANs (gateway = R-BR subinterface)

| VLAN | Name | Subnet | Gateway (R-BR) | DHCP range |
|---|---|---|---|---|
| 110 | BR-STAFF | 10.20.10.0/24 | 10.20.10.1 | .100–.200 |
| 140 | BR-GUEST | 10.20.40.0/24 | 10.20.40.1 | .100–.200 |
| 199 | BR-MGMT | 10.20.99.0/24 | 10.20.99.1 | static only |

## Static addresses

| Device | Interface / role | Address |
|---|---|---|
| SRV | Server (VLAN 50) | 10.10.50.10 |
| ASW1 | SVI VLAN 99 | 10.10.99.11 |
| ASW2 | SVI VLAN 99 | 10.10.99.12 |
| SW-BR | SVI VLAN 199 | 10.20.99.11 |

## Point-to-point and WAN links

| Link | Subnet | Side A | Side B |
|---|---|---|---|
| DSW1 – R-HQ | 10.0.0.0/30 | DSW1 .1 | R-HQ .2 |
| DSW2 – R-HQ | 10.0.0.4/30 | DSW2 .5 | R-HQ .6 |
| R-HQ – R-ISP | 203.0.113.0/30 | R-HQ .2 | R-ISP .1 |
| R-BR – R-ISP | 198.51.100.0/30 | R-BR .2 | R-ISP .1 |
| GRE Tunnel0 (HQ – branch) | 172.16.0.0/30 | R-HQ .1 | R-BR .2 |
| R-ISP Loopback0 | 8.8.8.8/32 | "Internet" test target | |

The WAN subnets use documentation ranges (RFC 5737), so they never clash with real addresses.

## Routing

- OSPF process 1, area 0, on R-HQ, DSW1, DSW2, R-BR, and the GRE tunnel
- User-facing SVIs are passive; VLAN 99 stays active so DSW1 and DSW2 can route through each other
- R-HQ and R-BR: default route to R-ISP; R-HQ runs `default-information originate`
- R-ISP knows only the public /30s and its loopback (no routes to private space, as in real life)
- NAT/PAT overload on R-HQ (all HQ VLANs) and on R-BR (branch VLANs) to their WAN interface
