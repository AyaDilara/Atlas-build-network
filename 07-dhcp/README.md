# Phase 7 — Automatic addresses: DHCP

As Atlas grows, new office computers and the laptops of workers coming in from the sites can no longer get hand-typed addresses. A central DHCP server at HQ hands out addresses automatically to both the offices and the laptops.

![Topology](screenshots/01-topology.png)

## Ticket

**Business need:** connect any new device automatically, whether a new office computer or a worker's laptop, by handing out addresses without anyone typing them.

**Requirements**
- Every office computer and every laptop gets its address automatically from the DHCP server, together with its mask, gateway and DNS server.
- Office computers and laptops get addresses from their own network.
- Devices on the network communicate with each other.

**Definition of done**
- OFFICE-PC1 and SITE-LAPTOP1 show "DHCP" with an address from their own network.
- OFFICE-PC1 pings SITE-LAPTOP1 and gets replies.

## Design

Addressing plan:
- Server LAN: `10.1.1.0/24`: HQ-R1 Eth0/1/0 `10.1.1.1`, HQ-DHCP `10.1.1.2` (both static)
- Office LAN: `192.168.0.0/24`: HQ-R1 Fa0/0 `192.168.0.1` (static), office computers from DHCP pool `LAN_PC` (`.10`–`.59`)
- Laptop LAN: `192.168.1.0/24`: HQ-R1 Fa0/1 `192.168.1.1` (static), laptops from DHCP pool `LAN_LAPTOP` (`.10`–`.59`)

The server and the router keep fixed addresses: everyone has to find them at the same place every time. Each pool hands out an address plus the gateway of its own network and the DNS server `10.1.1.2`.

![The two pools on HQ-DHCP](screenshots/02-hq-dhcp-pools.png)

## How it works

A new device knows nothing, not even where the server is, so it shouts on its own network (a broadcast): "who can give me an address?". Routers never forward broadcasts, and the server sits on another network. The fix is one line per LAN interface on the router:

```
! HQ-R1
interface fa0/0
 ip address 192.168.0.1 255.255.255.0
 ip helper-address 10.1.1.2
interface fa0/1
 ip address 192.168.1.1 255.255.255.0
 ip helper-address 10.1.1.2
```

`ip helper-address` makes the router catch the shout and forward it to the server as a normal packet, stamped with the address of the interface it arrived on. That stamp is how the server picks the right pool: a request stamped `192.168.1.1` gets an address from `LAN_LAPTOP`.

No routes are needed: all three networks are directly connected to HQ-R1.

Full config: [`configs/HQ-R1.cfg`](configs/HQ-R1.cfg). The server's DHCP is set from its menu; screenshot 02 is its configuration.

## Verification

![OFFICE-PC1 got its address from LAN_PC](screenshots/03-office-pc1-dhcp-address.png)

![SITE-LAPTOP1 got its address from LAN_LAPTOP](screenshots/04-site-laptop1-dhcp-address.png)

![OFFICE-PC1 pings SITE-LAPTOP1 (TTL 127: one router on the way)](screenshots/05-ping-office-pc1-to-site-laptop1.png)

## Prediction vs result

- Without `ip helper-address` on the laptop interface, I predicted the laptops would get no address (their shouts stop at the router), while the office computers still would. Correct (see Break it).
- I predicted the server tells the pools apart by the router interface address sent with the request. Correct.
- I predicted the first device gets `.10` and the next `.11`, in the order they ask. Correct. One extra observation: when OFFICE-PC1 asked again later, it got `.12`, not its old `.10`. DHCP addresses are not fixed: the server hands out the next free one while the old one stays reserved for a while.

![OFFICE-PC1 asked again and got a new address](screenshots/09-office-pc1-new-address.png)

## Break it: no helper on the laptop network

- **Fault:** removed `ip helper-address 10.1.1.2` from Fa0/1 (laptop network), then made SITE-LAPTOP1 ask for a new address.
- **Result:** "DHCP request failed", then the laptop gave itself a `169.254.x.x` address with mask `255.255.0.0` and no gateway.

![DHCP request failed](screenshots/06-break-no-helper-dhcp-failed.png)

![Fallback 169.254 address](screenshots/07-break-no-helper-laptop-apipa.png)

- **Why:** the laptop's shout never left its own network, so the server never heard it. `169.254.x.x` is the fallback address a device gives itself when nobody answers (APIPA). It only works with neighbours on the same cable, with no way out.
- **Fix:** re-added the helper on Fa0/1; SITE-LAPTOP1 asked again and got `192.168.1.11`.

![Laptop gets its address again](screenshots/08-fixed-laptop-dhcp-address.png)

- **Lesson:** seeing `169.254` on a device means DHCP never reached it. Check the helper on that network's router interface, then the server.

## Decision record

- **Context:** offices and worker laptops need addresses automatically; Atlas has several networks and more sites coming.
- **Options:**
  - (a) one central DHCP server at HQ, with `ip helper-address` on the routers
  - (b) each router hands out addresses itself
  - (c) addresses typed by hand on every device
- **Choice:** (a), a central server.
- **Why:** one server allocates all the addresses, for every network, and can serve several routers at once.
- **Trade-offs:** if the server stops working, no device gets an address. If a router interface is missing its helper, a whole network gets no addresses, as the break-it test shows.
- **Revisit when:** a site office grows large or its link to HQ is unreliable. If that link goes down, the site's laptops can no longer get addresses from HQ; a local DHCP server would keep the site working on its own.
