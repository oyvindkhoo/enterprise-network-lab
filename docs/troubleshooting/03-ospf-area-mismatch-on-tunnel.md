# Branch cannot reach HQ: OSPF area mismatch on the GRE tunnel

**Devices:** R-BR and R-HQ, Tunnel0 (172.16.0.0/30)

## Symptom

The branch office could reach the internet but nothing at HQ.

![PC-STAFF cannot reach the HQ server](images/03-symptom-ping.png)

The failed ping held a clue. The "Destination host unreachable" replies came from 198.51.100.1, the ISP router, so traffic for HQ was being sent to the internet instead of into the tunnel.

## Investigation

**1. Is the tunnel up?** R-BR could ping the HQ end of the tunnel, so GRE and the WAN links were working.

**2. Does R-BR know the way to HQ?** The routing table had no OSPF routes. Without them, traffic for 10.10.x.x followed the default route to the ISP, which matched the clue above.

![No OSPF routes on R-BR](images/03-routes-missing.png)

**3. Is OSPF working?** `show ip ospf neighbor` on R-BR returned nothing.

**4. Do both ends agree?** `show ip protocols` showed the tunnel network in area 1 on R-BR and area 0 on R-HQ.

![R-BR: tunnel in area 1](images/03-rbr-area.png)
![R-HQ: tunnel in area 0](images/03-rhq-area.png)

## Root cause

The two ends of the tunnel were in different OSPF areas. OSPF routers only become neighbours when both ends of the link are in the same area, so no routes were exchanged even though the tunnel was up.

## Fix

On R-BR:

```
router ospf 1
 no network 172.16.0.0 0.0.0.3 area 1
 network 172.16.0.0 0.0.0.3 area 0
```

## Verification

R-HQ (3.3.3.3) is a FULL neighbour over Tunnel0 again, and the branch reaches the intranet by name.

![Neighbour is FULL](images/03-after-neighbor.png)
![intranet.lab replies from the branch](images/03-after-ping.png)

## Lesson learned

A tunnel that answers pings can still carry no routes. When a site has internet but no access to HQ, I check the routing table and the OSPF neighbour before the tunnel, then compare the area on both ends.
