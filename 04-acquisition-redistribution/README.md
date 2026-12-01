# Phase 4 — Acquiring Delta Instal: RIP and OSPF redistribution

Atlas buys the subcontractor Delta Instal. Delta's network is old and speaks only RIP; Atlas speaks OSPF. Instead of rebuilding Delta's network on day one, a border router translates between the two.

![Topology](screenshots/01-topology.png)

## Ticket

**Business need:** HQ and the newly acquired Delta Instal must be able to communicate freely: HQ needs Delta's information, and Delta needs HQ's.

**Requirements**
- Delta's network keeps running RIP; nothing on Delta's side has to be rebuilt.
- Every Delta network is reachable from HQ, and every HQ network from Delta.
- One router at the border speaks both protocols and translates the routes between them.

**Definition of done**
- DI-PC1 pings HQ-PC2 (`10.0.2.10`) and HQ-PC1 (`10.0.1.10`), and gets replies.
- DI-R1 has routes to the HQ networks, and HQ-R1 has routes to the Delta networks.

## Design

Each side gets its own address block, so the source of every route is obvious at a glance: `172.16` is Delta (RIP), `10.0` is Atlas (OSPF). Inside each block, the LANs get lots of 32 (`/27`, room to grow) and the links between routers lots of 4 (`/30`), the same method as Phase 2.

Delta Instal (RIP v2):
- Delta LAN: `172.16.1.0/27` (DI-R1 `.1`, DI-PC1 `.10`)
- DI-R1 – HQ-EDGE-R1: `172.16.2.0/30` (DI-R1 `.1`, HQ-EDGE-R1 `.2`)

Atlas (OSPF, area 0):
- HQ-EDGE-R1 – HQ-R1 serial: `10.0.0.0/30` (HQ-EDGE-R1 `.1`, HQ-R1 `.2`)
- HQ LAN 1: `10.0.1.0/27` (HQ-R1 `.1`, HQ-PC1 `.10`)
- HQ LAN 2: `10.0.2.0/27` (HQ-R1 `.1`, HQ-PC2 `.10`)

HQ-EDGE-R1 is the **ASBR** (autonomous system boundary router): it runs both protocols and redistributes routes between them.

## Key configuration

```
! DI-R1 — RIP version 2, because version 1 does not carry masks
router rip
 version 2
 no auto-summary
 network 172.16.0.0

! HQ-EDGE-R1 — the translator
router rip
 version 2
 no auto-summary
 network 172.16.0.0
 redistribute ospf 1 metric 2
router ospf 1
 router-id 3.3.3.3
 network 10.0.0.0 0.0.0.3 area 0
 redistribute rip subnets
```

- `redistribute rip subnets`: RIP routes go into OSPF. Without `subnets`, OSPF would only take whole classful networks and ignore the `/27` and `/30` lots.
- `redistribute ospf 1 metric 2`: OSPF routes go into RIP. RIP counts hops, and OSPF routes have none; without a metric, RIP treats them as unreachable and never advertises them.
- Wildcards follow the lot size: lot of 4 → `0.0.0.3`, lot of 32 → `0.0.0.31` (wildcard = lot size − 1).

Full configs: [`configs/DI-R1.cfg`](configs/DI-R1.cfg), [`configs/HQ-EDGE-R1.cfg`](configs/HQ-EDGE-R1.cfg), [`configs/HQ-R1.cfg`](configs/HQ-R1.cfg)

## Verification

Delta reaches HQ:

![DI-PC1 pings HQ-PC2](screenshots/02-ping-di-pc1-to-hq-pc2.png)

On DI-R1, the HQ networks arrive as RIP routes (`R`). The `2` in `[120/2]` is the metric set in `redistribute ospf 1 metric 2`, proof that they came through translation:

![DI-R1 routing table](screenshots/03-di-r1-show-ip-route.png)

On HQ-R1, the Delta networks arrive as `O E2`: OSPF routes imported from another protocol. External type 2 routes keep the default cost of 20, however far away they are:

![HQ-R1 routing table](screenshots/04-hq-r1-show-ip-route.png)

On HQ-EDGE-R1, both protocols are visible, and the router confirms its role: "It is an autonomous system boundary router". It learns each side natively (`R` for Delta, `O` for HQ), with no translation needed:

![HQ-EDGE-R1 protocols](screenshots/05-hq-edge-r1-show-ip-protocols.png)

![HQ-EDGE-R1 routing table](screenshots/06-hq-edge-r1-show-ip-route.png)

## Prediction vs result

Before testing, I predicted:
- Without translation, a ping from Delta to HQ fails with "Destination host unreachable" from DI-R1, because DI-R1 knows nothing about the `10.0` block. Correct.
- After translation, the HQ networks appear on DI-R1 as `R` (translated into RIP), and the Delta networks on HQ-R1 as `O E2` (external routes brought into OSPF). Correct.
- On HQ-EDGE-R1, Delta's networks appear as `R` and HQ's as `O`, because it speaks both protocols directly. Correct.

## Break it: turning the translation off

- **Fault:** removed both `redistribute` lines on HQ-EDGE-R1.
- **Result:** two different symptoms, one after the other.

![Ping: timeouts first, then unreachable](screenshots/07-break-no-redistribution-ping.png)

1. **First, "Request timed out".** HQ-R1 lost its `O E2` routes almost immediately, but DI-R1 still remembered its `R` routes and kept forwarding packets. The packets reached HQ, but the replies had no way back. Silence means the return path is missing, the same rule as in Phase 1.
2. **Then, "Destination host unreachable" from `172.16.1.1`**, once DI-R1 finally forgot the routes too. That took about **4 minutes**. RIP only drops a route after it stops hearing about it for a while ("Invalid after 180 seconds"), then flushes it later.

![DI-R1 after it forgot the HQ routes](screenshots/08-break-no-redistribution-di-r1.png)

- **Fix:** restored both `redistribute` lines and saved.

![Ping works again](screenshots/09-fixed-ping-di-pc1-to-hq-pc2.png)

- **Lesson:** OSPF forgets immediately, RIP slowly. Between the two moments the network is half working: traffic leaves but never returns. When something changes at the border, expect a few minutes of inconsistent behaviour on the RIP side.

## Decision record

- **Context:** Atlas has just acquired Delta Instal, whose network runs RIP. Atlas runs OSPF.
- **Options:**
  - (a) translate between RIP and OSPF on one border router (redistribution)
  - (b) migrate the whole Delta network to OSPF, reconfiguring every Delta router
  - (c) static routes between the two networks
- **Choice:** (a), redistribution.
- **Why:** direct access and communication right away, at the moment of the acquisition, without hours of reconfiguration, the risk of errors, or connections going down.
- **Trade-offs:** the protocols must be translated, and everything depends on one border router. RIP is slower than OSPF, and it keeps a route alive even after it should be removed (4 minutes in the break-it test).
- **Revisit when:** a quiet period such as a holiday, when work and communication won't stop just for a technical reconfiguration. Back up the documents at HQ first, then run both versions side by side and migrate Delta to OSPF gradually.
