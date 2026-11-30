# Phase 2 — Company address plan: VLSM

The first site office was connected in a hurry, with addresses picked at random. Atlas is growing, so it now builds one proper address plan for the whole company, cut from a single block.

![Topology](screenshots/01-topology.png)

## Ticket

**Business need:** Atlas needs to connect 57 people at HQ and 25 at the site office. Everyone needs access to the documents on the HQ server and has to be able to communicate with each other. The plan must leave room to add new site offices, or laptops of staff coming over from other sites.

**Requirements**
- One address block for the whole company: `172.16.1.0/24`.
- HQ LAN fits 57 devices, site LAN fits 25, plus the HQ–site link.
- Each network gets only the space it needs; the rest of the block stays free for growth.
- Both sites reach each other and the file server.

**Definition of done**
- SITE1-PC2 pings HQ-FILES (`172.16.1.2`) and gets replies.
- `show ip route` on both routers shows the new networks with their own masks.

## Design

Rule for every network: devices + 1 (router interface) + 2 reserved (network address and broadcast). Pick the smallest lot that fits (lots only come in 4, 8, 16, 32, 64, 128). Allocate the largest first, so the lots sit one after another with no gaps.

Addressing plan:
- HQ LAN: 57 + 1 + 2 = 60 → lot of 64 → `172.16.1.0/26` (mask `255.255.255.192`): HQ-R1 `.1`, hosts `.2`–`.58`, broadcast `.63`
- Site LAN: 25 + 1 + 2 = 28 → lot of 32 → `172.16.1.64/27` (mask `255.255.255.224`): SITE1-R1 `.65`, hosts `.66`–`.90`, broadcast `.95`
- HQ–site link: 2 + 2 = 4 → lot of 4 → `172.16.1.96/30` (mask `255.255.255.252`): SITE1-R1 `.97`, HQ-R1 `.98`, broadcast `.99`
- Free for growth: `172.16.1.100`–`172.16.1.255`

How to read a mask: 256 minus its last number is the lot size (256 − 224 = 32).

## Key configuration

```
! SITE1-R1
interface fa0/0
 ip address 172.16.1.65 255.255.255.224
interface se2/0
 ip address 172.16.1.97 255.255.255.252
ip route 172.16.1.0 255.255.255.192 172.16.1.98

! HQ-R1
interface fa0/0
 ip address 172.16.1.1 255.255.255.192
interface se2/0
 ip address 172.16.1.98 255.255.255.252
ip route 172.16.1.64 255.255.255.224 172.16.1.97
```

The static routes now carry the new masks: each route describes exactly one lot.

Full configs: [`configs/SITE1-R1.cfg`](configs/SITE1-R1.cfg), [`configs/HQ-R1.cfg`](configs/HQ-R1.cfg)

## Verification

![SITE1-PC2 pings HQ-FILES](screenshots/02-ping-site1-pc2-to-hq-files.png)

The routing tables show each network with its own mask (`C` = connected, `S` = static):

![SITE1-R1 routing table](screenshots/03-site1-r1-show-ip-route.png)

![HQ-R1 routing table](screenshots/04-hq-r1-show-ip-route.png)

## Break it: a wrong mask, and a router that hides it

- **Fault:** set SITE1-PC2's mask to `255.255.255.0` instead of `255.255.255.224`.
- **Mechanism:** the mask is how a PC decides "is the destination on my street?". With `/24`, SITE1-PC2 thinks its street is the whole block, so HQ-FILES (`.2`) looks like a neighbour. It never hands the packet to its gateway; it asks for HQ-FILES directly on the site LAN.

**Prediction vs result**
- Ping to the gateway (`.65`): I predicted it would work, because the gateway really is on my street. Correct (TTL 255: no router in between).
- Ping to HQ-FILES (`.2`): I predicted "Destination host unreachable". Wrong: **it worked.**

![Wrong mask, ping to HQ-FILES still works](screenshots/05-break-wrong-mask-ping-hq-files.png)

![Wrong mask, ping to the gateway](screenshots/06-break-wrong-mask-ping-gateway.png)

**Why it worked: proxy ARP.** When SITE1-PC2 asked "who is 172.16.1.2?" on its LAN, SITE1-R1 heard it, knew `.2` lives on another network, and answered "that's me". Cisco routers do this by default. The PC sent everything to the router without knowing it, and the router delivered it.

**Evidence:** `arp -a` on SITE1-PC2 shows HQ-FILES and the gateway with the same physical address: the router's.

![Same MAC for HQ-FILES and the gateway](screenshots/07-proxy-arp-evidence.png)

**Test:** disabled proxy ARP on SITE1-R1 (`no ip proxy-arp` on Fa0/0), cleared the PC's ARP table (`arp -d`), pinged again: "Request timed out". No router ever received the packet, so nobody sent "unreachable": just silence.

![Proxy ARP off, the wrong mask breaks the ping](screenshots/08-break-no-proxy-arp-ping.png)

- **Fix:** restored the mask to `255.255.255.224` and proxy ARP to its default; ping works again.
- **Lesson:** a wrong mask can look fine. The gateway answers, and proxy ARP can even make remote traffic work, so the mistake stays hidden until proxy ARP is turned off, which many companies do for security. When checking a host, check its mask, not just whether the ping works.

## Decision record

- **Context:** one `/24` block for the whole company. HQ needs room for 57, the site office for 25, the link for 2 routers, and more site offices are coming.
- **Options:** three equal lots of 64 (one mask everywhere, simpler), or lots of different sizes (VLSM).
- **Choice:** VLSM.
- **Why:** with equal lots, the site office and the link would take much more space than they need, and when another site, a company or anything else has to be connected, there would be no room left on the same network. With VLSM, `.0`–`.99` is used and `.100`–`.255` stays free: room for about four more site offices of 25 people with their links, versus about one with equal lots.
- **Trade-offs:** three different masks means a wrong mask on a host is an easy mistake, and proxy ARP can hide it (see Break it).
- **Revisit when:** the free part of the block can no longer fit the next site office. Then Atlas needs a larger block or a second one.
