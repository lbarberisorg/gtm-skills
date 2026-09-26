# GTM proxies

Used at Stage 7. Contents:
1. D1: sizing a sales team from LinkedIn (the outbound proxy)
2. D1: reading the numbers
3. D2: proxies for every other channel
4. Turning observations into D3 levels
5. Where to look (tool routes)

Every number found here is a public estimate. Tag it with its source and treat headcounts as ranges.

---

## 1. D1: sizing a sales team from LinkedIn

The size, mix and trend of a company's sales team is the best public signal of how much it relies on outbound and sales-led selling. Companies staff what pays back.

Steps, in order. Rows: the steps. Columns: step, what to measure, how.

| Step | What to measure | How |
|---|---|---|
| 1 | Total headcount | LinkedIn company page employee count, or the Sales Navigator account page |
| 2 | Sales roles | Search the titles below on the company's People tab, or in Sales Navigator or Apollo with current company plus the Sales and Business Development functions |
| 3 | Role mix | Split into the role groups below. The mix says more than the total |
| 4 | Where sales staff sit | Count by location. Where sellers sit is where the company actively sells, whatever the website says |
| 5 | 12-month trend | Sales Navigator account insights show headcount growth by function. Without it, compare with an older count or use step 6 as the trend signal |
| 6 | Open sales roles | Careers page and LinkedIn Jobs. What they hire for next is what they are scaling |
| 7 | Stack confirmation | Outreach, Salesloft, Apollo, Lemlist, Instantly or Gong in BuiltWith or named in job ads confirms an outbound motion |

Title search strings. Rows: role groups. Columns: role group, titles to search, what the group tells you.

| Role group | Titles to search | What it tells you |
|---|---|---|
| SDR / BDR | "SDR", "BDR", "Sales Development", "Business Development Representative", "Lead Generation" | The outbound engine. Their presence is the strongest outbound signal |
| AE | "Account Executive", "Sales Executive", "Sales Manager" (individual contributor) | Closing capacity, for inbound or outbound pipeline |
| Account management | "Account Manager", "Customer Success Manager", "Key Account" | Expansion and retention motion |
| Partner or channel | "Partner Manager", "Partnerships", "Channel Manager", "Alliances" | Partner-led distribution |
| Field and enterprise | "Enterprise Account Executive", "Strategic Accounts", "Regional Sales Director" | High ACV, ABM and events |
| Sales leadership | "Head of Sales", "VP Sales", "Sales Director", "CRO" | Maturity of the sales function |

Sales Navigator boolean for the title filter (adjust to the market's language):

```text
("SDR" OR "BDR" OR "Sales Development" OR "Business Development Representative" OR "Account Executive" OR "Sales Executive" OR "Account Manager" OR "Partner Manager" OR "Partnerships" OR "Channel Manager" OR "Head of Sales" OR "VP Sales" OR "Sales Director")
```

"Business Development" alone is ambiguous: at some companies it means partnerships, at others outbound. Open three profiles to check before counting.

In non-English markets, add local titles (for example "Vertriebsmitarbeiter", "Commerciale", "Responsable commercial", "Ejecutivo de ventas").

---

## 2. D1: reading the numbers

Rules of thumb. Confirm each with a second proxy from section 3. Rows: signals. Columns: the signal, what it usually means, and the second proxy to check.

| Signal | Usually means | Confirm with |
|---|---|---|
| 3 or more SDRs or BDRs | Outbound is a core channel and pays back well enough to staff | Sequencing tools in stack, open SDR roles |
| AEs but no SDRs | Inbound-led, or AEs prospect for themselves | Paid search, SEO and PLG proxies |
| Sales roles above roughly 25% of headcount | Sales-led company, usually high ACV | Pricing hidden behind "Contact us" |
| 0 or 1 sales roles, large product and marketing team | PLG or marketing-led | Free tier, "Start free" CTA, organic traffic |
| Partner or channel managers on the team | Partner-led distribution | Partner directory and tiers on the site |
| Sales team growing over 12 months | The sales motion is paying back | Open sales roles |
| Sales team shrinking over 12 months | The sales motion is not paying back, or the company is cutting costs | News, layoffs, funding status, before concluding |
| Sales staff concentrated in one country | That country is their real market | Local logos and local-language site |

Caveats. LinkedIn under-counts some markets and roles (blue-collar teams, China, parts of MENA and Latin America), titles vary between companies, and former staff do not always update profiles. Report counts as ranges when the gap could change the read, and never present them as exact.

---

## 3. D2: proxies for every other channel

Rows: channels, plus two cross-channel checks (traffic mix and hiring). Columns: the proxy, where to measure it, the signal that it works for them, and the signal that it does not.

| Channel | Proxy | Where to measure | Signal it works | Signal it does not |
|---|---|---|---|---|
| Outbound | Sales roles, SDR share, sequencing tools | LinkedIn, Sales Navigator, Apollo, BuiltWith | SDR team growing, SDR roles open | Sales team shrinking, SDR roles no longer posted |
| Paid social | Active ads and how long each has run | Meta Ad Library, LinkedIn Ad Library, TikTok Creative Center | Many active ads, several running 60+ days (long runners usually pay back) | Ads switched off within 2 weeks, bursts followed by silence |
| Paid search | Ads on category and competitor keywords | Google Ads Transparency Center, live searches, Ahrefs paid keywords | Always present on high-intent terms | Absent, or on and off |
| SEO | Organic traffic, non-branded keywords, top pages | Ahrefs, Similarweb | Traffic rising, non-branded pages among top pages | Traffic falling, blog quiet for 6+ months |
| AI search | How often they are named in AI answers to category prompts | Manual prompts in ChatGPT, Perplexity and Gemini; Rank Prompt | Named in most answers, cited from their own pages | Not named, or named with outdated facts |
| Traffic mix (cross-channel) | Share of visits from direct, search, social, referral and paid | Similarweb | The largest source shows the channel they depend on | Heavy paid share while total traffic stays flat |
| Content and founder social | Followers, posting rhythm, who engages | LinkedIn, X, YouTube | Weekly posts, comments from target titles | Irregular posts, engagement only from peers |
| Creators | Creator collaborations and discount codes | Favikon; brand and hashtag search on Instagram and TikTok | The same creators hired again and again | One-off posts never repeated |
| Affiliate and referral | Programme terms, placement on comparison sites | Search "[brand] affiliate"; review and "best X" list sites | Top 3 on "best X" lists; referral offer promoted in product | Programme exists but no listings |
| Partners | Partner directory, integrations, partner staff | Website; LinkedIn titles with partner, channel or alliances | Tiered partner programme with dedicated managers | Logo wall with no partner staff |
| Marketplaces | Listings, review counts, category rank | App stores; Shopify, HubSpot, Salesforce and AWS marketplaces; Amazon | Hundreds of reviews, top 10 in category | Few reviews, listing not updated |
| Events | Exhibitor, sponsor and speaker history | Event websites, LinkedIn event posts | Same events every year, growing presence | Appeared once, then dropped |
| PLG | Main call to action, free tier, public pricing | Their website and signup flow | "Start free" as main CTA, self-serve onboarding | Free tier removed, pricing moved behind "Contact us" |
| Email and lifecycle | Onboarding and nurture emails, email tools | Sign up yourself; BuiltWith (Klaviyo, Customer.io, HubSpot) | Segmented, timely emails tied to product use | Generic blasts, or nothing after signup |
| Hiring (cross-channel) | Open roles by function and country | Careers page, LinkedIn Jobs | Hiring into a channel means they are scaling it | Roles pulled, cuts in that function |

---

## 4. Turning observations into D3 levels

Absolute thresholds depend on company size, so calibrate against the peer set from Stage 6: the strongest company in the set on a channel anchors High. Starting guides below. Rows: channels. Columns: what High, Med, Low and None look like.

| Channel | High | Med | Low | None |
|---|---|---|---|---|
| Outbound | 3+ SDRs, or SDRs plus open SDR roles | 1 or 2 SDRs, or AEs with sequencing tools | AEs only, no sequencing tools | No sales roles |
| Content and founder social | Weekly posting by founder or company, engagement from target titles | Monthly posting, some target engagement | Sporadic posts | Dormant |
| Paid social | 20+ active ads, several running 60+ days | 5 to 19 active ads | 1 to 4 ads, or short bursts only | No active ads |
| Paid search | Present on most high-intent category terms | Present on some, or brand terms only plus a few | Intermittent | Absent |
| SEO | Non-branded organic is a top traffic source and growing | Steady non-branded traffic, active blog | Mostly branded traffic, thin content | Negligible |
| AI search | Named in most category answers | Named in some | Named rarely | Never named |
| Creators | Repeat collaborations with several creators | A few collaborations | One-off posts | None found |
| Affiliate and referral | Programme plus top placements on comparison lists | Programme with some placements | Programme exists, little visible activity | None |
| Partners | Tiered programme with partner staff | Directory and some partner staff | Logo wall only | None |
| Marketplaces | Top 10 in category, hundreds of reviews | Listed with steady reviews | Listed, few reviews | Not listed |
| Events | Same anchor events every year, sponsor level | Exhibits at some | Attends or speaks occasionally | None found |
| PLG | "Start free" main CTA, public pricing, self-serve | Free trial behind a form | Demo-first with a limited trial | Demo only, pricing hidden |

If a level can't be judged with the tools available, write `MISSING` in D3, not None. None means "looked and found nothing".

---

## 5. Where to look

Rows: public sources that need no paid tool. Columns: the source, the address, what to look at.

| Source | Address | What to look at |
|---|---|---|
| Meta Ad Library | facebook.com/ads/library | Active ads, start dates, creative formats, countries |
| Google Ads Transparency Center | adstransparency.google.com | Search, display and YouTube ads by advertiser and region |
| LinkedIn Ad Library | linkedin.com/ad-library | B2B ads, targeting hints, run dates |
| TikTok Creative Center | ads.tiktok.com/business/creativecenter | Top ads and trends by category |
| LinkedIn company page | The company's LinkedIn URL, People and Jobs tabs | Headcount, title search, locations, open roles |
| Careers page | The company's site | Roles by function and country |
| Review sites | G2, Capterra, Trustpilot, app stores | Customer wording, praise, complaints, review volume |

When a connector is available (Apollo, ZoomInfo, Clay, Ahrefs, BuiltWith, Wappalyzer, Similarweb), use it first and tag the source. Prefer search over paid enrichment for counts.
