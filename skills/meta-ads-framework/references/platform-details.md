# Platform details

Settings and specs behind the framework. Checked September 2026. Tags follow SKILL.md section 8.

## Contents
1. Tracking
2. Attribution
3. Audiences
4. Creative specs
5. Delivery and budget
6. Reporting hygiene

## 1. Tracking

**Rows:** tracking items. **Columns:** the setting or value to use, and the evidence tag.

| Item | Setting or value | Tag |
|---|---|---|
| Pixel and Conversions API | Send the optimization event from both, deduplicated with the same event ID | [M] |
| Event match quality | Pass hashed email and phone plus click IDs; aim for the highest rating Events Manager shows | [M] |
| Optimization event | The deepest event reaching ~50 per ad set per week; otherwise move up the funnel | [M] threshold, [H] choice |
| Lead gen | Optimize on qualified leads through a CRM integration once volume allows | [P] |
| Value | Send purchase value; use value optimization or a ROAS goal only after purchase volume is stable | [P] |

## 2. Attribution

**Rows:** attribution facts. **Columns:** value and tag.

| Item | Value | Tag |
|---|---|---|
| Default setting | 7-day click, 1-day engage-through, 1-day view | [M] |
| What counts as a click | Link clicks only since March 2026; likes, comments, shares and saves moved to 1-day engage-through | [M] |
| Removed windows | 7-day view and 28-day view removed January 2026; 28-day click still visible via Compare attribution settings | [M] |
| Short-cycle offers | Use 1-day click for free or low-consideration conversions | [P, Loomer] |
| Incremental attribution | Optional model crediting conversions Meta estimates the ad caused; use it to sanity-check Standard | [M] |
| Ground truth | Weekly blended MER or new-customer CAC from the backend; lift test or geo holdout once spend justifies it | [P] |

## 3. Audiences

**Rows:** audience mechanics. **Columns:** value and tag.

| Item | Value | Tag |
|---|---|---|
| Hard controls under Advantage+ audience | Location, minimum age, language, custom audience exclusions | [M] |
| Suggestions under Advantage+ audience | Age range, gender, detailed targeting, custom audiences, lookalikes | [M] |
| True retargeting | Needs original audience setup with Advantage+ audience off | [M] |
| Advantage+ sales campaigns | Ad sets exist again, up to 50 ads each; the existing-customer budget cap was removed | [M] |
| Audience segments | Define existing and engaged audiences in account settings so the new, engaged, existing breakdown reports correctly | [M] |
| Lookalike seed | Minimum 100 people in one country; 1,000-5,000 recommended | [M] |
| Lookalike refresh | Pixel and engagement based lookalikes update every 3-7 days while in use; customer-list seeds change only on re-upload | [M] |
| Lookalike tiers | Do not run nested tiers (1%, 3%, 5%) side by side; they overlap and compete | [P] |
| Detailed targeting exclusions | Removed March 2025 | [M] |
| Interest consolidation | Narrow interests merged into broader groups from June 2025; affected legacy ad sets stopped delivering 15 January 2026 | [M] |
| Special ad categories | Credit, employment, housing, social issues restrict age, location and audience options; lookalikes limited or unavailable | [M] |

## 4. Creative specs

**Rows:** creative specs. **Columns:** value and tag.

| Item | Value | Tag |
|---|---|---|
| 9:16 safe zone | Keep text and logos out of the top 14%, bottom 35%, 6% each side; one zone for Stories and Reels since March 2026 | [M] |
| Safe zone check | Safe Zone Guardrail and placement previews in Ads Manager | [M] |
| Aspect ratios | 9:16 video at 1080x1920 or 1440x2560; 4:5 for feed; avoid square assets repurposed from desktop | [M] |
| Copy length | Feed shows ~125 characters of primary text before truncation, headline ~40; Reels shows far less, so the hook lives in the visual | [M] |
| Sound off | Captions on every video; the first 3 seconds work without audio | [P] |
| Advantage+ creative | Review each enhancement; switch off any that break the brand (added music, text overlays, generated backgrounds) | [P] |
| Multi-asset ads | Meta steers Sales campaigns to flexible format rather than dynamic creative | [M] |
| Social proof | Reuse post IDs when moving ads; moderate comments daily on top spenders | [P] |
| Ads per ad set | Up to 50; more helps only if the ads are genuinely different | [M] limit, [P] advice |

## 5. Delivery and budget

**Rows:** delivery settings. **Columns:** value and tag.

| Item | Value | Tag |
|---|---|---|
| Learning phase exit | About 50 optimization events since the last significant edit; judge after at least a week | [M] |
| Significant edits | Targeting, creative, optimization event, adding an ad, pausing the ad set; budget and bid changes depending on magnitude | [M] |
| Pausing single ads | Reported not to reset learning when the ad set stays live | [P] |
| Budget step size | 15-20% every 48-72 hours; Meta publishes no safe percentage | [H] |
| Budget floor | Weekly ad set budget of about 50x target CPA | [H] |
| Bid strategy | Start on highest volume; add a cost per result or ROAS goal only when stable, set near actual results; tight controls starve delivery | [P, Loomer] |
| Learning limited from bids | A cost or bid control set too low can keep an ad set from exiting learning | [M] |
| Placements | Advantage+ placements on; exclude only with evidence, for example Audience Network on lead quality | [P] |
| Creative testing tool | 2-5 new ads per test, up to 20% of budget suggested, no bid cap strategies, no confidence level reported, test ads stay live afterwards | [M] |

## 6. Reporting hygiene

**Rows:** reporting practices. **Columns:** value and tag.

| Item | Value | Tag |
|---|---|---|
| UTMs | Dynamic parameters on every ad: {{campaign.name}}, {{adset.name}}, {{ad.name}} | [M] |
| Unit of analysis | Report by concept ID across campaigns, not by ad set | [P] |
| Winner definition | An ad Meta chooses to spend heavily on (Motion uses 10x the account median, minimum $500) | [P] |
| Creative metrics | Hook rate, hold rate and CTR explain results; they do not predict revenue reliably | [P, Taylor Holiday] |
| Marginal CPA | Week-over-week extra spend divided by extra conversions; the number that governs scaling | [P] |
