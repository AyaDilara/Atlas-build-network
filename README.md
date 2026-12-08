# Atlas Build — building a company network, one phase at a time

Atlas Build is a fictional construction company. Over ten phases, I build its network in Cisco Packet Tracer as the business grows: from a single site office connected over one line to a network with two cities, an acquired subcontractor, IPv6, automatic addressing, names, e-mail and desk phones.

Each phase started as a homework assignment in my university Computer Networks course (Titu Maiorescu University, Informatics, year 3). I then rebuilt it as a real business situation, with a ticket, a design, a deliberate failure and a written decision.

## The company

- **HQ, Bucharest:** management, engineering, procurement
- **Depot:** warehouse, inventory server
- **Site offices:** temporary, opened and closed with each construction project
- **Brașov branch:** the second city
- **Delta Instal:** an acquired subcontractor with its own older network and its own mail domain

## The phases

1. **[First site office: static routing](01-first-site-static-routing/)**: the first project's site office reaches HQ over one serial line. *Break it:* a missing return route. The request arrives, but the reply never comes back.
2. **[Company address plan: VLSM](02-address-plan-vlsm/)**: one address block cut to size for every network, leaving room to grow. *Break it:* a wrong mask on a PC, which a router feature (proxy ARP) quietly hid.
3. **[Brașov branch: OSPF with two areas](03-brasov-branch-ospf/)**: three locations, so routers learn routes themselves. *Break it:* the two ends of a link in different areas, so the routers stop talking.
4. **[Acquiring Delta Instal: RIP + OSPF redistribution](04-acquisition-redistribution/)**: a border router translates between the old network and the new one. *Break it:* translation turned off. The old network took minutes to notice.
5. **[IPv6 pilot: RIPng](05-ipv6-pilot-ripng/)**: IPv6 tried on a small piece of the network first. *Break it:* IPv6 routing off on one router, with a confusing half-working phase.
6. **[IPv6 rollout: OSPFv3](06-ipv6-rollout-ospfv3/)**: IPv6 extended to HQ and Brașov with a faster protocol. *Break it:* the neighbour dropped in about 30 seconds instead of minutes.
7. **[Automatic addresses: DHCP](07-dhcp/)**: one central server hands out addresses to every network. *Break it:* no relay on the laptop network, so laptops give themselves useless addresses.
8. **[Names instead of numbers: DNS](08-dns/)**: a name server in each location. *Break it:* a name only one location knows. The name fails, the address still works.
9. **[E-mail between Atlas and Delta Instal](09-email/)**: two companies, two mail domains, linked through DNS. *Break it:* one missing DNS record. One mail was lost without any error, and the other direction failed loudly.
10. **[Desk phones at HQ: voice VLAN + VoIP](10-voice-vlan-voip/)**: phone and PC share one cable but travel in separate networks, and the router is the phone exchange. *Break it:* one switch port loses its voice VLAN. The phone has no number, and callers just hear "busy".

## How each phase is written

Every phase folder has the same structure:
- **Ticket:** the business need, requirements and definition of done
- **Design:** the addressing plan and key configuration
- **Prediction vs result:** what I expected before testing, and where I was wrong
- **Break it:** a fault I caused on purpose, its symptoms, the cause and the fix
- **Decision record:** the options, the choice, the trade-offs and when I would revisit it

Each folder contains `README.md`, the Packet Tracer file `atlas-phaseN.pkt`, `configs/` (router and switch running-configs) and `screenshots/`.

## What the ten phases taught me

- **The quiet failures are the dangerous ones.** A reply that never comes back, a mail that disappears with no error, a phone that just sounds "busy". Clear errors get fixed. Silent ones get worked around for weeks.
- **Each decision has a point where it stops being right.** Static routes were right for two routers and wrong for three locations. A phone exchange on one router is right for one office and wrong for several sites. The "revisit when" line of one phase often became the next phase.
- **Services stack on top of each other.** E-mail depends on DNS, phones depend on DHCP, and everything depends on routing. One missing line low in the stack shows up as a strange symptom high up.
- **Predict before you test.** Writing the prediction first is what showed me where my understanding was wrong. I was wrong more than once, and those mistakes are in the READMEs.

## Tools

Cisco Packet Tracer, Cisco IOS CLI, Git.