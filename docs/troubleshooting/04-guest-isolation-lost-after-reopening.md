# Guest isolation lost after reopening the lab: ACL bindings not saved

**Devices:** DSW1, DSW2 (3650), interfaces Vlan20 and Vlan40, Packet Tracer 9.0.0

## Symptom

Every security test had passed, and all configs were saved. After closing and reopening the file, a guest device could reach the HQ server.

![Guest device reaches the HQ server](images/04-guest-reaches-server.png)

## Investigation

**1. Do the access lists still exist?** A review of the saved configs showed GUEST-IN and ENG-IN on both switches, with every rule in place.

**2. Are they applied?** The `ip access-group` lines were missing under Vlan20 and Vlan40 on both DSW1 and DSW2. An access list that is not applied to an interface filters nothing.

**3. Is it the same everywhere?** No. On R-BR, the guest access list on subinterface G0/1.140 was saved correctly. Only the VLAN interfaces on the multilayer switches were affected.

## Root cause

A Packet Tracer limitation. `ip access-group` works on a VLAN interface when it is entered, but it is never written to the running-config, so it is lost when the file is reopened. Other users report the same behaviour ([Cisco Community](https://community.cisco.com/t5/switching/packet-tracer-acls-remain-in-config-but-stop-working-after/td-p/5378161)).

## Fix

There is no known way to make Packet Tracer save these lines, so they are applied again on DSW1 and DSW2 each time the lab is opened:

```
interface vlan 40
 ip access-group GUEST-IN in
interface vlan 20
 ip access-group ENG-IN in
```

The steps are in [lab/README.md](../../lab/README.md), and the files in `configs/` include the lines.

## Verification

The guest device is blocked again.

![Guest device is blocked](images/04-guest-blocked-again.png)

## Lesson learned

A passing test only proves the running state. After saving, reload and test again, and check that a security rule is applied as well as defined.
