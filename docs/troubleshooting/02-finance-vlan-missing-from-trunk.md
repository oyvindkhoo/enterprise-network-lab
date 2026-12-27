# Finance PC cannot get an IP address: VLAN 30 missing from the ASW2 trunks

**Devices:** PC-FIN, ASW2 (2960), uplinks G0/1 and G0/2

## Symptom

PC-FIN (VLAN 30) lost access to the network. Requesting a new address failed with "DHCP request failed".

![DHCP request failed on PC-FIN](images/02-symptom-dhcp.png)

## Investigation

**1. Is the PC's port in the right VLAN?** `show vlan brief` on ASW2 showed Fa0/1 in VLAN 30 and the VLAN active, so the access port was not the problem.

![Fa0/1 is in VLAN 30](images/02-vlan-brief.png)

**2. Can VLAN 30 leave the switch?** `show interfaces trunk` on ASW2 showed both uplinks trunking with the correct native VLAN, but the allowed list was 10, 20, 40, 50 and 99. VLAN 30 was missing.

![VLAN 30 is not in the allowed list](images/02-trunk-before.png)

## Root cause

VLAN 30 was not in the allowed VLAN list on either ASW2 uplink. DHCP requests from PC-FIN reached ASW2 but could not cross the trunk to the distribution switches, where the gateway and the DHCP relay are.

## Fix

```
interface range g0/1-2
 switchport trunk allowed vlan add 30
```

The `add` keyword matters. Without it, the command replaces the whole list with VLAN 30 and cuts off every other VLAN on the switch.

## Verification

VLAN 30 is allowed on both uplinks again, and spanning tree is forwarding it on G0/1.

![VLAN 30 is allowed and forwarding](images/02-trunk-after.png)

PC-FIN received 10.10.30.101 from the DHCP server and reached `intranet.lab` with no loss.

![PC-FIN has a VLAN 30 address](images/02-after-dhcp.png)
![intranet.lab replies](images/02-after-ping.png)

## Lesson learned

`show vlan brief` showed the PC's port was active and in VLAN 30, so the port was fine. The traffic had to be getting stuck further along, and the next hop was the trunk, where VLAN 30 was missing. When only one VLAN is down, I check the access port first, then the allowed VLAN list on every trunk towards the gateway.
