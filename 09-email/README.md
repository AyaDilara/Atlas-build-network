# Phase 9 — E-mail between Atlas and Delta Instal

After the acquisition in Phase 4, Atlas and Delta Instal staff need to e-mail each other. Each company keeps its own domain and mail server: **atlasbuild.ro** at Atlas HQ and **deltainstal.ro** at Delta. The Atlas server also runs DNS, so the mail servers can find each other by name.

![Topology](screenshots/01-topology.png)

## Ticket

**Business need:** e-mail between the two companies, Atlas and Delta Instal, from any employee's laptop.

**Requirements**
- The DNS server knows every mail domain (`atlasbuild.ro` and `deltainstal.ro`).
- Each company's mail server runs both sending (SMTP) and mailbox pick-up (POP3), with its employees' accounts.
- Each laptop has its mail account configured.

**Definition of done**
- A mail sent from an Atlas laptop to a Delta laptop is delivered and read, and the reply makes it back.

## Design

Addressing plan:
- Atlas HQ LAN: `192.168.1.0/24` (HQ-R1 `.1`, HQ-MAIL `.2`, HQ-LAPTOP1 `.3`)
- Atlas – Delta link: `10.0.0.0/8` (HQ-R1 `10.0.0.1`, DI-R1 `10.0.0.2`)
- Delta Instal LAN: `192.168.5.0/24` (DI-R1 `.1`, DI-MAIL `.2`, DI-LAPTOP1 `.3`)

Routing: one static route on each router towards the other side.

Services:
- **HQ-MAIL**: mail for `atlasbuild.ro` (user `dan`), plus the DNS server for everyone, with A records `atlasbuild.ro → 192.168.1.2` and `deltainstal.ro → 192.168.5.2`.
- **DI-MAIL**: mail for `deltainstal.ro` (user `ana`).
- Every device uses `192.168.1.2` as its DNS server.

![DNS records on HQ-MAIL](screenshots/02-hq-mail-dns.png)

![Mail server for atlasbuild.ro](screenshots/03-hq-mail-email.png)

![Mail server for deltainstal.ro](screenshots/04-di-mail-email.png)

Full configs: [`configs/HQ-R1.cfg`](configs/HQ-R1.cfg), [`configs/DI-R1.cfg`](configs/DI-R1.cfg). The mail and DNS services are set from each server's menu; screenshots 02–04 are their configuration.

## How a mail travels

E-mail works like the post:
- The **domain** (`atlasbuild.ro`) is the post office; `dan@atlasbuild.ro` is Dan's mailbox there.
- **SMTP** is sending: the laptop hands the mail to its own server, and servers pass mail to each other.
- **POP3** is pick-up: pressing "Receive" collects the mail from your mailbox. It needs your password; sending to someone does not.

When Dan writes to Ana:
1. HQ-LAPTOP1 hands the mail to `atlasbuild.ro` (SMTP).
2. HQ-MAIL sees the recipient is at `deltainstal.ro`, asks DNS where that is, and passes the mail to DI-MAIL (SMTP).
3. DI-MAIL drops it in Ana's mailbox.
4. Ana presses Receive, and DI-LAPTOP1 picks it up (POP3).

![Dan writes to Ana](screenshots/05-dan-composes-to-ana.png)

![Ana reads it](screenshots/06-ana-reads-mail.png)

![Ana replies](screenshots/07-ana-replies.png)

![Dan receives Ana's reply](screenshots/08-dan-receives-reply.png)

## Prediction vs result

- Before anything is sent, Ana's inbox is empty. Correct.
- Dan can send to Ana without her password, because the password is only for pick-up (POP3), not for sending (SMTP). Correct.
- Without the `deltainstal.ro` DNS record, I predicted Dan would see no error (his laptop still reaches his own server) but the mail would never reach Ana. Correct, and it was worse than expected: the mail was lost for good (see below).
- I predicted Ana → Dan would still work, because `atlasbuild.ro` is still in DNS. **Wrong.** Ana's laptop finds its *own* server by the name `deltainstal.ro` too, so it could not send anything at all.

## Break it: DNS forgets deltainstal.ro

- **Fault:** removed the `deltainstal.ro` record from the DNS on HQ-MAIL.

![DNS without deltainstal.ro](screenshots/09-break-dns-without-deltainstal.png)

**Dan → Ana ("Test 2"):** Dan's laptop sent it with no error: it only needs `atlasbuild.ro`, which was still in DNS. But HQ-MAIL could not find `deltainstal.ro`, so it could not pass the mail on. Ana never received it, not even after the fix: the mail was lost silently.

![Dan sends Test 2, no error](screenshots/10-break-dan-sends-test2.png)

![Ana's inbox: no Test 2](screenshots/11-break-ana-inbox-no-test2.png)

**Ana → Dan ("Test 3"):** an immediate error on Ana's laptop: "Cannot find the outgoing email server". Her laptop is configured to use `deltainstal.ro` as its server, finds that name through the same DNS, and the record was gone. The mail never left her laptop.

![Ana writes Test 3](screenshots/12-break-ana-composes-test3.png)

![Ana's laptop cannot find its own server](screenshots/13-break-ana-cannot-find-server.png)

- **Fix:** re-added `deltainstal.ro → 192.168.5.2`. Dan's next mail ("Test 4") reached Ana, and her laptop's status line shows the whole mechanism: it resolved `deltainstal.ro` through the DNS server `192.168.1.2`, got `192.168.5.2`, then picked up the mail.

![DNS record restored](screenshots/14-fixed-dns-restored.png)

![Dan sends Test 4](screenshots/15-fixed-dan-sends-test4.png)

![Ana receives Test 4; the status line shows the DNS lookup](screenshots/16-fixed-ana-receives-test4.png)

- **Lessons:**
  - One missing DNS record broke Delta's mail in **both** directions, not one: everyone uses names, including Delta's own laptops to reach their own server.
  - The two failures looked completely different. Ana got a clear error; Dan got nothing, and his mail simply vanished. The silent failure is the dangerous one, because nobody knows to fix it.
  - E-mail depends on DNS twice: laptops use it to find their own server, and servers use it to find each other.

## Decision record

- **Context:** Atlas has acquired Delta Instal; both companies have their own mail domain and server.
- **Options:**
  - (a) each company keeps its own server and domain, linked through DNS
  - (b) all Delta staff move to `atlasbuild.ro` on one server
  - (c) an external mail provider for everyone
- **Choice:** (a).
- **Why:** direct communication right away, with no time lost and no risk of errors from changing servers or domains during the acquisition.
- **Trade-offs:** every domain must be in the DNS server for everyone to receive mail, and a missing record is dangerous because the failed delivery is not reported to the sender: Test 2 vanished without any error on Dan's side.
- **Revisit when:** the more important parts of the acquisition are settled. E-mail is not the biggest problem in an acquisition. Once a single company identity matters, migrate gradually: run both domains side by side for a while, then retire `deltainstal.ro`.
