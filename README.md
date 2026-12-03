# gtm-skills

Go-to-market skills for Claude Code, Cursor, Codex and any agent that reads `SKILL.md`. Seven frameworks that force the work through fixed tables before any copy or plan gets written: understand the company, define the ICP, write the email, map the keywords, structure the ads, strip the AI tells.

These are the frameworks I run in my own GTM work. Company names and proof points in the examples are replaced with placeholders; the shapes are real.

## Install

Claude Code:

```
/plugin marketplace add lbarberisorg/gtm-skills
/plugin install gtm-skills@lbarberisorg
```

Any agent that supports the Agent Skills format (Cursor, Codex, Gemini CLI, Windsurf and others):

```
npx skills add lbarberisorg/gtm-skills
```

One skill only:

```
npx skills add lbarberisorg/gtm-skills --skill cold-email-writer
```

## The skills

Rows: one skill each. Columns: what it produces, and the kind of request that triggers it.

| Skill | What it produces | Triggers on |
|---|---|---|
| `gtm-teardown` | A fixed chain of tables that explains any company before GTM work: what it does, job to be done, personas, geography fit, competitors and comparables, how competitors sell, every channel ranked by impact and likelihood, one master summary | "research this company", "define the ICP", "who are the competitors", "which channels could work", kickoff or pitch prep |
| `outbound-framework` | The full cold email campaign build as tables: brief intake, ICP matrix, relevance test, proof inventory, subject check, email build, follow-up sequence, pre-send QA, weekly review | "plan the outbound", "score these emails", "build the sequence", ICPs and segmentation, Instantly or Smartlead in an outreach context |
| `cold-email-writer` | Two variants of a cold email (short and mid) built on Kairos, Ethos, Logos and a value-first CTA, with trade-press subject lines | "write a cold email", "email copy for this campaign", follow-up emails, Instantly or Smartlead campaigns |
| `seo-keyword-to-page` | Clustered keywords, SERP intent reads, demand and difficulty, go/build/skip verdicts, a page map, title tags, meta descriptions, an on-page checklist | "keyword research", "content plan", "which page should target this", "is this keyword worth it", cannibalization, AI Overviews |
| `meta-ads-framework` | Account structure across the four campaigns (Test, Scale, Retarget, Retain), audiences, creative-audience fit, production quotas, fatigue rules, budget scaling, audits and weekly reviews | "plan the Meta ads", "audit this account", "why did performance change", paid social creative briefs |
| `google-ads-search-framework` | Keyword-first Search structure: keyword inventory, master table, ad groups, match types, RSAs, bids and budgets, negatives, self-check | "paid search plan", "PPC structure", "rebuild the account", "negative keyword list" |
| `ai-tells` | Prose with AI writing tells removed and plain-English discipline applied, in edit mode (minimum effective edit) or detect mode (name the patterns, quote the lines) | "humanize this", "does this read as AI", any report, post, email or proposal before it goes out |

## How they chain

`gtm-teardown` produces the persona rows that feed the ICP matrix in `outbound-framework`, which produces the briefs that `cold-email-writer` turns into copy, which `ai-tells` cleans before sending. The SEO and ads frameworks stand alone.

## Three rules the pack shares

Tables, not prose: every stage produces a table that states what its rows and columns mean, so the reasoning is inspectable.

Specific beats vague: a claim without a figure or a name is banned; if there is no proof point, ask for one rather than invent it.

The CTA carries the campaign: a cold email exists to earn one reply, "yes, share it", so the offer has to create value on its own.

## License

MIT. Copyright 2026 Luca Barberis. More at [lucabarberis.com](https://lucabarberis.com) and [github.com/Lucabarberis](https://github.com/Lucabarberis).
