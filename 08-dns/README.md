# Phase 8 — Names instead of numbers: DNS at HQ and on site

People work with names, not addresses. Each Atlas location now has its own name server, HQ-DNS at headquarters and SITE-DNS on the site, so devices can be reached by name, and the site can still find its own devices if the link to HQ goes down.

![Topology](screenshots/01-topology.png)

## Ticket

**Business need:** be able to send to and receive from computers and devices by their name, without anyone having to know their addresses.

**Requirements**
- Every device can be reached by name from the devices that need it.
- Each DNS server's table is filled in with the devices it has to answer for.
- Each device asks the DNS server of its own location.

**Definition of done**
- HQ-PC1 pings `site-pc1` by name, and SITE-PC1 pings `site-pc2` by name, both successfully.
- HQ-DNS and SITE-DNS each list the names their location needs.

## Design

Addressing plan (all `/24`):
- HQ LAN: `192.168.10.0` (HQ-R1 `.1`, HQ-DNS `.2`, HQ-PC1 `.10`)
- HQ – site link: `192.168.20.0` (HQ-R1 `.1`, SITE-R1 `.2`)
- Site LAN: `10.1.1.0` (SITE-R1 `.1`, SITE-DNS `.2`, SITE-PC1 `.10`, SITE-PC2 `.11`)

Routing: one static route on each router towards the other side (two routers, one path, same decision as Phase 1).

DNS:
- Each PC has its own location's DNS server in its "DNS Server" field: HQ-PC1 asks HQ-DNS (`192.168.10.2`); the site PCs ask SITE-DNS (`10.1.1.2`).
- Each server holds **A records** (name → address) for the names its PCs look up.

![HQ-DNS records](screenshots/02-hq-dns-records.png)

![SITE-DNS records](screenshots/03-site-dns-records.png)

Full configs: [`configs/HQ-R1.cfg`](configs/HQ-R1.cfg), [`configs/SITE-R1.cfg`](configs/SITE-R1.cfg). The DNS records are set from each server's menu; screenshots 02 and 03 are their configuration.

## How a name becomes an address

When HQ-PC1 runs `ping site-pc1`:
1. HQ-PC1 doesn't know the address of `site-pc1`, so it asks its DNS server, HQ-DNS.
2. HQ-DNS looks the name up and answers `10.1.1.10`.
3. Only then does HQ-PC1 send the ping to `10.1.1.10`, exactly as before.

![HQ-PC1 pings site-pc1 by name](screenshots/04-ping-hq-pc1-to-site-pc1.png)

The simulation shows the order: four DNS events first (the question to HQ-DNS and the answer back), then the ICMP ping.

![Simulation: DNS before ICMP](screenshots/05-sim-event-list.png)

Inside the site, by name, with no router on the way (TTL 128):

![SITE-PC1 pings site-pc2](screenshots/06-ping-site-pc1-to-site-pc2.png)

## Prediction vs result

- With no DNS server set on HQ-PC1, I predicted `ping site-pc1` would fail with "could not find host". Correct. A ping by address would still work: DNS is only the phone book, and the network itself does not depend on it.
- I predicted HQ-PC1's question is answered by HQ-DNS, not SITE-DNS, because that is the server in its settings. Correct.
- I predicted a device registered only in SITE-DNS cannot be found by name from HQ. Correct (see Break it).

## Break it: a name only one phone book knows

- **Fault:** `site-pc2` was registered only in SITE-DNS, not in HQ-DNS.
- **Result:** from HQ-PC1, `ping site-pc2` failed with "could not find host"; `ping 10.1.1.11` worked.

![HQ-PC1 cannot find site-pc2 by name](screenshots/07-break-hq-pc1-cannot-find-site-pc2.png)

![HQ-PC1 reaches the same PC by address](screenshots/08-break-hq-pc1-reaches-site-pc2-by-address.png)

- **Why:** the network was fine and SITE-PC2 was reachable. Only the phone book HQ-PC1 asks didn't know the name.
- **Fix:** added `site-pc2 → 10.1.1.11` to HQ-DNS; the ping by name worked.

![Ping by name works after adding the record](screenshots/09-fixed-ping-hq-pc1-to-site-pc2.png)

- **Lesson:** "could not find host" is a DNS problem, not a network problem. Test with the address: if that works, fix the record, not the routes.

## Decision record

- **Context:** two locations, HQ and a site, each with its own users; the link between them can fail.
- **Options:**
  - (a) one central DNS server at HQ, asked by everyone
  - (b) a DNS server in each location: HQ-DNS + SITE-DNS
  - (c) no DNS: people use addresses directly
- **Choice:** (b), a DNS server in each location.
- **Why:** each location keeps working by name even if the connection between them is interrupted.
- **Trade-offs:** every name has to be entered in every server that needs it to get a complete picture. Forget one, and part of the company can't find that device by name, as the break-it test shows.
- **Revisit when:** the risk of the link going down is minimal. Then a single central server is simpler: one phone book to keep up to date.
