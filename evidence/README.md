# Evidence

| Screenshot | What it shows |
|---|---|
| [01](01-hsrp-active-standby.png) | DSW1 is the active gateway for VLANs 10, 30, 50 and 99, and standby for 20 and 40 |
| [02](02-dhcp-from-central-server.png) | A PC gets its address from the central DHCP server through the relay |
| [03](03-nat-translations.png) | Private HQ addresses translated to one public address |
| [04](04-ospf-neighbors.png) | R-HQ is a full OSPF neighbour with both distribution switches and the branch router |
| [05](05-branch-to-hq-via-tunnel.png) | Traceroute from the branch to the HQ server, through the GRE tunnel |
| [06](06-ssh-through-tunnel.png) | The branch switch managed from the HQ Admin VLAN over SSH |
| [07](07-ssh-blocked-outside-admin.png) | SSH refused from a PC outside the Admin VLAN |
| [08](08-guest-blocked-from-hq.png) | A guest device cannot reach the HQ server |
| [09](09-access-list-matches.png) | The access lists on DSW2 counting the blocked packets |
| [10](10-failover-ping.png) | DSW1 taken offline during a continuous ping: 6 pings lost, then traffic resumes through DSW2 |
| [11](11-failover-dsw2-active.png) | DSW2 active for all six VLANs while DSW1 is offline |
| [12](12-port-security-violation.png) | Port security blocking an unknown device, with 8 violations counted |

All results are in the [test plan](../docs/test-plan.md).
