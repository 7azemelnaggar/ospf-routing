# Tests and Convergence

Captured results are in `results/show-commands.txt`, `results/ping-tests.txt` and `results/link-failure-tests.txt`, and they match the expected costs below exactly.
Run router commands from the router's **Auxiliary console** (right-click → Auxiliary console), not the main console.

All costs below use FRR's default: reference bandwidth 100,000 Mbit/s ÷ 10,000 Mbit/s interface = **cost 10 per interface**.

---

## 1. Required commands (requirement 4)

The assignment's list is Cisco IOS syntax. These routers run FRR, so this is what to run on each router. Open a router console and type `vtysh` first.

| Required (Cisco)              | Run on FRR                                   | What to point out |
|-------------------------------|----------------------------------------------|-------------------|
| `show ip ospf neighbor`       | `show ip ospf neighbor`                      | Every neighbor is `Full/-` (point-to-point, no DR/BDR). |
| `show ip route ospf`          | `show ip route ospf`                         | All 9 LANs and 9 loopbacks appear, each with `[110/cost]`. |
| `show ip ospf interface brief`| `show ip ospf interface` (FRR has no `brief`) | Area, cost 10, network type POINTOPOINT, passive on the LAN interface. |
| `show ip protocols`           | `show ip ospf` + `show running-config`       | Router ID, "This router is an ABR" (R1, R7), areas attached, `network ... area ...` statements. |
| `show ip ospf database`       | `show ip ospf database`                      | Router LSAs (type 1) and Summary LSAs (type 3) per area; no Network LSAs (type 2) now that the links are point-to-point. |
| `ping`                        | From the VPCS PCs: `ping 192.168.X.10`       | Every LAN can reach every other LAN. |

If asked: "FRR is open-source routing software, and its `vtysh` shell is modelled on Cisco IOS. Only `interface brief` and `show ip protocols` are different, so I used the equivalent commands above."

### Reachability test (full mesh)
From **PC1**, ping 192.168.2.10 through 192.168.9.10, plus a loopback (e.g. `ping 9.9.9.9`).
From **PC9**, ping 192.168.1.10 through 192.168.8.10.
Optional: from PC5 (area 0), ping one host in each other area.

---

## 2. Link-failure tests (requirement 2: "fault recovery")

For each test:
1. Show the route **before**: `show ip route <LAN>` on the affected router.
2. Start a continuous ping between two PCs: `ping <ip> -t` (stop with Ctrl+C).
3. Break the link. Either:
   - **Admin shutdown** in vtysh: `configure terminal` → `interface ethX` → `shutdown`. The interface goes down, so OSPF reacts immediately.
   - **Cable cut** in GNS3: right-click the link → *Suspend*. The interface stays up, so OSPF only notices after the **Dead interval (40 s)**. A few pings will time out, which is a good way to show the Dead timer.
4. Show `show ip ospf neighbor` (the neighbor has gone) and `show ip route <LAN>` (new next hop, higher cost).
5. Restore the link (`no shutdown` or *Resume*) and show that the original route comes back.

### Test A – inside area 1 (R1–R2 link)
- Router to check: **R2**, route to `192.168.1.0/24`. Ping PC2 → PC1.
- Break: R2 `eth0`.
- **Before:** via 10.1.0.1 (R1), eth0. Cost 10 (R2→R1) + 10 (LAN1) = **20**.
- **After:** via 10.1.0.10 (R3), eth2. Cost 10 + 10 + 10 = **30**.

### Test B – inside the backbone, area 0 (R4–R5 link)
- Router to check: **R5**, route to `192.168.4.0/24`. Ping PC5 → PC4.
- Break: R5 `eth0`.
- **Before:** via 10.0.0.9 (R4), eth0. Cost **20**.
- **After:** via 10.0.0.18 (R6), eth2. Cost 10 + 10 + 10 = **30**.

### Test C – ABR uplink (R1–R4 link): no alternative path
- Router to check: **R1**, route to `192.168.4.0/24`. Ping PC1 → PC4.
- Break: R1 `eth0`.
- **Before:** via 10.0.0.1 (R4), eth0. Cost **20**.
- **After:** **no route**. R1–R4 is the only link between area 1 and the backbone, so area 1 is cut off from the other areas and the ping fails.
- Inside area 1 everything still works: PC2 → PC3 gets its replies.
- **Restored:** the route via R4 returns with cost 20, and the ping works again.
- The lesson: OSPF can only choose an alternative path if one physically exists. The same applies to R4–R7 and area 2.

---

## 3. Q5 – "In case of link failure, how does OSPF choose the alternative path?"

**Short answer:** OSPF is a link-state protocol. Every router in an area keeps an identical copy of the area's map, the Link-State Database (LSDB). When a link fails:
1. The routers next to the failure notice it.
2. They flood updated LSAs.
3. Every router reruns Dijkstra's SPF (shortest path first) algorithm on the updated map.
4. The path with the **lowest total cost** to the destination becomes the new route.

The alternative path is not stored in advance (OSPF has no backup route like EIGRP's feasible successor). It is recalculated from the LSDB.

**Step by step:**

1. **Detection.**
   - If the interface goes down (shutdown or a cable unplugged on a real router), OSPF removes the neighbor immediately.
   - If the interface stays up but the neighbor goes silent (a suspended link in GNS3, or the far router crashes), no Hellos arrive. The neighbor is declared down when the **Dead interval** expires: 40 s by default, which is 4 × the 10 s Hello interval.
2. **Flooding.** Each router attached to the failed link creates a new **Router LSA (type 1)**, without that link and with a higher sequence number. It floods this LSA to all its neighbors in the area, and every router updates its LSDB.
3. **SPF recalculation.** Each router runs **Dijkstra's SPF algorithm** on the updated LSDB, with itself as the root. The SPF throttle timers decide how soon it runs (`show ip ospf`: initial delay 0 ms, hold time 50 ms).
4. **Path selection by cost.**
   - Cost of one interface = reference bandwidth ÷ interface bandwidth, which is 10 here.
   - Cost of a path = sum of the outgoing interface costs along it.
   - The router installs the path with the lowest total cost.
   - If two paths have the same cost, it installs both (ECMP load balancing). You can see this in the original outputs: R1 reaches 10.1.0.8/30 through both R2 and R3.
5. **Across areas.** When the change affects routes in another area, the ABR (R1 or R7) sends updated **Summary LSAs (type 3)** into the other areas. Routers there only update the inter-area cost; they don't need to rerun the full SPF for the other area's map.
6. **Recovery.** When the link comes back, the neighbors form the adjacency again (Init → 2-Way → ExStart → Exchange → Loading → Full). New LSAs are flooded, SPF runs again, and the lower-cost original path is installed again.

**Example from this project (Test A):** before the failure, R2 reached 192.168.1.0/24 directly through R1 at cost 20. After R2–R1 failed, SPF found the next-best path R2 → R3 → R1 at cost 30 and installed it within seconds. When the link was restored, the cost-20 path came back.

**Why the triangles matter:** every area is a triangle, so any single link failure inside an area still leaves a second path. The two links that join the ABRs to the backbone (R1–R4 and R4–R7) have no second path: if one fails, its area is cut off until the link returns (Test C).

---

## 4. Likely discussion questions – quick answers

- **Why use loopbacks for the router ID?** A loopback never goes down, so the router ID stays stable. Priority order: `router-id` command → highest loopback IP → highest active interface IP.
- **What is an ABR?** A router with interfaces in area 0 and in at least one other area (here R1 and R7). It summarises routes between areas with type 3 LSAs.
- **Why must every area connect to area 0?** Traffic between areas must pass through the backbone. This prevents routing loops between areas.
- **Why passive LANs?** No OSPF routers live on the PC LANs, so sending Hellos there is wasted traffic and a security risk. The LAN subnet is still advertised.
- **Why point-to-point on /30 links?** Only two routers share each link, so a DR/BDR election is pointless. It also makes adjacencies form faster and removes type 2 LSAs.
- **Administrative distance of OSPF?** 110. That is the first number in `[110/20]`; the second number is the metric (cost).
- **Neighbor states?** Down → Init → 2-Way → ExStart → Exchange → Loading → Full.
- **What must match for two routers to become neighbors?** Area ID, Hello/Dead timers, subnet and mask, authentication, stub flag, and MTU.
