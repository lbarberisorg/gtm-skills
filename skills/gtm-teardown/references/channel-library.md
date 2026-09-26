# Channel library

Used at Stage 8. Contents:
1. Eligibility: the one exclusion rule (for table B0)
2. The 20 channels (for tables B1 and B2)
3. Mapping from the 20 channels to the 12 D3 columns (for the Evidence score)

Rules of thumb in this file are starting points. Replace them with client data as soon as it exists.

---

## 1. Eligibility: the one exclusion rule

Every channel is available to every type of business, with one exception. Everything else is prioritization: a channel that suits the business badly ranks low through its Fit, Evidence and Readiness scores, it is never removed.

Rows: business models. Columns: the model, what happens to cold email, and what happens to every other channel.

| Model | Cold email | Every other channel |
|---|---|---|
| B2B | Eligible | Eligible, ranked |
| B2C | Excluded: never cold email a consumer | Eligible, ranked |
| B2B2C | Eligible toward the business side only (retailers, employers, insurers, distributors). Never toward consumers | Eligible, ranked |
| Marketplace | Eligible toward whichever side is a business (often the supply side: sellers, dealers, hosts). Never toward consumer buyers | Eligible, ranked |
| B2G | Eligible, within public procurement rules | Eligible, ranked |

When cold email is eligible toward a business side only, B1 and B2 score it for that side's persona, and the persona is named in the Impact basis.

Local legal limits on a channel (for example B2B cold email restrictions in Germany, or ad rules in regulated categories) lower Fit or Likelihood for that market. They are not exclusions.

---

## 2. The 20 channels

Rows: 20 acquisition channels, all available to every business type (cold email aside, see section 1). Columns: the channel, where it is usually strongest, why it could work, why it may not, the evidence to check, and the first metric that shows it working. "Usually strongest for" guides the Fit score; it never removes a channel.

| Channel | Usually strongest for | Works when | Fails when | Evidence to check | Leading metric |
|---|---|---|---|---|---|
| Cold email | B2B, and the business side of B2B2C and marketplaces | Buyer title is identifiable and reachable at volume (1,000+ contacts per market); ACV justifies a sales touch (roughly $3k+ a year); a clear pain or trigger fits in three lines | Tiny addressable list; value only lands after a visual demo; strict opt-in markets; heavily prospected personas with no fresh angle | Stage 4 addressable counts; D1 SDR headcount; sequencing tools in competitor stacks | Positive reply rate; meetings per 1,000 contacts |
| LinkedIn outreach | B2B | Persona active on LinkedIn (tech, SaaS, services, finance, most office roles); relationship-driven sale; sender has a credible profile | Buyers inactive on LinkedIn (industrial, trades, some public sector); weekly invite caps limit volume; no credible sender | Share of persona active in the last 90 days; competitor founder activity (D2) | Acceptance rate; reply rate; meetings |
| Cold calling | B2B | SMB owners or operations buyers who pick up; phone culture; direct dials available; simple, urgent offer | Enterprise buyers behind gatekeepers; poor mobile data; do-not-call rules; complex offer | Direct-dial coverage in Apollo or ZoomInfo; competitor SDR job ads with call targets | Connect rate; meetings per 100 dials |
| Account-based marketing | B2B | High ACV (roughly $50k+); finite target list (under about 1,000 accounts); committee of three or more | Low ACV; huge undifferentiated market; no sales team to follow up | A2 approver count; enterprise and field sales roles at competitors (D1) | Engaged target accounts; pipeline per account |
| SEO | Both | People already search for the problem or category; long consideration; the client can wait 6 to 12 months | New category nobody searches for yet; results needed this quarter; results pages owned by high-authority incumbents | Keyword volume and difficulty; competitor organic traffic and top pages (D2) | Non-branded organic clicks; rankings on buying-intent terms |
| AI search (GEO) | Both | Buyers ask ChatGPT, Perplexity or Gemini for recommendations and comparisons ("best X for Y") | Category rarely covered by the sources assistants cite; no third-party mentions of the brand | Prompt tests on 10 to 20 category questions: who is named, which sources are cited | Share of AI answers naming the client |
| Paid search | Both | Search demand with buying intent; unit economics absorb the CPC; one clear conversion step (trial, quote, purchase) | No search volume (new category); CPC too high for ACV or AOV; long sale with no low-friction first step | Keyword Planner CPCs; competitors in Google Ads Transparency Center (D2) | Cost per acquisition; conversion rate |
| Paid social (Meta, TikTok) | B2C mainly | Visual or impulse product; AOV, margin or repeat purchase funds the CAC; audience targetable by interest or demographics; steady creative output | Tiny niche; long considered purchase; restricted categories (finance, health claims) with thin margins | Competitor ad counts and ad age in Meta Ad Library and TikTok Creative Center (D2) | CAC; ROAS; hook rate |
| LinkedIn Ads | B2B | ACV high enough to absorb expensive clicks; job-title targeting matters; an offer worth a form fill | Low ACV; test budget too small to learn (roughly a few thousand dollars a month minimum); persona not on LinkedIn | Competitor ads in LinkedIn Ad Library; ACV from A1.7 | Cost per qualified lead |
| Content and founder-led social | Both | A founder or expert with a real point of view; the category needs education; the audience reads LinkedIn, X or YouTube | Nobody willing to be the face; results needed in weeks; regulated voice | Competitor founder followers, posting rhythm, who engages (D2) | Inbound conversations from the persona; persona follower growth |
| Creators and influencers | B2C, prosumer, SMB | Product shows well on camera; the niche trusts creators; margin funds fees or commissions | Enterprise sale; long explanation needed; low margin | Competitor creator collaborations (Favikon, on-platform search) | CAC per creator; code or link redemptions |
| Affiliate and referral | Both | Happy customers; recurring or high-margin revenue funds commissions; review and comparison sites cover the category | Low satisfaction; one-off low-margin sale; no affiliate ecosystem | Competitor affiliate programmes; who ranks on "best X" lists | Share of new customers from referral or affiliate |
| Partners and resellers | Mostly B2B | Someone already sells to or advises the persona (agencies, consultants, integrators, distributors); a new market needs local presence | No margin to share; the partner gains nothing; heavy onboarding only the client can do | Competitor partner pages; partner-manager headcount (D1) | Partner-sourced pipeline |
| Integrations and app marketplaces | Mostly B2B | Product plugs into a platform the persona already uses (Shopify, HubSpot, Salesforce, AWS, a POS) and buyers browse its marketplace | Standalone product; marketplace has little traffic in the category | Competitor listings, review counts, category rank | Installs; marketplace-sourced trials |
| Consumer marketplaces and retail | B2C | Physical or consumer product; the category already buys on Amazon, Zalando, Tokopedia or in stores; margin survives fees | Margin below fees; brand control critical; no logistics | Competitor rank, review counts, pricing on the marketplace | Sell-through; marketplace ROAS |
| Events and trade shows | Mostly B2B | Industry gathers at a few anchor events; high ACV; relationship-driven or traditional sector | Low ACV; fragmented industry with no anchor event; remote-first buyers | Competitor exhibitor and sponsor history (D2) | Meetings per event; cost per opportunity |
| Communities | Both | Persona gathers in identifiable places (subreddits, Slack, Discord, WhatsApp groups, forums) and discusses the problem often | Self-promotion gets banned; no community exists; audience too broad | Community sizes; how often and how competitors are mentioned | Referral traffic; mentions; community-sourced signups |
| PLG, freemium and free tools | Both | A user gets value alone in one session; low ACV; users spread it to colleagues or friends | Value needs setup, data or integration first; buyer is not the user and the user cannot adopt alone | Competitor main call to action ("Start free" or "Book a demo"), free tiers, public pricing | Activation rate; free to paid conversion |
| PR and earned media | Both | Real news (funding, original data, a new category); trust matters (fintech, health) | Nothing new to say; expected to drive pipeline directly | Competitor press coverage and what triggered it | Referring domains; branded search lift |
| Email and lifecycle | Both | A list exists (trials, past buyers, subscribers); repeat purchase or expansion matters | No list yet. A conversion layer on top of acquisition, not a source of new demand | Competitor onboarding and nurture flows; email tools in their stack | Trial to paid; repeat purchase rate |

---

## 3. Mapping to D3 columns (Evidence score)

The Evidence score in B2 comes from the D4 row for the matching D3 column. Rows: the 12 D3 columns. Columns: the library channels that take their Evidence score from it.

| D3 column | Library channels scored from it |
|---|---|
| Outbound | Cold email, LinkedIn outreach, cold calling, ABM |
| Content and founder social | Content and founder-led social, PR and earned media |
| Paid social | Paid social (Meta, TikTok), LinkedIn Ads |
| Paid search | Paid search |
| SEO | SEO |
| AI search | AI search (GEO) |
| Creators | Creators and influencers |
| Affiliate and referral | Affiliate and referral |
| Partners | Partners and resellers |
| Marketplaces | Integrations and app marketplaces, consumer marketplaces and retail |
| Events | Events and trade shows |
| PLG | PLG, freemium and free tools |

Communities and Email and lifecycle have no D3 column. Score their Evidence from D2 observations using the same rules (three or more companies clearly investing is 5, none is 1), or 1 with the note "no competitor data".

Within the Outbound group, split the evidence where D1 allows it: SDR job ads that mention calling targets support cold calling; sequencing tools support cold email; heavy founder LinkedIn activity supports LinkedIn outreach; enterprise AEs and field sales support ABM.
