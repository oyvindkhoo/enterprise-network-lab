# EtherChannel suspended: allowed VLAN list did not match Po1

**Devices:** DSW1, DSW2 (3650), links G1/0/2 and G1/0/3, LACP Port-channel1

## Symptom

After configuring the LACP bundle between the two distribution switches, Port-channel1 stayed down. `show etherchannel summary` on DSW1 showed `Po1(SD)` with both member ports suspended `(s)`.

![Po1 down, both ports suspended](images/01-before-summary.png)

The rest of Layer 2 was healthy: the access switch trunks were up, and DSW1 and DSW2 were the root bridges for their planned VLANs. That narrowed the fault to the bundle itself.

## Investigation

The console log gave the reason:

![CANNOT_BUNDLE2: vlan mask is different](images/01-error-message.png)

"VLAN mask" is the list of VLANs allowed on the trunk. The switch was saying that the member ports and Po1 allowed different VLANs.

## Root cause

The order of configuration. The physical ports were restricted to VLANs 10, 20, 30, 40, 50 and 99 first. The `channel-group 1 mode active` command then created Po1 automatically with the default list, which allows all VLANs. The lists did not match, so both ports were suspended.

Setting the correct list on Po1 afterwards did not bring the ports back in this lab (Packet Tracer 9.0).

## Fix

Removed the bundle, configured Po1 first, then added member ports with identical settings. Applied to both DSW1 and DSW2:

```
interface range g1/0/2-3
 shutdown
 no channel-group 1
exit
no interface port-channel 1
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,99
exit
interface range g1/0/2-3
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,99
 channel-group 1 mode active
exit
```

Then `no shutdown` on both ports, once both switches were done.

## Verification

Po1 is up `(SU)` and both ports are bundled `(P)` on both switches.

![DSW1 after the fix](images/01-after-dsw1.png)

## Lesson learned

Configure the port-channel interface first, then add member ports with matching settings. When a bundle is suspended, read the `%EC-5-CANNOT_BUNDLE2` message first, because it names the setting that differs.
