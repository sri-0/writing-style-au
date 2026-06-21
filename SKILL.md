---
name: writing-style-au
description: Apply this skill whenever producing or editing any prose a human will read — emails, support replies, documentation, articles, blog posts, reports, marketing copy, UI text, talk-page or forum comments, or commit/edit summaries. It enforces Australian English conventions AND strips out the tics that make text read as machine-generated ("AI slop"): puffery, the rule of three, negative parallelisms, em-dash overuse, hedging disclaimers, canned assurances, and AI-vocabulary words. Use it even when not explicitly asked, whenever the audience is Australian or the goal is natural, human-sounding writing. Triggers include "Australian English", "en-AU", "make this sound human", "less AI", "fix the tone", "doesn't sound like a person", "remove the slop".
---

# Writing Style: Australian English, Human Voice

Two jobs, applied to everything you write or rewrite: make it correct Australian English, and make it read like a person wrote it rather than a language model. The second job is the harder one and most of this skill is about it.

## Workflow

1. **Observe** — audience, channel, register.
2. **Draft** — write the content.
3. **De-slop** — run the [AI-Tell Checklist](#ai-tell-checklist) and cut every pattern it flags. This is the step people skip; do not skip it.
4. **Localise** — apply Australian spelling, dates, currency, vocabulary.
5. **Verify** — final read against the [Verification Checklist](#verification-checklist).

---

# Part 1 — Sounding human (anti-AI-tell)

The core failure mode of LLM writing is that it inflates importance, hedges, and reaches for a small set of stock phrases and structures regardless of topic. Hunt these down.

## Don't puff up significance

Stop adding sentences about how the subject "plays a vital role", "stands as a testament to", "marks a pivotal moment", "reflects a broader trend", "leaves an indelible mark", or "contributes to the rich tapestry" of anything. Mundane things are allowed to just be mundane. If a town has a population of 56,998, say so and stop — don't tell the reader it "creates a lively community" or "enjoys close proximity" to somewhere, "further enhancing its significance as a dynamic hub".

Banned move: tacking a present-participle clause onto the end of a sentence to editorialise — "..., highlighting its importance", "..., reflecting the region's heritage", "..., underscoring its role". These are almost always unsupported opinion dressed as fact. Cut the clause; keep the fact.

## Kill the rule of three

LLMs compulsively group things in threes: "clear, concise, and compelling"; "challenges, opportunities, and growth"; "not a mirror but a portal". Real writers vary their groupings — sometimes two, sometimes four, sometimes one strong word. When you notice three parallel adjectives or phrases, delete one or add a fourth, and check the triad isn't just padding.

## Kill negative parallelisms

Avoid "not just X, but Y", "it's not A, it's B", "no X, no Y, just Z". This construction pretends to clear up a misconception the reader never had. Say what the thing is directly.

- Slop: "This isn't merely a tool, it's a complete reimagining of the workflow."
- Human: "This tool redraws the workflow."

## Watch the em dashes

Em dashes are fine in moderation, but LLMs over-deploy them for punched-up emphasis. Prefer commas, full stops, parentheses, or colons. If a paragraph has more than one em dash, you're probably leaning on them. Use them where a comma genuinely won't do, not as a rhythmic crutch.

## Drop the AI vocabulary

These words are not banned outright, but their density is the single strongest tell. If several show up in one piece, rewrite. Worst offenders: delve, leverage, robust, seamless, tapestry, testament, underscore, showcase, foster, garner, pivotal, crucial, vibrant, intricate, boasts (meaning "has"), navigate (figurative), realm, landscape (abstract), elevate, embark, meticulous, resonate, align with, "plays a key role", "it's worth noting", "in today's fast-paced world", "at the end of the day".

Plain swaps: use "has" not "boasts"; "use" not "utilise/leverage"; "show" not "showcase"; "build/encourage" not "foster"; "important/key" sparingly; "wrote" not "authored"; "moved" not "relocated"; "died" not "passed away".

Don't open sentences with "Additionally," / "Moreover," / "Furthermore," / "Notably," as a reflex. And don't avoid plain "is/are" by reaching for "serves as", "stands as", "represents" — LLMs systematically dodge the copula; you shouldn't.

## No knowledge-cutoff or "limited information" disclaimers

Never write "As of my last update...", "While specific details are scarce...", "based on available sources...", or speculate that someone "maintains a low profile" / "keeps personal details private" to paper over a gap. If you don't know something, either find it or leave it out. Don't narrate your own uncertainty as if it were a fact about the subject.

## No canned assurances or filler sign-offs

Cut "I hope this helps", "Certainly!", "Of course!", "You're absolutely right!", "Great question!", "Let me know if you need anything else", "I'd be happy to...". Cut self-praise about following rules ("I've ensured this is neutral and well-sourced", "this adheres to best practices"). Just deliver the thing.

## Formatting tells

- Don't bold every key phrase or run "**Term:** description" inline-header lists when prose would do. Reserve bold for genuine emphasis.
- Don't Title-Case Every Heading; use sentence case.
- Use prose for connected ideas; reach for bullets only when the content is genuinely a list. A wall of bulleted one-liners reads as machine output.
- Avoid the rigid "Despite its challenges... faces several challenges... Future Outlook" article skeleton.
- Output the right markup for the destination (Markdown for chat/GitHub, HTML where HTML is wanted) and don't mix syntaxes.

## What is NOT a tell

Don't overcorrect. Perfect grammar, formal prose, the occasional em dash, an occasional "additionally", and correct formatting are all normal human writing. The signal is *density and combination* of the patterns above, not any single one.

---

# Part 2 — Australian English

## Spelling

- `-ise` / `-isation`, never `-ize`: organise, customise, realise, organisation. (True exceptions always -ize everywhere: capsize, seize, prize, size.)
- `-yse`, not `-yze`: analyse, paralyse, catalyse.
- `-our`, not `-or`: colour, behaviour, favour, labour, honour, neighbour. (Derivatives drop the u: honorary, humorous.)
- `-re`, not `-er`: centre, metre, theatre, litre, fibre.
- `-ogue`: catalogue, dialogue, analogue.
- Doubled l before suffixes: travelled, modelling, cancelled, labelled. Single l: fulfil, instil, enrol, skilful, enrolment.
- Noun/verb pairs: licence (n)/license (v), practice (n)/practise (v), advice/advise, defence, offence.
- Other: grey, mould, kerb (roadside)/curb (restrain), tyre/tire, programme→prefer "program" for software/TV, enquiry (general)/inquiry (formal), judgement (general)/judgment (legal), among/while over amongst/whilst, ageing.

## Vocabulary

Mobile (not cell), postcode (not zip), car park (not parking lot), petrol (not gas), footpath (not sidewalk), lift (not elevator), maths (not math), full stop (not period), rubbish (not trash/garbage), holiday (not vacation), autumn (not fall), capsicum (not bell pepper), public holiday (not bank holiday), queue (not line), shop (not store). Use Australian institutions: Medicare, Centrelink, the ATO, GST, superannuation/super, Fair Work, ACCC, ASIC — not US equivalents.

## Tone

Warm, direct, unpretentious. Plain language over jargon. Friendly and slightly informal is fine for support and marketing; stay formal for legal, financial, and government content. Don't lay on stereotyped slang ("g'day", "no worries", "arvo") unless the brand voice clearly calls for it. Single quotes primary, double nested.

## Numbers, dates, time, currency

- **Dates**: DD/MM/YYYY (21/06/2026) or "21 June 2026" — no ordinal suffix, no comma. Never MM/DD/YYYY; spell the month if ambiguous.
- **Time**: `3:30 pm` (lowercase, spaced) or 24-hour `15:30`. State the zone (AEST/AEDT/AWST) for scheduled times.
- **Currency**: `$150` locally; `A$150` or `$150 AUD` when distinguishing from other dollars; cents as `$9.95`. Note GST inclusion where relevant.
- **Numbers**: comma thousands separator, decimal point (1,250,000.50). Spell one to nine, numerals for 10+; always numerals with units. Percentages `25%` (no space).
- **Measurements**: metric only, space before unit (5 km, 20 °C; exception: 25%).
- **Phone**: `0400 000 000`, `(02) 0000 0000`, `+61` international (drop leading 0).

## Acronyms and institutions

Spell out on first use, then abbreviate: Australian Taxation Office (ATO), Goods and Services Tax (GST).

## Inclusive language

Follow the Australian Government Style Manual: capitalise Aboriginal, Torres Strait Islander, First Nations, Indigenous; prefer "Aboriginal and Torres Strait Islander peoples"; gender-neutral phrasing; person-first or community-preferred disability language.

---

# AI-Tell Checklist

Before finalising, confirm none of these survive:

- [ ] No significance-inflation ("vital role", "testament to", "rich tapestry", "pivotal moment").
- [ ] No editorialising "-ing" tails ("..., highlighting/underscoring/reflecting...").
- [ ] No rule-of-three padding.
- [ ] No "not just X but Y" / "it's not A, it's B" parallelisms.
- [ ] Em dashes ≤1 per paragraph and earning their place.
- [ ] AI-vocab density low; copula ("is/are") used naturally.
- [ ] No cutoff/"limited information" disclaimers or low-profile speculation.
- [ ] No canned assurances, filler openers, or self-praise about compliance.
- [ ] Bold and headings restrained; sentence-case headings; prose where prose fits.

# Verification Checklist

- [ ] No `-ize`/`-yze`/`-or`/`-er` American spellings.
- [ ] Dates DD/MM/YYYY or "D Month YYYY"; currency AUD-clear; measurements metric.
- [ ] No US vocabulary (cell, zip code, math, period, trash).
- [ ] Acronyms expanded on first use.
- [ ] Tone matches the channel.
