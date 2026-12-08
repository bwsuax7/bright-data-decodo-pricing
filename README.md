# Bright Data vs Decodo: Can You Even Get Approved for Bright Data Residential, What Does the $499 Plan Cost After the Discount Ends, and When Is Decodo the Better Buy? (Full Plan Table)

Bright Data lists residential proxies at $8/GB pay as you go, and its first monthly residential plan at $499 for 141 GB. Since July 7, 2026, new residential zones are sold only to registered companies that clear a human-reviewed KYC check, so a freelancer signing up with a personal email cannot buy the product at all. The lines most people can still use, ISP, datacenter and Web Unlocker, skip that check entirely.

Below: the full plan table, what the promotional pricing turns into at renewal, where the crossover sits between pay-as-you-go and the $499 commitment, and the situations where Decodo is the more sensible purchase.

> **Quick pick.** Registered company moving more than roughly 60 GB of residential traffic a month: the $499 / 141 GB plan is the cheapest residential route Bright Data sells. No company entity, or under 60 GB: stay on $8/GB pay as you go, or buy ISP, datacenter or Web Unlocker instead. 👉 [See Bright Data's current plans and pricing](https://get.brightdata.com/1i6720kvc3fm)

## Bright Data plans and prices

| Product / plan | What you get | Price | Billing | Purchase |
| --- | --- | --- | --- | --- |
| Residential, pay as you go | Pool claimed at 400M+ IPs, 195 countries, country to ZIP targeting | $8 per GB | Metered | [Get started](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, 141 GB | 141 GB included per month | $499/month (list math ≈ $7/GB, about $987) | Monthly, no rollover | [Get started](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, 332 GB | 332 GB included per month | $999/month (list math ≈ $6/GB, about $1,992) | Monthly, no rollover | [Get started](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, 798 GB | 798 GB included per month | $1,999/month (list math ≈ $5/GB, about $3,990) | Monthly, no rollover | [Get started](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, over 1 TB | Custom volume, custom rate | Quote | Contract | [Get started](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, shared IPs | 10 IPs up to 1,000 IPs, 100 GB fair use per IP per month | $14/month for 10, $900/month for 1,000 | Monthly | [Get started](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, dedicated IPs | 10 IPs up to 1,000 IPs | $22/month for 10, $1,300/month for 1,000 | Monthly | [Get started](https://get.brightdata.com/1i6720kvc3fm) |
| ISP, shared | 10 IPs up to 1,000, $1.80 per IP down to $1.30 | From $18/month for 10 IPs | Monthly | [Get started](https://get.brightdata.com/1i6720kvc3fm) |
| ISP, dedicated | 10 IPs up to 1,000, $3.50 per IP down to $2.50 | From $35/month for 10 IPs | Monthly | [Get started](https://get.brightdata.com/1i6720kvc3fm) |
| Web Unlocker | Billed per successful request | $1.50 per 1,000 successful requests | Metered on successes | [Get started](https://get.brightdata.com/1i6720kvc3fm) |

Two footnotes on that table. The figures in brackets are my arithmetic from the stated per-GB list rates, not numbers printed on the page. And the $499 / $999 / $1,999 column reflects a 50% first-three-months promotion that the residential page was displaying in November 2026; the page also showed the higher per-GB rates struck through, so plan on roughly double at renewal and read the checkout page before you commit.

## The part that decides everything: the residential KYC check

Residential access at Bright Data is not self-serve anymore. You sign up on behalf of a registered company, verify a corporate email domain, and then submit a KYC form covering your use case and your company registration documents. Accounts on Gmail, Outlook or iCloud are not eligible, and personal projects are not approved. The compliance team reviews every application by hand; approval is never automatic, instant or self-serve. As part of verification they may ask for a government-issued ID from the contact person, and they may request a video call, which is mandatory once requested.

The scope of the approval is the second half of the story. Traffic to domains outside your declared use case comes back as "Access denied", and government sites are blocked across the network regardless of what you wrote on the form. If your scraper wanders onto a target you did not list, it fails rather than quietly succeeding.

The rule covers every residential type for zones created after July 7, 2026: shared rotating IPv4, the IPv4 and IPv6 mega pool, IPv6, and dedicated residential. Zones created on or before that date were retired in two waves, on November 16 and November 30, 2026, with account administrators notified in advance. KYC-verified customers were not phased out, and existing users were offered a quick switch to ISP proxies from the control panel.

What this leaves open is the useful part. ISP proxies, datacenter proxies and the Web Unlocker API do not require residential KYC. A two-person team without a registered entity can still run a full scraping stack on datacenter IPs plus a per-success unblocking API, with no paperwork and no waiting on a compliance review. 👉 [Check the plan prices and start the application](https://get.brightdata.com/1i6720kvc3fm)

## What the $499 plan really costs

The gap between pay-as-you-go and the first monthly plan is the number to plan around. At $8/GB, $499 buys you about 62 GB of metered traffic. So the crossover is roughly 62 GB per month: below it, pay as you go is cheaper and more flexible; above it, the 141 GB plan wins on unit price.

The catch sits in the discount terms. During the promotion the effective rate on the 141 GB plan works out to about $3.54/GB ($499 ÷ 141). At the undiscounted $7/GB list rate the same 141 GB comes to roughly $987, so the second quarter of your subscription is close to twice the first. Unused gigabytes do not roll over either: a $499 plan that you only push 50 GB through still costs $499.

Put that next to Decodo's residential ladder for a reality check. Decodo charges $4/GB pay as you go, sells a 3 GB plan at $11.25, and its 100 GB plan is $275, which is $2.75/GB, with enterprise tiers from $2.50/GB at 250 GB down to $2/GB at 1 TB. At a 100 GB monthly workload you are comparing $275 against $499 for 141 GB, and against roughly $987 once the Bright Data promotion ends. That gap holds at every published tier in the low hundreds of dollars.

There is also nothing between the two ends of Bright Data's residential catalogue. You either meter at $8/GB or you commit to $499. A team burning 80 GB a month has to overbuy by 61 GB, and a team burning 30 GB has no reason to commit at all. If your volumes fluctuate, that missing middle rung is the most expensive thing in this comparison.

Bright Data advertises a free trial and matches a first deposit up to $500, which softens the entry cost a little. Residential traffic still waits for the KYC review, so the trial does not get you onto the residential network any faster.

## Web Unlocker is where the pricing model changes

Bright Data charges the Unlocker at $1.50 per 1,000 successful requests, not per gigabyte. Against an $8.50/GB effective rate, that works out to a break-even of roughly 176 KB per response. Pages heavier than that are cheaper on per-success billing; lighter ones are cheaper on bandwidth.

The structural advantage is what happens when a request fails. Under per-GB billing, a blocked page still consumes traffic, so a 25% failure rate functions as a 25% surcharge on everything you do buy. Under per-success billing, failures cost nothing. If your targets sit behind aggressive anti-bot systems and a large share of your requests come back empty, that difference usually outweighs the headline rate. 👉 [Open the Web Unlocker pricing](https://get.brightdata.com/1i6720kvc3fm)

One limitation worth knowing before you build around it: Google search results cannot be scraped through the proxy networks. Residential traffic to Google gets routed through Bright Data's own servers instead of the peer, and datacenter or ISP requests are refused with a 403 telling you to use the SERP API. Budget for that product separately.

## How the two providers actually differ

| Dimension | Bright Data | Decodo |
| --- | --- | --- |
| Residential pool (vendor claim) | 400M+ IPs, described as a monthly count | 115M+, 195+ locations |
| Datacenter pool | 1.3M+ IPs (vendor claim) | 500K+ IPs, 400K in the US |
| Mobile proxies | Reported discontinued April 2026, confirm before buying | 10M+ IPs, 160+ locations |
| Sticky sessions | Held while active, 5-minute idle timeout | 1 to 1,440 minutes, default 10, about 60 seconds idle |
| Session ID format | Letters and digits only | Any string |
| Geo-targeting | Country, state, city, ZIP, ASN | Continent, country, state, city, ZIP, ASN |
| SOCKS5 | Through Proxy Manager | Single gateway, targeting set in the username |
| Cryptocurrency | Not accepted | Accepted |
| Trial | Free trial, no residential before KYC | 3 days / 100 MB, or 14-day refund |
| Who can buy residential | Verified registered companies only | Individuals and companies, self-serve |

A few notes on reading that table. The 400M figure is Bright Data's own monthly count, not a number anyone can independently verify as simultaneously live IPs, and the same caveat applies to Decodo's 115M. Bright Data's mobile line is contested in the sources: one October 2026 comparison reports the product was shut down in April 2026 and that reviews still listing a Bright Data mobile pool are out of date, while another September 2026 write-up still describes 7M+ mobile IPs. Treat mobile as unavailable until you confirm it on your own account.

On third-party testing, Proxyway's 2026 market research did not include Bright Data. Any "2026 success rate" you see attached to Bright Data, including figures published on competitor comparison pages, is not from that study. PCMag's March 2026 comparison gave both providers four stars and picked Decodo as the better value for small and mid-sized businesses, while noting Bright Data's edge in datacenter and residential coverage.

The session behaviour matters more than it looks. Bright Data holds a session while requests are active and drops it after five minutes of idleness; Decodo's default is ten minutes with a roughly 60-second idle cut-off. If your workflow pauses between steps, Bright Data keeps the same exit IP for longer. Their `-const` flag also returns a 502 when a session dies instead of silently handing you a different IP, which is useful when a session breaking mid-flow would corrupt results.

## When Bright Data is the wrong purchase

Four cases where it simply does not fit.

You are an individual with a personal project. Residential access will not be approved, and no amount of budget changes that. You are working with a monthly budget in the low hundreds of dollars and need residential specifically. The $499 floor and the 62 GB crossover mean the arithmetic never works. You need mobile IPs. Check availability first, and assume you will not have them. You want to start small and scale up one rung at a time. There is no rung between metered traffic and $499.

For the first and fourth cases, Decodo's self-serve residential ladder from 3 GB at $11.25 upward covers the small end that Bright Data no longer sells. For the second case, Bright Data's own ISP and datacenter lines start at $18 and $14 a month for 10 IPs, which is a realistic place to begin if you want to stay on the platform. And if your problem is anti-bot blocking rather than IP variety, the Web Unlocker's per-success billing sidesteps the budget issue entirely.

## The rules I would apply

Registered company, residential traffic above about 60 GB a month, targets that need real consumer IPs: take the 141 GB plan and verify the promotional rate at checkout. Registered company, unpredictable volumes: stay on $8/GB pay as you go, because overbuying 60 GB you do not use costs more than the unit discount saves. No registered entity, or a budget under a few hundred dollars: ISP or datacenter proxies and the Web Unlocker, which need no KYC. Heavy anti-bot targets with page weights above roughly 176 KB: price the job through the Unlocker before you price it through residential bandwidth.

Two things to confirm before you enter card details. Whether the first-three-months discount is still live, since the page was showing it in November 2026 and renewal reverts to roughly double. And whether your stated use case and company documents will pass the compliance review, because residential traffic will not flow until they do.

👉 [Start with Bright Data and confirm the current promotion at checkout](https://get.brightdata.com/1i6720kvc3fm)
