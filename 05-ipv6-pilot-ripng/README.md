# Phase 5 — IPv6 pilot: RIPng between HQ and the depot

Before moving the whole company to IPv6, Atlas tries it on a small piece of the network: HQ (two offices) and the depot (the inventory server and the storekeeper's laptop). If something breaks, the rest of the company keeps working on IPv4.

![Topology](screenshots/01-topology.png)

## Ticket

**Business need:** Atlas wants to try IPv6, which has far more address space and is where networks are heading, without risking losing the connection everywhere. So it starts with a pilot between HQ and the depot.

**Requirements**
- Every device in the pilot (HQ offices, depot server, depot laptop) has an IPv6 address.
- Routes between HQ and the depot are learned automatically.
- HQ reaches the depot's inventory server over IPv6, and the replies come back.
- The rest of the Atlas network, on IPv4, is not touched.

**Definition of done**
- HQ-PC1 pings DEPOT-INV (`2003::10`) and gets replies.
- HQ-R1 has RIPng routes (`R`) to both depot networks.

## Design

In IPv6, a LAN is almost always a `/64`: the first half of the address is the network, the second half the host. A `/64` holds more addresses than there are grains of sand on Earth, so there is nothing to size and no VLSM. Each link gets its own prefix; hosts follow the same convention as before: `::1` for the router, `::10` for the device.

Addressing plan:
- HQ office 1: `2000::/64` (HQ-R1 `2000::1`, HQ-PC1 `2000::10`)
- HQ office 2: `2001::/64` (HQ-R1 `2001::1`, HQ-PC2 `2001::10`)
- HQ – depot serial link: `2002:1::/64` (HQ-R1 `2002:1::1`, DEPOT-R1 `2002:1::2`)
- Depot server LAN: `2003::/64` (DEPOT-R1 `2003::1`, DEPOT-INV `2003::10`)
- Depot laptop LAN: `2004::/64` (DEPOT-R1 `2004::1`, DEPOT-LAPTOP1 `2004::10`)

Every interface also builds a **link-local** address on its own (`FE80::...`), valid only on its cable and used to talk to the direct neighbour. Its second half is generated from the hardware address; the `FF:FE` in the middle is the marker of that automatic process, and it is the reason everyone uses `/64`.

## Key configuration

```
! HQ-R1
ipv6 unicast-routing
ipv6 router rip RIP1
interface fa0/0
 ipv6 address 2000::1/64
 ipv6 rip RIP1 enable
interface se0/1/0
 ipv6 address 2002:1::1/64
 ipv6 rip RIP1 enable
 clock rate 64000
```

- `ipv6 unicast-routing`: routers do not forward IPv6 out of the box. Without this line, the router has addresses but routes nothing, and RIPng cannot even start.
- RIPng is turned on **per interface** (`ipv6 rip RIP1 enable`), not with a `network` command as in IPv4 RIP. `RIP1` is only a local label.

Full configs: [`configs/HQ-R1.cfg`](configs/HQ-R1.cfg), [`configs/DEPOT-R1.cfg`](configs/DEPOT-R1.cfg)

## Verification

HQ reaches the inventory server (TTL 126: two routers on the way):

![HQ-PC1 pings DEPOT-INV](screenshots/02-ping-hq-pc1-to-depot-inv.png)

![HQ-R1 IPv6 routing table](screenshots/03-hq-r1-show-ipv6-route.png)

![DEPOT-R1 IPv6 routing table](screenshots/04-depot-r1-show-ipv6-route.png)

## How a packet travels from 2000::/64 to 2003::/64

1. HQ-PC1 (`2000::10`) sees that `2003::10` is on another `/64`, so it hands the packet to its gateway, `2000::1` (HQ-R1).
2. HQ-R1 finds `R 2003::/64 [120/2] via FE80::290:2BFF:FE88:C401, Serial0/1/0`: a route learned through RIPng (`R`), trust level 120, metric 2. The next hop is DEPOT-R1's **link-local** address on the serial link: neighbours talk to each other on their cable addresses, not their "official" ones.
3. DEPOT-R1 has `2003::/64` directly connected (`C`) and delivers the packet to DEPOT-INV.
4. The reply returns the same way: DEPOT-R1 learned `2000::/64` from HQ-R1 through RIPng.

Two more lines in the table are worth knowing:
- `L` = the exact address of each of the router's own interfaces.
- `L FF00::/8 via Null0`: addresses starting with `FF` are group messages (multicast), sent to everyone on a link. RIPng itself sends its updates this way. The router never forwards them like ordinary packets.

## Prediction vs result

- On HQ-R1, I predicted `C` for the networks it has an interface on (`2000::`, `2001::`, `2002:1::`) and `R` for the depot networks (`2003::`, `2004::`). Correct.
- I predicted the next hop of the `R` routes would be a link-local `FE80::` address, because the routers are connected by that cable. Correct.

## Break it: IPv6 routing off on the depot router

- **Fault:** `no ipv6 unicast-routing` on DEPOT-R1.
- **Prediction:** I hesitated between "the packet reaches DEPOT-R1 but no reply comes back" and "the packet stops at HQ-R1".
- **What actually happened:** without IPv6 routing, DEPOT-R1 cannot run RIPng, so it stopped advertising the depot networks. After a few minutes (RIPng, like RIP, forgets slowly), HQ-R1's routes to `2003::` and `2004::` were gone: its table only had its own networks. The packet stopped at HQ-R1.
- **The surprise:** the ping showed only "Request timed out", not "Destination host unreachable". The cause is timing, the same as in Phase 4: the ping ran while HQ-R1 still remembered its old route to the depot. HQ-R1 kept forwarding packets to DEPOT-R1, which no longer routed IPv6 and dropped them silently. "Unreachable" only appears once HQ-R1 has forgotten the route completely (Phase 6 confirms that IPv6 routers do send it when they have no route).

![Ping from HQ-PC1 with IPv6 routing off on DEPOT-R1: only timeouts](screenshots/05-break-no-unicast-routing-ping.png)

![HQ-R1 without the depot routes: no R lines left](screenshots/06-break-no-unicast-routing-hq-r1.png)

- **Fix:** re-enabled `ipv6 unicast-routing` on DEPOT-R1, then re-entered the RIPng process and the per-interface `ipv6 rip RIP1 enable` lines, because turning IPv6 routing off can wipe the RIPng configuration with it.

![Ping works again after the fix](screenshots/07-fixed-ping-hq-pc1-to-depot-inv.png)

- **Lessons:**
  - `ipv6 unicast-routing` is the first thing to check when IPv6 does not route. A router without it looks fine (interfaces up, addresses set) but neither forwards nor advertises anything.
  - With a slow protocol like RIPng, a broken network goes through a half-working phase: routes that should be gone are still used, and packets vanish silently. The ping message depends on when you test, so check the routing table (`show ipv6 route`) to see where the packet really stops.

## Decision record

- **Context:** a two-router IPv6 pilot between HQ and the depot. The rest of the company runs OSPF on IPv4.
- **Options:** RIPng (simple) or OSPFv3 (the IPv6 version of the protocol the company already uses).
- **Choice:** RIPng for the pilot.
- **Why:** it is simpler: a few lines per router, no areas, no router IDs, no wildcards. With two routers and a single path, nothing more is needed.
- **Trade-offs:** RIPng forgets slowly when something breaks (minutes, not seconds), counts hops instead of link speed, and stops at 15 hops.
- **Revisit when:** IPv6 leaves the pilot and reaches the rest of the company (more routers, the Brașov branch). The rest of Atlas already runs OSPF, which reacts immediately to changes and is trusted more (110 vs 120), so IPv6 moves to OSPFv3. That is Phase 6.
