# Study Guide: Multi-Area OSPF Project

Sections 1–5 explain the project, 6–8 go through the configuration, outputs and failure tests, and section 9 answers common questions.

## 1. The project in one minute

We built a network of **9 routers**, each with its own LAN and one PC, inside the GNS3 simulator. The routers are split into **3 OSPF areas**. Nobody types routes by hand: the routers run **OSPF**, tell each other which networks they have, and each one calculates the shortest path to every network. If a cable fails, they find another path on their own.

The project proves three things:
1. Every LAN can reach every other LAN, even across areas.
2. Routers choose paths by lowest **cost**.
3. When a link fails, traffic moves to a backup path.

## 2. The tools

| Tool | What it does |
|---|---|
| **GNS3** | The simulator: draws the topology and connects the devices |
| **GNS3 VM** | The virtual machine where the devices actually run |
| **FRRouting (FRR) 8.4** | Open-source routing software. Each router is a Docker container running it |
| **vtysh** | FRR's command line, very similar to Cisco IOS |
| **VPCS** | Tiny simulated PCs: they have an IP address and can ping and trace |
| **Ethernet switch** | GNS3's built-in switch, connects the router to its PC |

Inside each router, two programs matter. **ospfd** speaks OSPF and calculates routes. **zebra** manages the interfaces and puts the chosen routes into the Linux kernel, which forwards the packets.

## 3. The topology

```
            10.0.0.0/30                       10.0.0.4/30
       R1 ------------------- R4 ------------------------------ R7
      /  \                   /  \                              /  \
10.1.0.0  10.1.0.4    10.0.0.8  10.0.0.12              10.2.0.0  10.2.0.4
    /      \               /      \                          /      \
   R2 ---- R3             R5 ---- R6                        R8 ---- R9
    10.1.0.8               10.0.0.16                         10.2.0.8

     AREA 1                  AREA 0 (backbone)                 AREA 2
```

- **Area 1:** triangle R1–R2–R3.
- **Area 0:** triangle R4–R5–R6. The links R1–R4 and R4–R7 are also in area 0.
- **Area 2:** triangle R7–R8–R9.
- **R1 and R7 are ABRs** (Area Border Routers): they have interfaces in area 0 *and* in another area.

Router Rn connects to switch SWn, which connects to PCn. Total: 11 router-to-router links, 9 LANs, 9 PCs.

**Why triangles?** Inside its area, each router has two ways to reach the others, so one broken triangle link never isolates it.

**The weak point:** R1–R4 is the only connection between area 1 and the backbone, and R4–R7 is the only one for area 2. If one of them breaks, that area is cut off from the others (test C in section 8). The brief asks only for the triangles, so this is an accepted limit of the design.

## 4. The IP addresses

| Type | Range | Rule to remember |
|---|---|---|
| LANs | 192.168.**n**.0/24 | Router n is `.1`, PC n is `.10` |
| Loopbacks | **n.n.n.n**/32 | Also used as the OSPF router ID |
| WAN links, area 0 | 10.**0**.0.x/30 | Second number = area number |
| WAN links, area 1 | 10.**1**.0.x/30 | |
| WAN links, area 2 | 10.**2**.0.x/30 | |

**Why /30?** It has 4 addresses: network, two usable, broadcast. A router-to-router link needs exactly two, so nothing is wasted. Example: 10.0.0.0/30 → R4 is .1, R1 is .2, broadcast is .3. The next subnet starts at .4.

**Why /32 on loopbacks?** It means a single address. A loopback is a virtual interface with no cable.

## 5. How OSPF works here

### From power-on to a working route
1. **Hello.** Each router sends Hello packets every 10 s to multicast address 224.0.0.5 on its WAN links.
2. **Neighbors.** Two routers that agree on area ID and timers become neighbors.
3. **Database exchange.** They swap their link information until both have the same copy. The state becomes **Full**.
4. **Flooding.** Each router describes its own links in an **LSA** (Link-State Advertisement), which is passed to every router in the area. The collection is the **LSDB**: a map of the area.
5. **SPF.** Each router runs **Dijkstra's shortest-path algorithm** on the map, with itself as the starting point.
6. **Routing table.** The cheapest path to each network is installed.

State order: Down → Init → 2-Way → ExStart → Exchange → Loading → **Full**.

### Cost
`cost of an interface = reference bandwidth ÷ interface bandwidth = 100,000 ÷ 10,000 Mbit/s = 10`

Every interface here costs **10**. A path's cost is the sum of the **outgoing** interfaces, including the final LAN interface.

| From R1 to | Path | Cost |
|---|---|---|
| LAN2 | R1→R2→LAN | 10+10 = **20** |
| LAN9 | R1→R4→R7→R9→LAN | 10+10+10+10 = **40** |

Loopbacks are advertised with cost 0, so R1 reaches 2.2.2.2 at cost 10.

**Equal costs:** if two paths tie, OSPF uses both. This is **ECMP** (Equal-Cost Multi-Path). R1 reaches 10.1.0.8/30 (the R2–R3 link) through R2 and through R3, both at cost 20.

### Why areas, and what an ABR does
In one big area, every router stores the full map and recalculates after every change. With areas, a router knows only its own area in detail. The ABR tells each area *which networks exist elsewhere and at what cost*, not how they are connected.

- **Type 1 LSA (Router LSA):** "here are my links". Stays inside its area.
- **Type 3 LSA (Summary LSA):** "I can reach this network, at this cost". Created by the ABR for other areas.
- **Type 2 LSA (Network LSA):** created by a DR. We have **none**, because all router links are point-to-point.

Traffic between areas 1 and 2 must cross area 0. This rule prevents loops between areas.

Our databases contain:

| Area | Type 1 | Type 2 | Type 3 |
|---|---|---|---|
| Area 0 | 5 (R1, R4, R5, R6, R7) | 0 | 16 |
| Area 1 | 3 (R1, R2, R3) | 0 | 21 |
| Area 2 | 3 (R7, R8, R9) | 0 | 21 |

Area 0 has 5 because the ABRs belong to it too.

### Following one packet: PC1 → PC9
1. 192.168.9.10 is not in PC1's subnet, so PC1 sends the packet to its gateway, 192.168.1.1 (R1).
2. R1's table says: 192.168.9.0/24 via 10.0.0.1 (R4), cost 40.
3. R4 forwards to R7 (10.0.0.6), and R7 forwards to R9 (10.2.0.6). R9 delivers it to PC9.

The source and destination IP stay the same all the way. The MAC addresses change at every hop, and TTL drops by 1 at every router. Replies start at TTL 64 and arrive with **60**, which means 4 routers.

The trace shows the same path: `192.168.1.1 → 10.0.0.1 → 10.0.0.6 → 10.2.0.6 → 192.168.9.10`.

## 6. The configuration, line by line (R1)

```
interface lo
 ip address 1.1.1.1/32                 <- loopback, matches the router ID
interface eth0
 ip address 10.0.0.2/30                <- WAN link to R4
 ip ospf network point-to-point        <- only 2 routers here, skip the DR election
interface eth3
 ip address 192.168.1.1/24             <- LAN1, PC1's gateway
 ip ospf passive                       <- advertise this LAN but send no Hellos into it
router ospf
 ospf router-id 1.1.1.1                <- this router's unique name in OSPF
 network 10.0.0.0/30 area 0            <- run OSPF on the matching interface, in area 0
 network 10.1.0.0/30 area 1            <- another interface in area 1: R1 becomes an ABR
 network 192.168.1.0/24 area 1
```

- `network X area Y` does **not** mean "advertise X". It means "turn on OSPF on interfaces whose address is inside X, and put them in area Y". The interface's subnet is then advertised.
- There is no "make me an ABR" command. R1 is one because its interfaces are in area 0 and area 1.
- On Cisco it would be `router ospf 1` and `network 10.0.0.0 0.0.0.3 area 0` (wildcard mask instead of /30).

The other routers follow the same pattern. Full versions: `configs/routers/`.

## 7. Reading the required outputs

All of these are captured in `results/show-commands.txt`. On FRR, two Cisco commands have substitutes.

| Required command | What to run here | What to say about it |
|---|---|---|
| `show ip ospf neighbor` | same | Everyone is `Full/-`. The dash means no DR/BDR. Dead Time counts down from 40 s and resets with each Hello |
| `show ip route ospf` | same | All 9 LANs, 9 loopbacks and 11 WAN links are there |
| `show ip ospf interface brief` | `show interface brief` + `show ip ospf interface` | Area, cost 10, point-to-point, Hello 10 / Dead 40 |
| `show ip protocols` | `show ip ospf` + `show running-config ospfd` | Router ID, "This router is an ABR" on R1 and R7, distance 110 |
| `show ip ospf database` | same | Type 1 and Type 3 LSAs, no Type 2 |
| `ping` | from the PCs | Every ping got its replies |

How to read a route:
```
O>* 192.168.9.0/24 [110/40] via 10.0.0.1, eth0
```
`O` = learned by OSPF · `>` = selected · `*` = installed for forwarding · `110` = administrative distance · `40` = cost · `via` = next router · `eth0` = exit interface.

FRR marks every OSPF route `O`. Cisco would show `O IA` for routes from another area.

**What the ping tests cover:** PC1 and PC9 pinged every other LAN, and PC5 pinged the LANs in the other areas. All 22 tests succeeded. The project report also records a later full test from every router and every PC, with no failures.

## 8. Link failure (question 5 of the brief)

**Short answer to memorise:**
> OSPF does not keep a ready backup route. Every router has the full map of its area. When a link fails, the routers next to it flood an updated LSA, every router removes that link from its map, runs Dijkstra again, and installs the path with the lowest total cost.

| Test | Broken link | Route checked | Before | After |
|---|---|---|---|---|
| A, area 1 | R1–R2 | R2 → LAN1 | via R1, cost 20 | via R3, cost 30 |
| B, area 0 | R4–R5 | R5 → LAN4 | via R4, cost 20 | via R6, cost 30 |
| C, ABR uplink | R1–R4 | R1 → LAN4 | via R4, cost 20 | **no route**: area 1 is cut off |

All three returned to the original path after the link was restored. In tests A and B, **0 of 20 pings were lost**, and during the failure the TTL dropped from 62 to 61: proof that the traffic passed through one more router.

In test C the pings to LAN4 failed until the link came back, while PC2 could still ping PC3 inside area 1. OSPF can only choose an alternative path if one physically exists.

**How is a failure noticed?**
- **Interface goes down** (`shutdown`): immediately. This is what our tests did.
- **Neighbor goes silent** but the interface stays up (a suspended link in GNS3): only after the **Dead interval, 40 s**. Pings would be lost meanwhile.

So don't claim "OSPF never loses packets". Say: "we used shutdown, so detection was immediate and no ping was lost; with a silent failure it could take up to 40 seconds."

**Tricky question: we shut only R2's side. Why didn't R1 keep sending to the dead link for 40 s?** Dijkstra uses a link only if *both* routers report it. R2's new LSA reached R1 through R3 and no longer listed the link, so R1 stopped using it too.

### What the design does not protect against
- **R1–R4 link fails:** area 1 is cut off from the other areas.
- **R4–R7 link fails:** area 2 is cut off from the other areas.
- **R1 dies:** area 1 loses the rest of the network, because R1 is its only ABR. R2 and R3 can still talk to each other.
- **R7 dies:** the same for area 2.
- **R4 dies:** area 1, area 2 and the pair R5–R6 are all cut off from each other.
- A LAN's own cable or switch fails: that LAN is down.

Our protection covers any single link **inside a triangle**. It does not cover the two links that join R1 and R7 to R4, or the failure of a router such as R1, R4 or R7. To improve it, give each ABR a second backbone link (e.g. R1–R5 and R7–R6) and add a second ABR per area.

## 9. Likely questions

**Basics**
- **Why OSPF and not static routes?** Nine routers with 29 networks is a lot to type, and static routes don't adapt to failures.
- **OSPF vs RIP?** RIP counts hops (maximum 15), is slower to converge, and only knows what neighbors tell it. OSPF uses bandwidth-based cost and has a full map.
- **What carries OSPF?** It runs directly on IP, protocol number **89**. Not TCP or UDP.
- **OSPFv2 or v3?** v2 is for IPv4 (ours). v3 was designed for IPv6.
- **Administrative distance vs cost?** Distance (110) compares different routing *protocols*. Cost compares paths *inside* OSPF.
- **Five OSPF packet types?** Hello, Database Description, Link-State Request, Link-State Update, Link-State Acknowledgment.

**Design**
- **Why loopbacks for the router ID?** A loopback never goes down with a cable, so the ID is stable. We also set it with `ospf router-id` so it is certain and matches the loopback.
- **How is the router ID chosen normally?** `router-id` command → highest loopback IP → highest active interface IP.
- **What if two routers have the same ID?** Their LSAs conflict, and routing becomes unreliable.
- **Why passive LANs?** There is only a PC there. Hellos would be useless, and someone could connect a fake router.
- **What are DR and BDR?** On a shared network with many routers, one Designated Router collects and shares the updates, with one backup. With only two routers on a link there is no need.
- **The LAN interface says `State DR`. Why?** It is still a broadcast-type network, and the router is alone there, so it elects itself. It has no neighbors, so no Type 2 LSA is created.
- **Why does area 0 have 5 routers?** Its triangle is R4–R5–R6. R1 and R7 join it because ABRs must touch the backbone.
- **Single-area vs multi-area?** Inside one area, routers use Type 1 LSAs (R2 → LAN3). Between areas, they use Type 3 LSAs from the ABR (R2 → LAN9).
- **Does the ABR merge routes into one?** Not here. "Summary LSA" is just the name: each network is still advertised separately. Merging needs an `area X range` command.

**Failure and paths**
- **What if two paths have equal cost?** Both are used (ECMP).
- **How could you force another path?** Change the cost: `ip ospf cost 50` on an interface.
- **How could detection be faster?** Lower the Hello/Dead timers, or use BFD.
- **What must match for two routers to become neighbors?** Area ID, Hello and Dead timers, authentication, area type; MTU must match to reach Full. Router IDs must be different.

**Tools**
- **Why FRR and not Cisco?** It is free and needs no licensed image, it is light enough for 9 routers, and it follows the same OSPF standard (RFC 2328).
- **What would you improve?** A second backbone link for each ABR, OSPF authentication, a second ABR per area, stub areas, and route summarisation.

## 10. Running the live demo

1. Open the project in GNS3 and press **Start all**. Wait 1–2 minutes.
2. **Right-click a router → Auxiliary console.** Never press Ctrl+C in the main console (double-click): it stops the router.
3. Type `vtysh`, then the show commands.
4. Check `show ip ospf neighbor`: R1 should have 3 neighbors, all `Full`.

To break and restore a link, on R2:
```
configure terminal
interface eth0
shutdown
end
show ip route 192.168.1.0/24
configure terminal
interface eth0
no shutdown
end
```
Do **not** run `write memory` while a link is shut down, or it may stay down after a restart.

**If something fails during the discussion:** `results/show-commands.txt`, `results/ping-tests.txt` and `results/link-failure-tests.txt` hold the saved results.
