# BuyVM DDoS protection: what $3/month per IP actually buys, what it won't stop at layer 7, and which VPS to attach it to (plus the provider switch the docs missed)

BuyVM sells DDoS-filtered IPv4 addresses at **$3.00 per month per IP**, and you can't buy one on its own: the address has to bind to a VPS you already have running with them. The published filtering capacity is **3,500 Gbps+ and 700 million packets per second**, pooled across every protected customer in a location rather than reserved for you, and the **99.9% uptime SLA excludes application-layer floods**.

Those numbers settle most of the pre-purchase questions. What they don't settle is whether the filtering handles your specific traffic, and that got harder to answer in late 2026. BuyVM confirmed in October 2026 that it moved its DDoS filtering from Path.net to Terabit.io around September 2026, while its wiki, sales pages and control panel were still describing the Path.net setup. Anyone buying today is buying into a migration that isn't finished.

> **Quick pick for most readers:** the smallest KVM slice that fits your workload (Slice 512 at $2.00/month, or Slice 1024 at $3.50/month if the game server needs the RAM) plus one $3.00/month protected IP. That's under $7/month total for a single filtered address. 👉 [Pick a KVM plan and add the protected IP at checkout](https://my.frantech.ca/aff.php?aff=7343)

## What the protection costs

Everything in this table comes from BuyVM's own DDoS page and wiki, both of which still name Path.net as the filtering provider.

| Item | Price | Conditions |
| --- | --- | --- |
| DDoS-protected IPv4 | **$3.00/month per IP** | Requires an active VPS in the same account; offered in every location BuyVM operates |
| Protection for your own IP block | **$50.00/month per /24** | Block must be no smaller than a /24 |
| Published filtering capacity | 3,500 Gbps+ / 700M pps | Pooled per location, shared by all protected customers |
| Uptime SLA | 99.9% | Does not cover downtime caused by application-layer floods |

The $3 is a recurring monthly add-on billed alongside the VPS, not a one-time fee, and one VPS can carry several protected IPs. Protected addresses are issued automatically when you place the order; account activation takes anywhere from five minutes to a few hours depending on the time of day.

At checkout the field is labelled **"Path.net DDoS Protection"** and asks how many protected IPs you want. Given the provider change, expect that label to be renamed at some point; the field itself is the one you want.

## The VPS you attach it to: full plan list

BuyVM's plan pages list three product families. For a game server, proxy or GRE relay, the KVM slices are the relevant ones; the OpenVZ entries are the cheapest legacy option, and BuyVM's own KVM page argues that full virtualization outperforms shared-kernel OpenVZ setups.

| Plan | RAM / CPU | Disk | Transfer | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Slice 512 | 512 MB / 1 vCPU | 10 GB SSD | Unmetered | $2.00/mo ($24/yr) | [Order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1 GB / 1 vCPU | 20 GB SSD | Unmetered | $3.50/mo | [Order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 2 GB / 1 vCPU | 40 GB SSD | Unmetered | $7.00/mo | [Order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 4096 | 4 GB | Not listed | Unmetered | $15.00/mo | [Order Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 128 | 128 MB / 1 vCPU | 15 GB | 500 GB | $2.08/mo ($25/yr) | [Order KVM 128](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 256 | 256 MB / 2 vCPU | 30 GB | 1 TB | $5.00/mo | [Order KVM 256](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 512 | 512 MB / 2 vCPU | 50 GB | 2 TB | $10.00/mo | [Order KVM 512](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 1024 | 1 GB / 4 vCPU | 100 GB | 5 TB | $20.00/mo | [Order KVM 1024](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 128 | 128 MB / 1 vCPU | 15 GB | 500 GB | $1.25/mo ($15/yr) | [Order OpenVZ 128](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 256 | 256 MB / 2 vCPU | 30 GB | 1 TB | $3.50/mo | [Order OpenVZ 256](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 512 | 512 MB / 2 vCPU | 50 GB | 2 TB | $5.95/mo | [Order OpenVZ 512](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 1024 | 1 GB / 4 vCPU | 100 GB | 5 TB | $12.95/mo | [Order OpenVZ 1024](https://my.frantech.ca/aff.php?aff=7343) |

Two things to know before you treat those prices as final. BuyVM restocks stock daily, and the order portal has been seen listing a given size at a higher monthly figure than the plan page (1 GB at $5.00 rather than $3.50, for example). Read the number on the checkout screen. There's also a separate storage line (Storage 250 at $7.00/month) that makes no sense for game traffic but is fine for backups.

Refunds are thin. Cancelling before your due date converts the unused part of the cycle into account credit rather than money back, and a pro-rata refund is described only for the case where BuyVM cancels a service itself. Don't buy planning to reverse it later.

## What the filtering actually blocks

BuyVM's protection page lists the flood types its filters handle: volumetric attacks, TCP floods, HTTP GET/POST floods, UDP floods and UDP fragmentation, XORDDOS, reflection and amplification attacks (NTP, DNS, Chargen, SSDP/UPnP, SNMP), plus resource-exhaustion traffic such as invalid port numbers, private-IP attacks, Slowloris and RUDY, HOIC/LOIC and SYN or spoofed-SYN floods. The wiki goes further with TCP FIN/RESET/ACK variants, malformed HTTP headers and SSL attacks, DNS request floods, SIP floods and a handful of named botnet families.

Layer 7 is where the caveats start. The application filters available on protected IPs cover TeamSpeak 3, OpenVPN over UDP, Half-Life 2 / Source servers, FiveM (marked BETA), RAKNET for Rust and Minecraft Bedrock/Geyser, and TCP SYNPROXY for arbitrary TCP applications. The wiki adds a line that doesn't appear on the sales page: **some filters require a support ticket to enable, specifically Minecraft and HTTP layer 7 protection.** Custom rules are possible in some cases if you can show what's getting through.

Firewall rules are configured per IP in Stallion under VPS → Networking → the gear icon next to the address → Configure DDOS Protection. There are two tabs, Firewall Rules and Application Filters. More specific rules take precedence over broader ones, and the recommended starting point is deny-all followed by explicit allows.

The capacity figure deserves one warning. BuyVM's KVM product page still displays "500+ Gbps" in the same block where the DDoS page claims 3,500 Gbps+. The DDoS page has a FAQ behind its number, so it's the one to quote, but the inconsistency tells you how carefully these pages are maintained.

## The provider switch: Path.net out, Terabit.io in, panel not caught up

This is the part that matters most if you're buying right now. In October 2026 a customer who had purchased a New York VPS with a protected IP on October 8 found **52 firewall rules and 48 application filters already sitting on the "new" address, with configuration dates going back to 2023 and 2024.** He had bought the box as a GRE relay for a Minecraft Bedrock server using the NetherNet protocol (WebRTC with ICE/STUN, DTLS, SCTP and TCP signalling), and wanted to know whether the existing RakNet filters would interfere. Seventeen days later he still had no answer, and his refund request had gone twelve days without acknowledgement.

The resolution, after he posted publicly, came from BuyVM's Francisco: the company had moved from Path.net to Terabit.io around September 2026, Stallion had not yet been updated to manage the new provider's firewall system, and what customers saw in the panel was the old Path.net rule set. He issued a full refund, supplied a free VPS through December 1, 2026, apologised, and confirmed that Terabit.io firewall management was being integrated into Stallion.

What that means in practice:

- The 3,500 Gbps+ / 700M pps figure was published against the Path.net setup. Terabit.io's capacity and filter list have not been published as a replacement, so don't assume the old application filter menu is still accurate.
- A newly assigned protected IP may inherit rules from previous customers. Log into Stallion and read them before you route traffic.
- The wiki still says "We use the Path Network" and the order field still says Path.net. Both are stale.

If your workload depends on a specific protocol, open a ticket before you order and ask directly whether that protocol is supported under the current provider. That's the question the October customer asked, and it's the one the documentation can't answer for you.

Once you have the IP, make it the primary address: Stallion → select the server → Networking → enable the protected IP and disable the unprotected one → choose the protected IP in the "Main IP Address" dropdown → Save Changes → reboot the VPS or restart networking → run `curl ipinfo.io` and confirm the protected address comes back. 👉 [Set up a KVM VPS with a protected IP](https://my.frantech.ca/aff.php?aff=7343)

## Support: the seventeen days, and what got it fixed

BuyVM's support is ticket-based and unmanaged, and its own pages disagree about the hours: one describes weekday coverage from 07:00 to 19:00 Pacific, another promises 24-hour staffing, and the terms describe weekend tickets being handled separately. Whichever applies, a 17-day silence on a technical question is not a schedule problem.

The October case ended well, and it's fair to say so: the refund was full, the replacement VPS went beyond what was asked for, and a company representative engaged personally once the issue was public. It's equally fair to say the delay itself shouldn't be smoothed over. A hosting provider that can't acknowledge a cancellation request for twelve days has a queue problem that a goodwill gesture doesn't fix.

Practical handling if you go ahead:

1. Open a ticket for anything protocol-specific before routing production traffic. Keep the timestamps.
2. Users in that thread reported that Discord gets answers faster than the ticket queue. Treat it as community experience rather than a published channel.
3. One commenter claimed that bumping a ticket pushes it to the back of the queue. Whether or not that's how the system works, a daily bump can't help and might hurt.
4. If a request goes unanswered past a couple of weeks, public escalation worked where the ticket didn't. A payment dispute is the last resort and ends the relationship.

👉 [Check current BuyVM plan availability](https://my.frantech.ca/aff.php?aff=7343)

## Which setup fits your case

**One Minecraft, Rust or FiveM server, single IP.** Slice 1024 at $3.50/month plus a $3.00 protected IP. The 1 GB slice is the realistic floor for a small modded server; Slice 512 works for a vanilla server with a handful of players or for a proxy in front of one.

**A GRE relay or proxy in front of a dedicated box elsewhere.** Same pairing, but open the ticket first. Relayed protocols are exactly where an undocumented filter can quietly eat your traffic, and the NetherNet example shows the panel won't tell you.

**You own a block of at least /24 and need it scrubbed.** $50/month per /24 on top of the VPS. Below /24 BuyVM won't take it.

**Your problem is HTTP floods against a web app.** The 99.9% SLA doesn't cover application-layer floods, and HTTP L7 filtering needs a ticket to enable. If a layer 7 outage is an existential risk for you, put a CDN or WAF in front and treat BuyVM's filtering as the layer 3/4 layer.

**You want the cheapest possible filtered IP.** This is where the $3 stands out. BuyVM's own comparison puts third-party scrubbing at $1,000+ per month with DNS changes and added latency, and dedicated mitigation hardware at $10,000+. For a hobby game server, the gap isn't close.

## FAQ

**Is $3 a month or a year?** Per month, per IP, recurring, billed on top of the VPS.

**Can I buy just the protected IP?** No. You need an active VPS in the same account to bind it to.

**How long until it works?** The IP is assigned when you order. Account activation runs from five minutes to a few hours.

**Will my IP get nullrouted during an attack?** Protected addresses are filtered instead. Unprotected ones typically aren't. BuyVM's own case study describes a Minecraft community hit with nearly 200 Gbps and 57.6 million packets per second that stayed online without lag or a nullroute, though that's vendor marketing, not an independent test.

**Is the 3.5 Tbps mine?** No. It's a shared pool per location, which is why the price is $3 rather than $1,000.

**Does the SLA cover my site going down under an HTTP flood?** No. Application-layer floods are explicitly excluded.

**Do I need a ticket to switch protection on?** Not for basic filtering. Some application filters, including Minecraft and HTTP layer 7, do require one.

## Before you order

Two checks decide whether this goes smoothly. First, confirm with support that the protocol you're actually running is supported under the current Terabit.io setup, because the filter list on the wiki predates the migration. Second, expect a protected IP that arrives with someone else's rules attached, and clear them in Stallion before you point DNS at it.

If both come back clean, the maths is simple: the cheapest slice that runs your workload plus $3.00 a month for a filtered address, with pooled multi-terabit capacity behind it and a layer 7 gap you plan around rather than discover. 👉 [Start with a BuyVM KVM plan and add DDoS protection](https://my.frantech.ca/aff.php?aff=7343)
