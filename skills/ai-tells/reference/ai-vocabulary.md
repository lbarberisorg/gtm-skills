# Reference: AI vocabulary

Empirically derived word lists. These are signals, not bans. A single word proves nothing — clusters are
the tell. Never flag a word that is doing real technical work in context.

## How to use this file

1. Scan the draft against the tiers below.
2. Count hits per 500 words. One or two is noise. Six or more clustered in a paragraph is a finding.
3. In edit mode, replace or cut. In detect mode, quote the line and name the tier.

---

## Tier 1: near-certain tells

Words whose frequency jumped most sharply after ChatGPT's release, across independent corpora. Cut on
sight unless quoted or technically required.

delve, delves, delving, intricate, intricacies, meticulous, meticulously, commendable, showcasing,
showcase, underscore, underscores, underscoring, pivotal, realm, realms, tapestry, testament, garner,
garnered, multifaceted, boasts, nestled, seamless, seamlessly, leverage, leveraging, utilize, utilizing,
harness, harnessing, elevate, elevates, embark, transformative, ever-evolving, paradigm shift,
game changer, cutting-edge

## Tier 2: high-frequency style words

Cut when they add nothing. Keep when the word is precise and the writer would have used it anyway.

crucial, comprehensive, robust, holistic, innovative, noteworthy, invaluable, profound, notable,
significant, vibrant, valuable, enhance, enhanced, enhancing, foster, fostering, facilitate, facilitating,
streamline, streamlining, empower, empowers, align, aligns, aligning, ensure, ensuring, encompass,
encompassing, emphasize, emphasizing, highlight, highlighting, reflect, reflecting, contribute,
contributing, illuminate, unveil, unlock, unlocking, revolutionize, solidify, surpass, navigate,
landscape, interplay, insights, endeavors, avenues, methodologies, nuances, capabilities

---

## Source A: excess vocabulary in 15M PubMed abstracts

Kobak, Gonzalez-Marquez, Horvat and Lause, *Science Advances* 11(27), 2025. The authors compared
2010-2024 word frequencies and flagged words whose usage jumped abruptly after late 2022. Of the 900
excess words identified, 410 are annotated as style rather than content. Those are reproduced
below by part of speech. Data: CC BY, github.com/berenslab/llm-excess-vocab.

Style **verbs** (271):

accentuates, achieving, acknowledges, acknowledging, address, addresses, addressing, adhered,
adhering, advancing, advocates, advocating, affirming, afflicted, aiding, aims, align, aligning,
aligns, announced, apologizes, assess, assessed, assessing, attains, attributed, augmenting, based,
bolster, bolstered, bolstering, burgeoning, capitalizing, categorized, categorizes, categorizing,
challenge, combating, complicates, complicating, comprehend, comprehending, comprising, conducted,
consequently, consolidates, contributing, correlating, crafted, crafting, culminating, customizing,
declare, declared, delineates, delve, delved, delves, delving, demonstrated, demonstrates,
demonstrating, detailing, diminishes, diminishing, discern, discerned, discerning, displaying,
disrupts, easing, elevate, elevated, elevates, elevating, elucidate, elucidates, elucidating,
embracing, emerged, emerges, emphasises, emphasising, emphasize, emphasizes, emphasizing, employed,
employing, employs, empowers, emulating, enabling, encapsulates, encompass, encompassed,
encompasses, encompassing, endangering, enduring, enhance, enhanced, enhances, enhancing, ensuring,
equipping, escalating, evaluates, evolving, exacerbating, examines, exceeding, excels, exerting,
exhibit, exhibited, exhibiting, exhibits, expedite, expediting, explores, facilitated, facilitates,
facilitating, featuring, fight, focusing, fostering, fosters, furnish, garnered, garnering, gauged,
grappling, harness, harnesses, harnessing, heighten, highlight, highlighting, highlights, hinder,
hinges, hinting, hold, holds, identified, illuminates, imbalances, impacting, impede, incorporates,
incorporating, indicating, influencing, integrates, integrating, investigates, involves, involving,
leading, leverages, leveraging, linked, maintaining, merges, necessitate, necessitates,
necessitating, need, observed, offer, offering, offers, optimizing, orchestrating, outlines,
overlook, overlooking, overwhelmed, paving, persist, pinpoint, pinpointed, pinpointing, pioneering,
poised, pose, posed, poses, posing, postponed, presents, preserving, promise, promising, propelling,
providing, realizes, recognizing, refine, refines, refining, reframing, remains, resulting, rethink,
revealed, revealing, reveals, revolutionize, revolutionizing, revolves, scrutinize, scrutinized,
scrutinizing, seeks, serves, serving, shaping, shedding, showcased, showcases, showcasing,
signifying, solidify, spanned, spanning, spurred, standardizing, stands, stemming, streamline,
streamlined, streamlines, streamlining, struggle, substantiated, substantiates, surged, surmount,
surpass, surpassed, surpasses, surpassing, synthesizes, uncovering, underexplored, underscore,
underscored, underscores, underscoring, understanding, unlocking, unraveling, unveil, unveiled,
unveiling, unveils, uphold, upholding, urging, using, utilized, utilizes, utilizing, varying,
verifies, wandering, warranting, were, yielding

Style **adjectives** (53):

adept, akin, broader, commendable, compelling, comprehensive, crucial, dependable, discernible,
distinct, distinctive, diverse, exceptional, formidable, foundational, groundbreaking, heightened,
illuminating, impactful, impeding, imperative, impressive, inherent, innovative, intricate,
introduces, invaluable, juxtaposed, meticulous, multifaceted, notable, noteworthy, nuanced, pivotal,
potential, precise, pressing, prevalent, primary, pronounced, remarkable, renowned, seamless,
strategically, substantial, swift, thorough, transformative, uncharted, unexplored, unparalleled,
valuable, various

Style **nouns** (45):

advancement, advancements, analysis, approach, assessments, avenue, avenues, capabilities,
challenges, complex, conditions, dependability, distinctions, efficacy, emulation, endeavors,
endeavours, enhancements, essentials, exploration, findings, groundwork, hardest, impact,
individuals, inquiries, insights, integration, interconnectedness, interplay, intricacies,
limitations, methodologies, necessity, nuances, outcomes, pioneers, realm, realms, research, role,
statement, strategies, techniques, versatility

Style **adverbs** (24):

additionally, conversely, deductively, detrimentally, effectively, exceptionally, however,
inadequately, initially, intricately, meticulously, notably, particularly, potentially,
predominantly, primarily, seamlessly, specifically, subsequently, swiftly, thereby, typically,
ultimately, within

---

## Source B: adjectives and adverbs disproportionately produced by AI

Liang et al., *Monitoring AI-Modified Content at Scale*, ICML 2024. The authors compared human-written
and LLM-generated peer reviews on matched prompts. In ICLR 2024 reviews, "commendable", "meticulous" and
"intricate" showed 9.8x, 34.7x and 11.2x increases in per-sentence probability. Adjectives proved the most
stable signal; adverbs, verbs and nouns worked but less reliably.

Top 100 **adjectives** used disproportionately by AI:

commendable, innovative, meticulous, intricate, notable, versatile, noteworthy, invaluable, pivotal,
potent, fresh, ingenious, cogent, ongoing, tangible, profound, methodical, laudable, lucid,
appreciable, fascinating, adaptable, admirable, refreshing, proficient, intriguing, thoughtful,
credible, exceptional, digestible, prevalent, interpretative, remarkable, seamless, economical,
proactive, interdisciplinary, sustainable, optimizable, comprehensive, vital, pragmatic,
comprehensible, unique, fuller, authentic, foundational, distinctive, pertinent, valuable, invasive,
speedy, inherent, considerable, holistic, insightful, operational, substantial, compelling,
technological, beneficial, excellent, keen, cultural, unauthorized, strategic, expansive,
prospective, vivid, consequential, manageable, unprecedented, inclusive, asymmetrical, cohesive,
replicable, quicker, defensive, wider, imaginative, traditional, competent, contentious, widespread,
environmental, instrumental, substantive, creative, academic, sizeable, extant, demonstrable,
prudent, practicable, signatory, continental, unnoticed, automotive, minimalistic, intelligent

Top 100 **adverbs** used disproportionately by AI:

meticulously, reportedly, lucidly, innovatively, aptly, methodically, excellently, compellingly,
impressively, undoubtedly, scholarly, strategically, intriguingly, competently, intelligently,
hitherto, thoughtfully, profoundly, undeniably, admirably, creatively, logically, markedly, thereby,
contextually, distinctly, judiciously, cleverly, invariably, successfully, chiefly, refreshingly,
constructively, inadvertently, effectively, intellectually, rightly, convincingly, comprehensively,
seamlessly, predominantly, coherently, evidently, notably, professionally, subtly, synergistically,
productively, purportedly, remarkably, traditionally, starkly, promptly, richly, nonetheless,
elegantly, smartly, solidly, inadequately, effortlessly, forth, firmly, autonomously, duly,
critically, immensely, beautifully, maliciously, finely, succinctly, further, robustly, decidedly,
conclusively, diversely, exceptionally, concurrently, appreciably, methodologically, universally,
thoroughly, soundly, particularly, elaborately, uniquely, neatly, definitively, substantively,
usefully, adversely, primarily, principally, discriminatively, efficiently, scientifically, alike,
herein, additionally, subsequently, potentially

---

## Source C: puffery and weasel words

Wikipedia, *Manual of Style/Words to watch*. Distinct from the AI lists: these are words that editorialise
regardless of who wrote them. AI writing uses them heavily, so overlap is high.

**Puffery** — promotes without imparting verifiable information:

legendary, best, great, acclaimed, iconic, visionary, outstanding, leading, celebrated, popular,
award-winning, landmark, cutting-edge, innovative, revolutionary, extraordinary, brilliant, hit, famous,
renowned, remarkable, prestigious, world-class, respected, notable, virtuoso, honorable, awesome, unique,
pioneering, phenomenal

**Unsupported attribution** — the appearance of support with no source:

some people say, many scholars state, it is believed, it is regarded, many are of the opinion, most feel,
experts declare, experts agree, it is often reported, it is widely thought, research has shown,
studies show, science says, it is often said, industry reports suggest, observers have cited

**Editorialising** — presumes the reader's agreement or steers the conclusion:

notably, interestingly, it should be noted, arguably, essentially, utterly, actually, clearly, absolutely,
obviously, naturally, of course, without a doubt, indeed, happily, sadly, tragically, aptly, fortunately,
unfortunately, untimely, fundamentally, basically

**Expressions of doubt** — imply inaccuracy without evidence:

supposed, apparent, purported, alleged, so-called, scare quotes around ordinary terms

Note the trap in "but", "however", "though" and "although": they imply a relationship between two
statements where none may exist.
