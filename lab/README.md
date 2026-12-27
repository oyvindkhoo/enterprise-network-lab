# Open the lab

1. Open `enterprise-network-lab.pkt` in Cisco Packet Tracer 9.0.0 or later and wait about a minute for the links to come up.
2. Paste this on **DSW1 and DSW2**. Packet Tracer does not save access lists applied to VLAN interfaces, so guest isolation is off until you do ([details](../docs/troubleshooting/04-guest-isolation-lost-after-reopening.md)).

```
enable
configure terminal
interface vlan 40
 ip access-group GUEST-IN in
interface vlan 20
 ip access-group ENG-IN in
end
```

**Lab login:** user `admin`, password `Cisco123!`, also used for `enable`. It is a throwaway password for this simulation only.

**Quick check:** from PC-STAFF, `ping intranet.lab` should reply. From GUEST-PHONE, `ping 8.8.8.8` should reply and `ping 10.10.50.10` should be blocked.
