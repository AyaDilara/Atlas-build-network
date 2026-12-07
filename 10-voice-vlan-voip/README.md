# Phase 10 — Desk phones at Atlas HQ (voice VLAN + VoIP)

Atlas HQ in Bucharest gets IP desk phones for reception, procurement and the site desk. Each desk has a single network cable: the phone plugs into the switch, and the PC plugs into the back of the phone. Voice and data share that cable but travel in separate VLANs, and the HQ router also acts as the phone exchange.

![Topology](screenshots/01-topology.png)

## Ticket

**Business need:** reception, procurement and the site desk need internal phone numbers they can call each other on, with each desk using the same cable for its phone and its PC.

**Requirements**
- Phones and PCs are in separate networks (VLANs), even when they share a cable.
- Phones get their address automatically and learn where the phone exchange is.
- Every phone gets an extension number from the exchange.
- PCs keep working normally behind the phones.

**Definition of done**
- Reception dials procurement's extension and the call connects.
- The two PCs ping each other.

## Design

VLANs:
- VLAN 10 `VOCE` (voice): `192.168.1.0/24`, gateway `192.168.1.1`
- VLAN 20 `DATE` (data): `192.168.5.0/24`, gateway `192.168.5.1`

(The VLAN names are Romanian: *voce* = voice, *date* = data. The data network uses 5 because 1 was already taken by the voice network.)

HQ-SW1:
- `Fa0/1` → HQ-R1: **trunk**, so one cable carries both VLANs, each frame tagged with its VLAN number.
- `Fa0/2`–`Fa0/4` → the three phones: `access vlan 20` + `voice vlan 10`. The phone tags its own traffic as VLAN 10; the PC behind it sends untagged traffic, which lands in VLAN 20.

![HQ-SW1: the phone ports appear in both VLANs](screenshots/02-hq-sw1-vlans.png)

HQ-R1 (router-on-a-stick): one physical port, `Fa0/0`, split into two subinterfaces, one gateway per VLAN.
- `Fa0/0.10`: `encapsulation dot1Q 10`, `192.168.1.1`
- `Fa0/0.20`: `encapsulation dot1Q 20`, `192.168.5.1`

DHCP on HQ-R1:
- Pool `VOCE` for phones, with `option 150 ip 192.168.1.1`: this tells each phone where the phone exchange is.
- Pool `DATE` for PCs, with no option 150. PCs don't need the exchange.

Phone exchange on HQ-R1 (`telephony-service`, Cisco CME): up to 5 phones, extensions handed out automatically (`auto assign 1 to 5`):
- 1001 → HQ-PHONE-PROCUREMENT
- 1002 → HQ-PHONE-SITEDESK
- 1003 → HQ-PHONE-RECEPTION

![All three phones registered with the exchange](screenshots/03-hq-r1-ephones-registered.png)

![DHCP leases: three phones in 192.168.1.x, two PCs in 192.168.5.x](screenshots/04-hq-r1-dhcp-bindings.png)

The MAC addresses match across the two outputs. For example, `0002.4AE3.E2BC` got `192.168.1.3` from DHCP, then registered with the exchange as extension 1001.

Full configs: [`configs/HQ-R1.cfg`](configs/HQ-R1.cfg), [`configs/HQ-SW1.cfg`](configs/HQ-SW1.cfg).

## How a call works

The exchange works like a hotel receptionist with a phone book:
1. **Boot:** the phone gets an address from DHCP, and option 150 tells it where the exchange is.
2. **Registration:** the phone tells the exchange "I'm at 192.168.1.3, give me a number". The exchange gives it 1001 and remembers which number is at which address.
3. **Dialling:** reception dials 1001. Its phone asks the exchange where 1001 is. The exchange rings that phone and connects the call.
4. **Talking:** once the call is answered, the voice goes **directly from phone to phone through the switch**. The exchange only set up the call.

![Reception (1003) calls procurement (1001): connected](screenshots/05-call-reception-to-procurement.png)

![The PCs behind the phones still work: TTL=128, so the ping never passed through a router](screenshots/06-ping-pc-reception-to-procurement.png)

## Prediction vs result

- I predicted that once the voice VLAN was removed from its port, the procurement phone would land in VLAN 20 and get a `192.168.5.x` address from the PCs' pool. **Not what happened.** The phone got stuck at "Configuring IP", and no new lease appeared in the DHCP table. It ended up with no working address at all. (On real Cisco hardware, a phone usually falls back to the data VLAN and gets a data address, then fails one step later, because the data pool has no option 150. Packet Tracer's phone stopped one step earlier.)
- I predicted it would lose its number 1001. Correct: the exchange marked it `DECEASED` and the line `DOWN`.
- I predicted that calling 1001 would fail because no phone was registered with that number. Correct in substance, but the caller saw **"Busy"**. The exchange still has 1001 in its list (`ephone-dn 1`), but no live phone behind it, and it reports that as busy.
- I predicted the PC behind the broken phone would keep working, because its traffic is in VLAN 20, which was never touched. Correct.

## Break it: one phone port loses its voice VLAN

- **Fault:** on HQ-SW1, `no switchport voice vlan` on `Fa0/3` (procurement's phone), then `shutdown` / `no shutdown` to force the phone to reconnect.

![Procurement phone stuck at "Configuring IP", no number](screenshots/07-break-phone-configuring-ip.png)

![The exchange marks extension 1001 DECEASED / DOWN](screenshots/08-break-ephone-deceased.png)

![No new DHCP lease: the phone got no address](screenshots/09-break-dhcp-no-new-lease.png)

![Reception dials 1001 and sees "Busy"](screenshots/10-break-call-busy.png)

![The procurement PC, plugged in behind the broken phone, still pings](screenshots/11-break-pc-still-works.png)

- **Ticket, as procurement would report it:** "My desk phone shows no number. I can't call out and nobody can call me. People who try to reach me get 'busy'."
- **Cause:** the port lost its voice VLAN, so the phone could no longer reach the voice network, got no address, and never registered with the exchange.
- **Fix:** `switchport voice vlan 10` on `Fa0/3`, then `shutdown` / `no shutdown`. The phone re-registered (`%IPPHONE-6-REGISTER: ephone-1 IP:192.168.1.3`), and calls to 1001 ring again. From break to re-registration took under 5 minutes.

![After the fix: all three phones registered again](screenshots/12-fixed-ephone-registered.png)

![Reception calls 1001: ringing again](screenshots/13-fixed-call-rings-out.png)

- **Lessons:**
  - A single missing line on one switch port took out one desk's phone completely, while the PC on the same cable kept working. Voice and data really are separate.
  - "Busy" is misleading. The caller can't tell a phone that's in use from a phone that's broken, so this kind of fault can go unreported for a long time.
  - The phone needs a whole chain to work: the voice VLAN on its port, then DHCP, then option 150, then registration. If any link is missing, the phone has no number.

## Decision record

- **Context:** HQ adds desk phones for reception, procurement and the site desk, sharing each desk's cable with its PC.
- **Options:**
  - (a) a separate voice VLAN, with phone and PC on the same cable
  - (b) phones and PCs in one shared network
  - (c) separate cabling and switches just for phones
- **Choice:** (a).
- **Why:** it is cleaner. Phone and PC addresses don't mix, each device type can be managed separately, and only the phones receive the exchange's address (option 150). It costs no extra cabling, unlike (c).
- **Trade-offs:** every phone port needs its voice VLAN set correctly, and the break showed that one missing line silently kills one desk's phone. All traffic also goes through one router port (router-on-a-stick), so that port and that router are a single point of failure.
- **Why desk phones at all, when everyone has a mobile:** standard extension numbers that belong to the role, not the person; a more professional line for clients and suppliers; a separation between work and personal phones; and office features such as reception routing calls.
- **Revisit when:** Atlas has several routers or sites. Running a separate exchange in every router doesn't make sense, for the same reason as the mail servers in Phase 9. At that point Atlas would move to one central call system, on-premises or in the cloud, that all sites register with.
