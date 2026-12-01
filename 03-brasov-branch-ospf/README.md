# Phase 3 — Brașov branch: OSPF with two areas

Atlas opens a branch in Brașov, with its own site office. With three locations, typing routes by hand on every router stops being practical, so the routers now learn the routes themselves with OSPF. Bucharest is area 0 (the backbone); Brașov is area 10.

![Topology](screenshots/01-topology.png)

## Ticket

**Business need:** Bucharest needs to communicate with the new Brașov branch and its site office, and vice versa, so both sides stay up to date with documents and requests.

**Requirements**
- Brașov (branch and site office) can access the documents and plans in Bucharest, and Bucharest can reach Brașov.
- Routes are learned automatically: no static routes to maintain as the company grows.
- Each city keeps the full detail of its own network and only a summary of the other.

**Definition of done**
- BV-SITE-PC1 pings HQ-PC1 (`10.1.4.10`) and gets valid replies.
- BV-R1 sees both neighbours (BV-SITE-R1 and HQ-R1) in state FULL.

## Design

Addressing plan (all `/24`):
- Brașov site office LAN: `10.1.5.0` (BV-SITE-R1 `.1`, BV-SITE-PC1 `.10`), area 10
- BV-SITE-R1 – BV-R1 link: `10.1.1.0` (`.1` / `.2`), area 10
- Brașov branch LAN: `10.1.2.0` (BV-R1 `.1`, BV-PC1 `.10`), area 10
- Brașov – Bucharest serial link: `10.1.3.0` (BV-R1 `.1`, HQ-R1 `.2`), area 0
- Bucharest HQ LAN: `10.1.4.0` (HQ-R1 `.1`, HQ-PC1 `.10`), area 0

Roles:
- BV-R1 is the **ABR** (area border router): it has interfaces in both areas, keeps the full map of each, and passes each area only a summary of the other.
- Router IDs: BV-SITE-R1 `1.1.1.1`, BV-R1 `2.2.2.2`, HQ-R1 `3.3.3.3`.
- Rule: both ends of a link must be in the same area, or they never become neighbours.

## Key configuration

```
! BV-R1 — the ABR: two networks in area 10, one in area 0
router ospf 1
 router-id 2.2.2.2
 network 10.1.1.0 0.0.0.255 area 10
 network 10.1.2.0 0.0.0.255 area 10
 network 10.1.3.0 0.0.0.255 area 0
```

Each `network` line does two things: it turns on OSPF on the router's interfaces in that network, and it advertises that network to the other routers. The wildcard `0.0.0.255` means "the first three parts must match, the last can be anything". No router has a single static route.

Full configs: [`configs/BV-SITE-R1.cfg`](configs/BV-SITE-R1.cfg), [`configs/BV-R1.cfg`](configs/BV-R1.cfg), [`configs/HQ-R1.cfg`](configs/HQ-R1.cfg)

## Verification

BV-SITE-PC1 reaches HQ (TTL 125: three routers on the way):

![Ping from the Brașov site office to HQ](screenshots/02-ping-bv-site-pc1-to-hq-pc1.png)

BV-R1 has both neighbours in state FULL:

![OSPF neighbours](screenshots/03-bv-r1-show-ip-ospf-neighbor.png)

## Reading the routing table

![BV-SITE-R1 routing table](screenshots/04-bv-site-r1-show-ip-route.png)

On BV-SITE-R1 (area 10):
- `C` (connected): `10.1.1.0` and `10.1.5.0`, the networks it has an interface on.
- `O` (OSPF, same area): `10.1.2.0`, the Brașov branch LAN.
- `O IA` (OSPF, inter area): `10.1.3.0` and `10.1.4.0`, learned from Bucharest through the ABR.

In `[110/66]`, 110 is how much the router trusts the source (static route 1, OSPF 110, RIP 120; the lower number wins when two sources disagree). 66 is the OSPF cost, added up link by link: FastEthernet costs 1, the slow serial link 64. To `10.1.2.0`: 1 + 1 = 2. To `10.1.3.0`: 1 + 64 = 65. To `10.1.4.0`: 1 + 64 + 1 = 66. Given several paths, OSPF picks the lowest total.

BV-R1's link-state database shows both areas, and every summary is advertised by `2.2.2.2`, the ABR:

![OSPF database on BV-R1](screenshots/05-bv-r1-show-ip-ospf-database.png)

## Break it: one link, two areas

- **Fault:** on BV-R1, moved the serial link to the wrong area (`network 10.1.3.0 0.0.0.255 area 10`), while HQ-R1 keeps it in area 0.
- **Prediction:** the neighbour HQ-R1 disappears, and the ping from BV-SITE-PC1 to HQ fails with "Destination host unreachable".
- **Result:** both correct.

![HQ-R1 missing from the neighbour list](screenshots/06-break-area-mismatch-neighbor.png)

![Ping fails: Destination host unreachable from 10.1.5.1](screenshots/07-break-area-mismatch-ping.png)

The router names the problem itself: `mismatch area ID`.

![OSPF log on BV-R1: mismatch area ID](screenshots/08-break-area-mismatch-log.png)

- **Why:** the cable and the addresses were fine. In every OSPF hello, a router also states its area. On the same link, BV-R1 said "area 10" and HQ-R1 said "area 0", so they refused to become neighbours. No neighbours means no map exchange, so every route to Bucharest vanished.
- **Who reported it:** `10.1.5.1`, the very first router (BV-SITE-R1). It had lost its `O IA` routes to Bucharest and said so immediately: "unreachable" names the router missing the route, the same rule as in Phase 1.
- **Diagnosis:** `show ip ospf neighbor` on BV-R1 (HQ-R1 missing), the `mismatch area ID` log, and `show ip protocols` (the area next to `10.1.3.0`).
- **Fix:** moved `10.1.3.0` back to area 0 on BV-R1. The neighbours returned to FULL, but the Brașov site office still had no routes to Bucharest: the ABR wasn't re-sending its summaries into area 10. Resetting OSPF on the ABR (`clear ip ospf process` on BV-R1) brought them back.
- **Lesson:** fixing the config is not the same as fixing the network. After a repair, check that the routes are back (`show ip route`), not just the neighbours.

## Decision record

- **Context:** three routers in two cities, with a third location already in place (the Brașov site office).
- **Options:** everything in a single area 0, or separate areas for Bucharest (area 0) and Brașov (area 10).
- **Choice:** two areas.
- **Why:** the two cities have different projects and probably different managers. Each needs the full detail of its own network and only a summary of the other. Technically, a change in Brașov (a link going down) no longer makes the Bucharest routers recalculate their map.
- **Trade-offs:** with only three routers, one area would work just as well; the split is preparation for growth. It also adds a new way to fail: configure an area wrong and the connection drops with no obvious cause (see Break it).
- **Revisit when:** Atlas opens an office in a third city. That city becomes its own area, connected to area 0.
