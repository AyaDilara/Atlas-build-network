# Phase 6 — IPv6 rollout: OSPFv3 between HQ and Brașov

The IPv6 pilot worked, so Atlas extends IPv6 to HQ and the Brașov branch. This is no longer a test but part of the real network, so it moves to OSPFv3, the IPv6 version of the protocol the rest of the company already runs.

![Topology](screenshots/01-topology.png)

## Ticket

**Business need:** a modern connection between HQ and Brașov on IPv6, now part of the everyday network rather than a pilot.

**Requirements**
- HQ and Brașov are connected over IPv6, with routes learned through OSPFv3.
- The HQ laptop and the Brașov laptop communicate in both directions.
- If the link has a problem, the routers notice within seconds, not minutes.

**Definition of done**
- HQ-LAPTOP1 pings BV-LAPTOP1 (`2002::10`) and gets replies.
- HQ-R1 sees BV-R1 (`3.3.3.3`) as a neighbour in state FULL.

## Design

Addressing plan (all `/64`):
- HQ LAN: `2005::/64` (HQ-R1 `2005::1`, HQ-LAPTOP1 `2005::10`)
- HQ – Brașov serial link: `2001::/64` (HQ-R1 `2001::1`, BV-R1 `2001::2`)
- Brașov LAN: `2002::/64` (BV-R1 `2002::1`, BV-LAPTOP1 `2002::10`)

OSPFv3, a single area 0 (two routers). Router IDs: HQ-R1 `2.2.2.2`, BV-R1 `3.3.3.3`.

## Key configuration

```
! BV-R1
ipv6 unicast-routing
ipv6 router ospf 10
 router-id 3.3.3.3
interface se0/1/0
 ipv6 address 2001::2/64
 ipv6 ospf 10 area 0
interface fa0/1
 ipv6 address 2002::1/64
 ipv6 ospf 10 area 0
```

What changes compared to OSPF on IPv4 (Phase 3):
- OSPFv3 is turned on **per interface** (`ipv6 ospf 10 area 0`), like RIPng; there are no `network` lines and no wildcards.
- The **router ID must be set by hand.** It still looks like an IPv4 address, and with IPv4 OSPF the router could build one from its own IPv4 addresses. These routers have none, so without `router-id` OSPFv3 does not start at all.
- Neighbours talk over their link-local `FE80::` addresses.

Full configs: [`configs/HQ-R1.cfg`](configs/HQ-R1.cfg), [`configs/BV-R1.cfg`](configs/BV-R1.cfg)

## Verification

![HQ-LAPTOP1 pings BV-LAPTOP1](screenshots/02-ping-hq-laptop1-to-bv-laptop1.png)

BV-R1 is a FULL neighbour. The Dead Time column is a countdown: hellos arrive every 10 seconds, and if nothing arrives for 40, the neighbour is declared down.

![OSPFv3 neighbour](screenshots/03-hq-r1-show-ipv6-ospf-neighbor.png)

The Brașov LAN arrives as `O` (OSPF, same area), cost 65 = 64 for the serial link + 1 for FastEthernet, via BV-R1's link-local address:

![HQ-R1 IPv6 routing table](screenshots/04-hq-r1-show-ipv6-route.png)

## Prediction vs result

- On HQ-R1, I predicted the Brașov LAN would appear as `O`, learned through OSPF. Correct.
- I predicted that when OSPFv3 stops on the link, the route would disappear in seconds, not minutes as with RIPng. Correct (see below).
- I was unsure what happens without a router ID. Answer: OSPFv3 does not start, so there are no neighbours at all.

## Break it: OSPFv3 off on the link

- **Fault:** removed `ipv6 ospf 10 area 0` from BV-R1's serial interface.
- **Result:** after about **25–30 seconds**, HQ-R1 logged `Dead timer expired` and dropped the neighbour; the route to `2002::/64` disappeared; the ping failed with "Destination host unreachable" from `2005::1`, HQ-R1 itself, the router that no longer had the route.

![Neighbour gone: Dead timer expired](screenshots/05-break-no-ospf-neighbor.png)

![Route to the Brașov LAN gone](screenshots/06-break-no-ospf-route.png)

![Destination host unreachable from HQ-R1](screenshots/07-break-no-ospf-ping.png)

- **Fix:** re-added `ipv6 ospf 10 area 0` on BV-R1's serial interface; the neighbour returned to FULL and the ping worked again.

![Ping works again](screenshots/08-fixed-ping.png)

- **Comparison with Phase 5:** with RIPng, the routes took minutes to disappear; with OSPFv3, under 40 seconds. Faster forgetting means the network stops sending traffic into a dead path sooner.

## Decision record

- **Context:** IPv6 moves from a two-router pilot (RIPng) to the real network between HQ and Brașov.
- **Options:** keep RIPng, or move to OSPFv3.
- **Choice:** OSPFv3.
- **Why:** it is the more modern protocol and updates quickly when a connection is removed: under 40 seconds here, against minutes with RIPng. It also matches the OSPF the rest of Atlas already runs on IPv4.
- **Trade-offs:** more to configure. If the router ID is forgotten, OSPFv3 does not start and the routers do not recognise each other at all.
- **Revisit when:** Atlas can switch IPv4 off entirely, once every router, device and service has its IPv6 address and works on IPv6 alone. Until then, both run side by side (dual stack), and IPv4 is switched off only when the last device and application no longer need it.
