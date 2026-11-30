# Phase 1 — First site office: static routing

Atlas Build wins its first project. The temporary site office has to reach headquarters over a single serial line.

![Topology](screenshots/01-topology.png)

## Ticket

**Business need:** The site manager at Atlas's first site office needs access to the project plans stored at HQ from his first day on site, so he can schedule the crews' daily work.

**Requirements**
- Both site office PCs can reach the HQ file server (HQ-FILES).
- Traffic works in both directions: the request reaches HQ and the files come back.

**Definition of done**
- SITE1-PC1 pings HQ-FILES (172.16.0.10) and gets replies (only the first may time out). No "Request timed out" after that, no "Destination host unreachable".

## Design

Addressing plan:
- Site office LAN: `192.168.1.0/24` (SITE1-R1 Fa0/0 `.1`, SITE1-PC1 `.10`, SITE1-PC2 `.11`)
- HQ LAN: `172.16.0.0/24` (HQ-R1 Fa0/0 `.1`, HQ-FILES `.10`, HQ-LAPTOP1 `.11`)
- Site–HQ serial link: `10.0.1.0/30` (SITE1-R1 Se2/0 `.1`, HQ-R1 Se2/0 `.2`)

Conventions:
- The router's interface takes `.1` on every LAN; hosts start at `.10`.
- The serial link is a `/30`: it only ever holds two devices, the two routers.
- SITE1-R1 is the DCE end of the serial cable, so it provides the clock.
- Each PC's default gateway is its own LAN's router interface.

## Key configuration

```
! SITE1-R1 — to reach the HQ LAN, hand traffic to HQ-R1
ip route 172.16.0.0 255.255.255.0 10.0.1.2

! HQ-R1 — the return path: to reach the site LAN, hand traffic to SITE1-R1
ip route 192.168.1.0 255.255.255.0 10.0.1.1

! SITE1-R1, interface Se2/0 — the DCE end sets the line's rhythm
clock rate 64000
```

Every router interface is shut down by default and needs `no shutdown`. Routers know their directly connected networks on their own; every network behind another router has to be added, here by hand.

Full configs: [`configs/SITE1-R1.cfg`](configs/SITE1-R1.cfg), [`configs/HQ-R1.cfg`](configs/HQ-R1.cfg)

## Verification

The site manager's PC reaches the file server:

![SITE1-PC1 pings HQ-FILES](screenshots/07-done-ping-site1-pc1-to-hq-files.png)

Both SITE1-R1 interfaces are up/up:

![show ip interface brief](screenshots/03-site1-r1-show-ip-interface-brief.png)

![show interfaces fa0/0](screenshots/04-site1-r1-show-interfaces-fa0-0.png)

## Prediction vs result

**Before configuring the routers.** I predicted SITE1-PC1 could ping its gateway (192.168.1.1). Wrong: it timed out. The router's interface had no address yet and was still shut down, so nobody on the LAN answered to that address.

**With only SITE1-R1 configured.** I predicted the gateway ping would now work but the ping to HQ would still fail. Correct. The reason was one layer deeper than I expected: HQ-R1's end of the serial line was still down, so the whole link was down, and a static route pointing through a dead link isn't installed. SITE1-R1 had no usable route and answered "Destination host unreachable".

## Break it

- **Fault:** removed HQ-R1's return route (`no ip route 192.168.1.0 255.255.255.0 10.0.1.1`).
- **Prediction:** from the site, "Request timed out": the request reaches HQ but the reply can't come back. From HQ, "Destination host unreachable": HQ-R1 has no route to the site LAN.
- **Result:** both predictions matched.
  - Site → HQ: the reply from HQ-LAPTOP1 is dropped at HQ-R1, and the error goes back to the laptop, not to the site PC. The site PC just waits and times out.
  - HQ → site: HQ-R1 drops the packet on the way out and reports it: `Reply from 172.16.0.1: Destination host unreachable`. The error names the router missing the route.
- **Diagnosis:** `show ip route` on HQ-R1 has no `S` entry for `192.168.1.0/24`.
- **Fix:** re-added the route and saved with `write`.
- **Rule learned:** if you are on the same side as the router missing the route, you get "Destination host unreachable". From the other side, you get "Request timed out". Unreachable names the router; a timeout means silence, so suspect the return path.

![Site to HQ with the return route missing](screenshots/05-break-ping-site-to-hq.png)

![HQ to site with the return route missing](screenshots/06-break-ping-hq-to-site.png)

## Decision record

- **Context:** one site office, open for about 8 months, connected to HQ over a single line. Two routers in total, and no changes expected while the project runs.
- **Options:** static routes typed by hand, or a routing protocol where routers share their networks automatically.
- **Choice:** static routes. With one path and two routers there is nothing for a protocol to work out: two lines of configuration, fully predictable, and nothing extra running on the routers.
- **Trade-offs:** every new site means typing routes by hand on several routers (on HQ and on the new site, and between sites if they need to talk to each other). One forgotten line silently breaks traffic in one direction, as the break-it test shows.
- **Revisit when:** Atlas runs 3 or more sites (4 or more routers), opens an office in another city, or acquires a company whose network has to join ours. The first one to happen is the signal to switch to a routing protocol.
