# Enterprise Network Lab: HQ + Branch

A two-site company network built in Cisco Packet Tracer: a redundant HQ campus and a small branch office, connected over a simulated internet with a GRE tunnel. It covers segmentation, high availability, dynamic routing, NAT, and Layer 2 security. 22 of 23 planned tests passed (one not run), and four faults are written up from symptom to fix.

**Why I built this:** I passed my CCNA in December 2026 and wanted to put it into practice. Instead of separate exercises for each topic, I built one network where switching, routing, redundancy, services and security all have to work together, then tested it and wrote up what broke.

![Topology](diagrams/topology.svg)

## What this lab demonstrates

| Area | Features |
|---|---|
| Segmentation | VLANs per department, guest and management VLANs, 802.1Q trunks, native VLAN changed to an unused VLAN |
| Routing | Inter-VLAN routing (SVIs at HQ, router-on-a-stick at the branch), OSPF single area 0, default route originated from the HQ edge |
| High availability | HSRP v2 on both HQ distribution switches (load-shared per VLAN), LACP EtherChannel between them, Rapid PVST+ |
| Site-to-site | GRE tunnel between HQ and branch carrying OSPF |
| Internet | NAT/PAT overload at both sites to a simulated ISP |
| Services | Central DHCP and DNS server at HQ, `ip helper-address` relay |
| Security | Guest isolation ACL, Engineering-to-Finance block, SSH-only management restricted to the Admin VLAN, port security, BPDU guard, DHCP snooping, central Syslog |

## Topology summary

- **ISP:** `R-ISP` (simulated internet, Loopback0 `8.8.8.8` as the "internet" test target)
- **HQ:** `R-HQ` edge router → `DSW1` / `DSW2` (multilayer distribution switches, HSRP and OSPF) → `ASW1` / `ASW2` access switches (dual-uplinked) → PCs, a guest access point, a DHCP/DNS server
- **Branch:** `R-BR` (router-on-a-stick, NAT, GRE) → `SW-BR` access switch → staff and guest PCs

Full addressing: [docs/ip-plan.md](docs/ip-plan.md)

## Design decisions

| Decision | Why |
|---|---|
| Gateways on two distribution switches with HSRP | Users keep their gateway if one switch fails |
| HSRP active switch and STP root matched per VLAN | Traffic takes the direct path, and both switches do useful work |
| Single OSPF area | The network is small, so more areas would add complexity without a benefit |
| GRE between the sites | OSPF runs across it, so new subnets are learned without adding static routes |
| Guest rules applied where guest traffic enters | Unwanted traffic is dropped before it is routed |
| Unused VLAN as the native VLAN | No user traffic is untagged, which reduces the risk of VLAN hopping |
| Guest Wi-Fi port left out of port security | Many devices share that port, so a one-address limit would block real guests |

## Repository layout

| Path | Contents |
|---|---|
| `lab/` | Packet Tracer file, **with a short step to run after opening it** |
| `configs/` | Final running-config of each device (secrets removed) |
| `diagrams/` | Topology diagram |
| `docs/ip-plan.md` | VLANs, subnets, gateways, point-to-point links |
| `docs/build-checklist.md` | Build order, phase by phase |
| `docs/test-plan.md` | Every test, with expected and actual results |
| `docs/troubleshooting/` | Write-ups of faults found and fixed |
| `evidence/` | Key screenshots, with what each one proves |

## Testing

All tests and results are in [docs/test-plan.md](docs/test-plan.md). Highlights:

- HSRP failover: with DSW1 taken fully offline during a continuous ping, 6 pings were lost before DSW2 took over ([ping](evidence/10-failover-ping.png), [HSRP state](evidence/11-failover-dsw2-active.png))
- Guest VLAN can reach the internet but not the HQ server: confirmed, with the denies counted on the access list ([screenshot](evidence/09-access-list-matches.png))
- Branch PC reaches the HQ server over the GRE tunnel: confirmed by traceroute ([screenshot](evidence/05-branch-to-hq-via-tunnel.png))

## Troubleshooting write-ups

1. [EtherChannel suspended: allowed VLAN list did not match Po1](docs/troubleshooting/01-etherchannel-suspended.md)
2. [Finance PC cannot get an IP address: VLAN 30 missing from the ASW2 trunks](docs/troubleshooting/02-finance-vlan-missing-from-trunk.md)
3. [Branch cannot reach HQ: OSPF area mismatch on the GRE tunnel](docs/troubleshooting/03-ospf-area-mismatch-on-tunnel.md)
4. [Guest isolation lost after reopening the lab: ACL bindings not saved](docs/troubleshooting/04-guest-isolation-lost-after-reopening.md)

## Possible improvements

- **Encrypt the tunnel with IPsec.** GRE does not encrypt, so traffic between sites could be read on a real internet link.
- **Add a second internet link at HQ.** HQ survives losing a distribution switch, but R-HQ and its ISP link are still single points of failure.
- **Move admin logins to RADIUS.** Central accounts are easier to manage than the same local user on every device.
- **Add Dynamic ARP Inspection** on the user VLANs, to stop devices impersonating the gateway.
- **Automate config backups** with Python and Ansible. This is the focus of my next project.

## Tools

Cisco Packet Tracer 9.0.0
