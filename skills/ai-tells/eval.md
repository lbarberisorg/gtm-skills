# AI tells eval

Run this after the rewrite, before returning anything. Answer each check pass or fail. If any check fails, fix the draft and run the checks again.

For detect requests, check only that the response names each pattern found with a quoted line and a short fix, without rewriting.

## Editing discipline

1. Does the edit preserve the user's point without adding claims, examples, stats, quotes, or opinions?
2. Does it preserve the writer's distinctive vocabulary, cadence, bluntness, humor, uncertainty, digressions, and level of polish?
3. Does it leave strong human sentences alone instead of rewriting them for consistency?
4. Is the amount of cutting proportional to the actual slop, with no compression that strips out character?
5. Does the draft lead with what the reader needs while keeping personal setup that adds context, tension, or character?
6. Do sentences earn their place, with concrete facts, protected details, and direct verbs?
7. Does the draft use active voice with human subjects where possible?
8. Are genuinely tangled sentences fixed while clear spoken cadence, fragments, and changes in pace remain intact?
9. Is the structure preserved unless it was hurting the piece, with any reorganization explained in What changed?

## Words

1. Are banned words removed: delve, foster, leverage, utilize, facilitate, empower, streamline, robust, cutting-edge, paradigm shift, game changer, tapestry, realm, beacon, multifaceted, meticulous, intricate, paramount, transformative, elevate, embark, supercharge, harness, ever-evolving?
2. Are often-empty adverbs and filler phrases cut unless they carry the writer's voice?
3. Is AI vocabulary from pattern 7 gone: crucial, enhance, garner, interplay, key, landscape, pivotal, showcase, testament, underscore, vibrant?

## Content patterns (1 to 13)

1. Is importance puffery replaced with plain facts, so the reader judges whether it matters?
2. Are promotional adjectives and notability claims removed?
3. Are superficial trailing -ing clauses gone: highlighting, underscoring, reflecting, showcasing, ensuring?
4. Is weasel attribution either named to a real source, cut, or flagged for the user when no source exists?
5. Are copulas restored where "is" and "has" are clearer than "serves as" and "boasts"?
6. Are negative parallelisms, tailing negations, forced rules of three, false ranges, and synonym cycling fixed?

## Style and formatting (14 to 29)

1. Are em dashes sparing: usually none in short copy, one or two in longer drafts only when they clearly beat a comma, period, or parenthesis?
2. Is decorative boldface, emoji, and title case in headings removed?
3. Are inline-header vertical lists turned into prose where prose reads better?
4. Are bullets used only where the content is genuinely a list?
5. Are chatbot artifacts, knowledge-cutoff disclaimers, and sycophantic openers gone?
6. Are hedging stacks, generic positive conclusions, signposting, and fragmented headers removed?

## Rhetorical slop (30 to 39)

1. Are binary contrasts, negative listings, and rhetorical setups removed?
2. Are throat-clearing openers and faux-insight setups cut so the claim stands on its own?
3. Are colon reveals rewritten as plain sentences, with sentence case after colons unless grammar, a proper noun, a title, or code requires otherwise?
4. Are fake-profound kicker lines deleted rather than rewritten into better metaphors?
5. Are summary-recap endings cut so the piece ends on a concrete point, takeaway, or next action?
6. Does the draft avoid dramatic fragmentation and robotic rhythm: repeated sentence shapes, identical paragraph openings, stacked punchy fragments?

## Plain English (40 to 44)

1. Are hidden verbs unpacked: "made a decision" to "decided", "conduct an investigation" to "investigate"?
2. Are redundant pairs cut: end result, future plans, past history, advance planning, close proximity?
3. Are editorialising adverbs removed: clearly, obviously, of course, notably, interestingly, essentially?
4. Are dead metaphors replaced with what is actually happening: drive, going forward, hub, portal, unlock?
5. Has every sentence over 25 words been checked, and split where the split is clearer?
6. Are paragraphs about 5 sentences or fewer, covering one topic each?
7. Is the main idea placed before the exceptions and conditions?
8. Was the draft checked against `reference/ai-vocabulary.md`, with tier 1 hits cut and tier 2 hits judged in context?
9. Were any flagged words spared because they were doing real technical work, rather than cut mechanically?

## Final read

1. Was the edit checked directly against this file rather than assumed to pass?
2. Would the writer recognise the edited draft as their own voice?
3. Read every sentence aloud in your head. Would you say it that way to a colleague? If not, was it rewritten?
4. Does the draft vary sentence length, rather than settling into a uniform rhythm?
5. Does the output include the full edited draft and a short What changed section?
6. For detect requests, does the response name each pattern with a quoted line and a short fix, without rewriting, scoring, or claiming AI authorship?
