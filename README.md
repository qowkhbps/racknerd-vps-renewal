# Is RackNerd Legit? What the $21.99/Year VPS Really Includes, Whether Renewals Stay Cheap, and When You Shouldn't Buy (Full Plan Table)

RackNerd is a real hosting company. It operates as RackNerd LLC, registered in Delaware with an office in California, sells KVM VPS out of roughly 20 datacenter locations across North America, Europe and Asia, and its annual specials start at $21.99/year with the same rate applied on every renewal for as long as you keep the server.

The part that needs a warning label is the money. Refunds are not provided by default, and a documented dispute from November 2026 shows how far that policy gets stretched when a server is technically fine but unusable from where you sit. Below: the current plan table, the renewal math, the refund case in detail, who should walk away, and the one legal controversy you'll find on Reddit with both sides quoted.

## Quick pick before you read the rest

- **Most people asking "is RackNerd legit" just want a cheap box for a proxy, VPN endpoint, bot or small site.** Take the 1 GB special at $21.99/year. Going bigger buys RAM you won't use.
- **Running Docker with a few services, n8n, Coolify, Ollama or LibreChat?** 4 GB at $59.99/year is the practical floor for most self-hosted AI tooling.
- **Need monthly billing because you're not sure yet?** The standard line has KVM-1GB at $17.99/month, which is a completely different product tier from the specials.

👉 [See the current RackNerd VPS specials and pricing](https://my.racknerd.com/aff.php?aff=22782&rp=/store/special-promos)

## All current plans, side by side

RackNerd runs two separate VPS lines and mixing them up is the most common buying mistake. The specials are annual-only promotional plans with a lifetime price lock. The standard KVM line has conventional pricing and monthly billing, and the price lock doesn't apply.

| Plan | RAM and typical use | Price | Billing | Order |
| --- | --- | --- | --- | --- |
| 1 GB Special | Personal proxy, VPN endpoint, status page, small bot, DNS, learning Linux | $21.99/yr | Annual | [ Order the 1 GB special](https://my.racknerd.com/aff.php?aff=22782&rp=/store/special-promos) |
| 2 GB Special | Small websites, a couple of lightweight services, n8n or Coolify, low-traffic WordPress or CloudPanel | $35.99/yr | Annual | [ Order the 2 GB special](https://my.racknerd.com/aff.php?aff=22782&rp=/store/special-promos) |
| 4 GB Special | Docker multi-service stacks, AnythingLLM, Ollama, LibreChat, Hermes Agent | $59.99/yr | Annual | [ Order the 4 GB special](https://my.racknerd.com/aff.php?aff=22782&rp=/store/special-promos) |
| 6 GB Special | Six cores, concurrent containers, small game server, CI jobs | $89.99/yr | Annual | [ Order the 6 GB special](https://my.racknerd.com/aff.php?aff=22782&rp=/store/special-promos) |
| 8 GB Special | OpenClaw's stated minimum, media-heavy sites, 12 TB+ monthly traffic | $119.99/yr | Annual | [ Order the 8 GB special](https://my.racknerd.com/aff.php?aff=22782&rp=/store/special-promos) |
| KVM-512MB (standard) | Half the RAM of the 1 GB special and roughly a sixth of the bandwidth | $26.99/yr | Annual | [ Check the standard KVM line](https://my.racknerd.com/aff.php?aff=22782) |
| KVM-1GB (standard) | Same RAM class as the cheapest special, but monthly billing available | $17.99/mo | Monthly, quarterly, semi-annual, annual | [ Check the standard KVM line](https://my.racknerd.com/aff.php?aff=22782) |

Every special includes KVM virtualization, full root access, one dedicated IPv4, a 1 Gbps port and SSD storage in RAID-10, deployed minutes after payment. All of it is unmanaged: RackNerd handles the platform and the network around the clock, you handle the OS, patches, firewall, applications and backups. A control panel called ctrl ships with the specials and covers reboots, OS reinstalls, an HTML5 VNC console, one-click app installs and firewall rules.

## The company behind the invoice

For a "is this a scam" question, the useful checks are corporate identity, payment rails and how the account gets verified.

The terms name RackNerd LLC, registered in Delaware, with a California office. Signup asks for a first and last name, email address, phone number and billing address. No identity documents appear anywhere in the terms or documentation, which is why NoKYC Score rates it KYC level 1 of 4 and gives it 5.8/10 for privacy and 5.5/10 for safety, with no recorded incidents. The same review notes that "no incidents on record" is not proof of safety, only an empty file.

Payment methods are cards, PayPal, Alipay, wire transfer, and six cryptocurrencies: BTC, BCH, LTC, ETH, USDT and USDC. Monero is not accepted, so anyone who needs that particular rail should look elsewhere. Alipay support matters for buyers in mainland China who don't want a card on file.

Beyond VPS, the company sells shared hosting, dedicated servers, colocation, private cloud, DRaaS and DDoS mitigation. The infrastructure claim of around 20 datacenter locations is consistent across the vendor's own pages, though one page also says "25+ locations" in passing; treat 20 as the figure to plan around.

## The price is real, and so is the renewal quote

Specials renew at the price you signed up at. RackNerd's own FAQ puts it plainly: specials are "lifetime recurring — you can renew at the same rate for as long as you decide to keep the service." Year one on the 1 GB plan is $21.99, year five is $21.99, and the five-year total is $109.95.

Two caveats keep that from being a free lunch. Promo codes apply to new orders only and cannot be applied to renewal invoices, so discounts don't stack over time. And the price lock belongs to the specials alone; the standard KVM line is priced on normal terms, which is why KVM-1GB at $17.99/month works out to $215.88 over a year for the same RAM class.

The standard line also produces the oddest comparison on the site: KVM-512MB at $26.99/year costs more than the 1 GB special at $21.99/year while giving you half the memory and about a sixth of the bandwidth. Buy from the specials page unless monthly billing is the specific thing you need.

One number to ignore is the "$2.24/month" on the homepage. That's a starting-price figure computed on a different basis from the specials, and quoting it as the specials price misleads people into expecting a monthly plan that doesn't exist at that rate.

For reference, the Black Friday 2025 batch was the cheapest run ever seen: 1 GB at $10.60/year, 2.5 GB at $18.66, 4 GB at $29.98, 6 GB at $44.98 and 8 GB at $62.49. All of it sold out, restock dates aren't announced, and those plans also renew at their purchase price for life. Today's $21.99 entry plan costs about $11 more in year one than last November's doorbuster, with more traffic attached.

## Refunds: the part that decides it for most people

The terms say refunds are not provided by default once payment is received, on the reasoning that provisioning already incurs cost. That's a one-line policy with a long tail, and the clearest illustration is a Trustpilot review posted in November 2026.

A buyer in China on China Unicom bought three Black Friday 1 GB KVM VPS in Los Angeles, San Jose and Seattle for $47.94 total on 20 November 2026, intending to run a personal VPN. The servers themselves performed to spec with full outbound speed. The route didn't: he measured 75% packet loss to Los Angeles on the evening of purchase and 93% by 22 November, with the three nodes taking turns timing out, and a packet capture on 24 November showed VPN handshake replies dying on the return path.

On 27 November, at evening peak, on a direct connection with no VPN, his MTR results were 59.4% loss at the Los Angeles destination (1,628 packets over 27 minutes), 57.3% to Seattle and 6.2% to San Jose. The first hops, his home network and his ISP's local network, showed 0.0% loss in all three tests, and his existing US provider ran at 48 Mbps from the same connection at the same hours.

He asked for a refund and was offered prorated store credit, then asked for MTR tests, which he ran. RackNerd's replies attributed the loss to a submarine cable repair, then to "the China side" and the national firewall, and characterised route quality as "not a service defect." After four rounds the answer was that the refund policy stood, with store credit, an IP change or a migration offered instead, none of which fixes transit, and no guarantee of improvement.

When the case reached management, the reply suggested the refund request was not made in good faith because it came "after more than a week of use." The buyer disputes that with the provider's own traffic data: he stopped using the servers on 24 November and requested the refund on 26 November, six days after purchase, and after 24 November each server carried only a few tens of MB a day. He asked for the remark to be withdrawn and says he received no reply.

RackNerd's public response to the same review points out that each location has a public looking glass so buyers can test routing before ordering, that a free IPv4 change is offered when the GFW affects a specific address, and that store credit or migration was offered in this case. Other commenters noted that cross-border packet loss from China Unicom at peak hours is a known outcome of filtering and congestion, outside any international host's control, and that the server's outbound speed being normal indicates the bottleneck sits on the path into China.

The policy isn't uniformly applied in the worst direction. A customer who forgot to disable auto-renewal got a courtesy refund after contacting support and sales. Others report the opposite: one Reddit user says a server "went offline within a day after purchase," the cancellation went through, and the refund was denied. Another writes flatly that "they don't offer refunds, even if you just paid."

👉 [Check the current specials before you commit to a billing term](https://my.racknerd.com/aff.php?aff=22782&rp=/store/special-promos)

## Network, uptime and the oversold question

Uptime reports split along the same line as everything else here: fine for the money, not fine for anything you'd put a status page SLA on.

One Reddit user has run a VPS for two years at 98.99% uptime and calls that acceptable for a $54/year box that isn't production, which works out to under four days of downtime across the year. Another user reports zero downtime on a 2023 Black Friday plan. A third describes the same class of machine as "slow as molasses, obviously being oversold," with high CPU steal, while still saying the special pricing is hard to beat. Two outages in July 2026 affected one customer's sites, and there's no SLA cushion at this price.

Throughput varies by location and by hour. A Dallas user gets roughly 500 Mbps up and down against a 1 Gbps port and is satisfied with it for the annual price. Strasbourg (native French IP, unlocks Netflix FR, Prime Video FR and ChatGPT) averages about 200 ms from China Unicom, respectable for Western Europe, with China Mobile performing much worse.

For buyers in mainland China, the risk is concentrated in peak hours to Los Angeles and Seattle, exactly the case above: 57% to 75% loss measured at the destination while the first hops were clean. If your use case depends on that path, test it with the looking glass for your target location before paying, and assume you will not get money back if the route turns out bad.

## Support: fast on tickets, thin on hard problems

Ticket responses are quick. Users compare RackNerd's typical 30-minute reply to OVH taking a week, and rDNS changes, port openings and IPv6 activation get handled in minutes, with several reviewers naming individual staff (Luka, Anthony, Mate) for doing so. A customer who needed a custom ISO mounted got a fast response through a ticket. Of 44 Trustpilot reviews, fast and polite support is the most repeated compliment.

Complex technical problems are where it thins out. Reviewers describe support falling short on harder issues, with frustrating experiences and lost data, and communication going slow at critical moments. One Reddit summary is blunt: "The only thing missing is support. They simply don't provide that for the price you pay."

That's the product definition rather than a failure of it. Budget VPS is unmanaged by default, and RackNerd states that managed solutions exist on the bare metal line and that its shared and reseller products carry industry-standard support. If you need someone to fix your stack at 3 a.m., this is the wrong invoice to be holding.

## Where it goes wrong: email, DMCA, backups

**Sending email from a shared IP is a trap.** One reviewer's IP kept landing on blacklists, RackNerd's position was that mail routes through Mailchannels and blacklisting "doesn't matter," and his clients' mail bounced in the meantime. He only got a dedicated IP offer after threatening to cancel, with no refund. If your project sends transactional or marketing mail, plan on an external relay. A Reddit user running a mail server happily does exactly that, relaying outbound through Amazon SES.

**DMCA complaints get a blunt response.** A 2026 reviewer summarised it as "DMCA report = Service Disconnected," with the server offline after a complaint and questions asked later. Anything that attracts takedowns (streaming, certain proxies, mirror sites) should assume minimal due process.

**There are no automated backups on VPS.** A Reddit user puts it as "you're on your own there" and describes migrating a VM with clonezilla from a home NAS. Automated backups with JetBackup exist on shared and reseller hosting as a best-effort courtesy, not on the VPS line.

Two more limits live in the terms: nested virtualization (running VMs or a hypervisor inside your KVM VPS) requires written approval, and crypto mining is prohibited. Docker, LXC, Kubernetes and other container workloads are explicitly fine. IPv6 isn't available everywhere by default; Los Angeles and France locations hand out free IPv6 addresses on request via ticket, and users report the same for Toronto and Strasbourg.

## The founder controversy, in one paragraph

Reddit threads about production use often cite a criminal case involving the owner, filed under case number BA502796 in Los Angeles: four counts of grand theft and one count of embezzlement, with roughly $600,000 alleged. The owner's public reply states that four of the five charges were fully dismissed, that the remaining charge is a misdemeanor, that the case never reached a preliminary trial, trial or jury, that he agreed to a "no contest" (nolo contendere) settlement to end a matter that had dragged on for years, and that the restitution figure quoted publicly was the gross amount across multiple defendants and has been fully paid. Both accounts are on the record; nothing in the public filings I could verify resolves them further.

## FAQ

**Is RackNerd a scam?**
No. It's a registered US company with a decade-plus operating history in budget hosting, real datacenter presence, working payment rails including Alipay and crypto, and thousands of delivered VPS. The complaints are about refunds, network paths and support depth, not about servers that never arrive.

**Will my renewal price go up?**
On the specials, no. RackNerd's FAQ states they are lifetime recurring at the same rate, so $21.99 stays $21.99. Promo codes can't be applied to renewal invoices, and the standard KVM line doesn't carry the same guarantee.

**Can I get a refund if it doesn't work out?**
Not by default. The terms say refunds aren't provided once payment is received, and the documented November 2026 case ended with store credit, an IP change or a migration rather than money back. Courtesy refunds do happen, but they're discretionary.

**Does it work from mainland China?**
Sometimes, at some hours, from some provinces. Strasbourg averages around 200 ms to China Unicom. Los Angeles and Seattle showed 57% to 75% packet loss at evening peak in a November 2026 test, and RackNerd classified route quality as not a service defect, so no refund followed. Test with the location's looking glass first.

**What can the 1 GB plan actually run?**
A personal proxy, a VPN endpoint, a status page, a small bot, a DNS server, or a Linux sandbox for learning. Not WordPress with plugins, not a Docker stack with a database and an AI model. 2 GB handles a low-traffic site; AI tooling generally wants 4 GB.

## Which plan to buy, and one thing to do first

Match the plan to the job, not to the sale price:

- Proxy, VPN endpoint, monitoring, bot, DNS → 1 GB at $21.99/year.
- WordPress, CloudPanel, n8n, Coolify, a couple of small services → 2 GB at $35.99/year, the best value ratio in the lineup.
- Docker stacks, Ollama, AnythingLLM, LibreChat, Hermes Agent → 4 GB at $59.99/year minimum.
- OpenClaw specifically → 8 GB, since that's its stated floor.
- Unsure, or need to pay monthly → start on the standard KVM-1GB at $17.99/month and move to a special once you know the location works.

Before paying for anything annual, open the looking glass for your target datacenter and run an MTR from your own connection during your real usage hours, especially if you're connecting from China at night. The one-year commitment is cheap, the no-refund policy is not forgiving, and a route that looks fine at noon can be unusable at 9 p.m.

👉 [Browse RackNerd's current VPS specials and pick a location](https://my.racknerd.com/aff.php?aff=22782&rp=/store/special-promos)
