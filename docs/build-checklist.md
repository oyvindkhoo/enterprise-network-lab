# Build order

The lab was built one layer at a time, with a test before moving on.

## Phase 1: Devices and cabling
- [x] Place devices: R-ISP, R-HQ, R-BR (2911), DSW1/DSW2 (3650 multilayer), ASW1/ASW2/SW-BR (2960), SRV, guest access point, PCs (at least 1 per VLAN)
- [x] Cable per the topology: each access switch to **both** DSW1 and DSW2; two links DSW1–DSW2 (for EtherChannel)
- [x] Hostnames and `no ip domain-lookup` on every device

## Phase 2: Layer 2
- [x] Create VLANs 10, 20, 30, 40, 50, 99, 999 on the HQ switches; 110, 140, 199 on SW-BR
- [x] Trunks: 802.1Q, native VLAN 999, allowed VLANs restricted to what is needed
- [x] LACP EtherChannel (Port-channel1) between DSW1 and DSW2, as a trunk
- [x] Rapid PVST+; root bridge = DSW1 for 10/30/50/99, DSW2 for 20/40
- [x] Access ports in the right VLANs; unused ports shut down and placed in VLAN 999
- ✅ Test: `show vlan brief`, `show interfaces trunk`, `show etherchannel summary`, `show spanning-tree`

## Phase 3: Inter-VLAN routing and HSRP (HQ)
- [x] `ip routing` on DSW1/DSW2; SVIs per the IP plan
- [x] HSRP version 2, one group per VLAN, priority and `preempt` per the plan
- [x] Routed /30 links DSW1–R-HQ and DSW2–R-HQ (`no switchport`)
- ✅ Test: `show standby brief`; PCs in different VLANs ping each other

## Phase 4: DHCP and DNS
- [x] DHCP pools on SRV for VLANs 10, 20, 30, 40 (gateway = HSRP VIP, DNS = 10.10.50.10)
- [x] `ip helper-address 10.10.50.10` on SVIs 10, 20, 30, 40
- [x] Branch: DHCP pools on R-BR for 110 and 140
- [x] A DNS record (e.g. `intranet.lab` → 10.10.50.10)
- ✅ Test: every PC gets an address; `ping intranet.lab` works from HQ

## Phase 5: OSPF, internet, NAT
- [x] OSPF area 0 on DSW1, DSW2, R-HQ; passive user-facing SVIs
- [x] R-ISP: interfaces + Loopback0 8.8.8.8/32 (no OSPF, no private routes)
- [x] R-HQ: default route to R-ISP, `default-information originate`, PAT overload for 10.10.0.0/16
- [x] Branch: R-BR subinterfaces (router-on-a-stick), default route, PAT for 10.20.0.0/16
- ✅ Test: `show ip ospf neighbor`, `show ip route`; PCs ping 8.8.8.8; `show ip nat translations`

## Phase 6: Site-to-site
- [x] GRE Tunnel0 R-HQ ↔ R-BR (172.16.0.0/30), OSPF over the tunnel
- ✅ Test: branch PC pings 10.10.50.10; `traceroute` goes via the tunnel

## Phase 7: Security
- [x] `enable secret` and `service password-encryption`; SSH v2 only on all company devices (local user, `transport input ssh`), VTY `access-class` allowing only VLAN 10 (ADMIN)
- [x] ACL: GUEST (10.10.40.0/24, 10.20.40.0/24) may reach the internet only, never 10.0.0.0/8
- [x] ACL: ENGINEERING cannot reach FINANCE
- [x] Port security (max 1, sticky, violation restrict), not on the shared guest Wi-Fi port; PortFast + BPDU guard on all access ports
- [x] DHCP snooping on access switches (uplinks trusted)
- [x] Central logging: NTP and Syslog on SRV, all company routers and switches send logs to 10.10.50.10
- ✅ Test: see test plan, security section
