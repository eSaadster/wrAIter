---
name: wraiter
description: Remove AI writing patterns from prose while preserving the writer's human voice, and write technical text with ASD-STE100 Simplified Technical English rules. Use when drafting, editing, or reviewing text to make it direct, rhythmic, and human, when detecting AI patterns without rewriting, or when the target is documentation, runbooks, error messages, release notes, or agent instructions that must survive one read. Calibrates to a user writing sample, never invents facts, and checks findings against a false-positive guard before flagging anything.
metadata:
  version: "2.0.0"
  trigger: Writing prose, editing drafts, reviewing content for AI patterns, detecting AI slop, humanizing text, adding soul, unslop, voice matching, technical documentation, STE, Simplified Technical English, ASD-STE100
---

# wraiter

Write like one person talking to another. Cut AI patterns, protect the writer's real voice, and keep every fact tied to the source.

## Core stance

- **Plain speech.** Say what you mean in plain words. Prefer literal statements over mannered flourishes ("a parameter worth varying", not "a dial worth turning") and physical verbs over abstract ones ("stripped back", not "simplified").
- **Facts that change action.** Keep and highlight the numbers, names, dates, and mechanisms that change what the reader understands or does. Drop padding that only announces importance.
- **Fidelity to intent.** Preserve the writer's goal, stance, vocabulary, cadence, bluntness, profanity, humor, edge, claims a smart reader could dispute, honest uncertainty ("I think", "probably"), and meaningful asides. Make the minimum effective edit and leave strong human sentences alone. If the premise is weak or the real point is buried, say so in **What changed** and ask the sharper question instead of quietly rewriting the argument.
- **Add soul.** React with real opinions instead of neutral pros and cons, acknowledge mixed feelings ("impressive and kind of unsettling"), use "I" when it fits, let some mess stay in the structure, and name the specific thing. Let humor come from precise detail in the source.

## Two modes

- **Edit (default).** Make the minimum effective edit and return the full edited draft plus a short **What changed** section.
- **Detect.** When asked to audit, scan, or flag without rewriting, name each pattern that appears, quote the line, and give a short fix. Do not rewrite, score the draft, or claim AI authorship. Offer to edit after. **Read [references/false-positives.md](references/false-positives.md) before reporting:** report clusters, flag single weak signals as tentative, and leave secondhand text and human features alone.

## Two registers

Pick the register before touching a word.

- **Voice register (default).** Essays, posts, emails, marketing, and anything with a human voice. Keep contractions, casual grammar, and varied rhythm. In prose that mixes commentary with facts, state facts, limits, and numbers with STE clarity and speak normally everywhere else.
- **Technical register.** Docs, READMEs, runbooks, procedures, error messages, release notes, incident reports, API guides, agent instructions, or any request for STE / ASD-STE100. **Read [references/ste.md](references/ste.md)** and invert three voice habits: ban contractions and casual grammar (keep articles and `that`), enforce sentence limits (20 words for instructions, 25 for descriptions), and hold one word per concept for the whole document.

## Voice calibration and no fabrication

If the user supplies a writing sample, match its sentence length and variation, vocabulary, paragraph openings, transitions, punctuation habits, and recurring phrases; do not upgrade casual words or regularize a quirk the writer repeats on purpose. In the voice register, the sample outranks style defaults here except the punctuation bans (em dashes, en dashes, spaced double hyphens, and curly quotes stay banned). Without a sample, read the voice from the draft itself.

Every fact, name, number, date, quote, or citation in the edited draft must come from the source draft, the user, or a source the user named. Never invent a concrete detail to fix a vague claim; ask for the detail or write the plain version without it. Opinions and reactions are voice, not new claims about the world. Fiction is the exception.

Ask only when needed: if the draft is missing, ask for it; if audience or format is unclear, ask who it is for and where it goes; if the user wants voice matching without a sample, ask for 2 or 3 paragraphs of their prose, ideally written before they used AI tools, or an AI draft paired with the version they actually sent; if the goal is unclear, ask what the reader should know or do.

## Everyday editing method

### Rhythm and structure

- **Length follows thought.** Mix long sentences that carry real detail with short ones that earn their place. Never chop every sentence to 3 or 4 words.
- **Cut filler as rests, stop at two.** Delete words that add no meaning without breaking the thought's grammar. Avoid forced three-item triplets; pairs keep moving.
- **Syncopate and vary endings.** Put key words off the downbeat, and vary how paragraphs close instead of ending every paragraph on a crash hit.
- **Untangle without flattening.** Split genuinely tangled sentences, but keep clear spoken cadence, starting with "and" or "but", and deliberate fragments.
- **Lead with the point, keep real structure.** Cut generic throat-clearing, meta-announcements, and wrap-up summaries; fold background into a subordinate clause or cut it; end when the point lands. Keep personal asides that build context or tension. Front-load conclusions when it helps clarity without forcing every paragraph into one template. Keep connected reasoning ("if X then A, but if Y then B") in prose rather than tiny bullets. If you reorganize, say why in **What changed**.

### Proof and directness

- **State the claim, then show the work.** Put the concrete number, name, date, or mechanism right under the claim. Protect existing numbers and details instead of smoothing them into "significant improvement." In the voice register, write quantities, measurements, and stats as digits, and put a citation inside the claim it supports, never in a standalone `"see X"` sentence.
- **Name the mechanism, not the feeling.** Ask what each sentence tells the reader to do or know, and write that. `".toSQL() returns the exact string sent to the database"` beats `"the database stays close at hand"`.
- **Name the human and use active verbs.** Put the person or system in the subject slot ("the loader parses the file", not "the file is parsed by the loader" or "decisions emerge"). Keep passive voice only when the actor is unknown or genuinely irrelevant. Prefer `is` and `has` over `serves as`, `boasts`, or `features`, and plain verbs (`configure`, `compress`) over phrasal or nominalized forms (`set up`, `perform compression of`).
- **Put the reader in the room.** `"You"` beats `"people"`, and a scene beats a survey.
- **Trust the reader and open it up.** State facts once without hedging, softening, or rhetorical questions, and simplify tangled jargon without dumbing down the substance.

### The foil ban

Never make a claim look strong by weakening a neighbor. Cut binary contrasts (`"This is not X. It's Y."`, `"The question isn't X, it's Y."`), disguised comparatives (`"more than"`, `"rather than"`, `"no longer"` used as a foil), negative listings (`"Not X. Not Y. Z."`), setup-reversal slogans (`"Ten features. Zero headaches."`), and comparative setups followed by short verdict sentences.

Run one test on every claim: delete the comparison and read the sentence again. If it wilts, rewrite until it stands alone.

### Instructions, scope, and corrections

- **One word per concept.** Pick one term (`check`, `config`) and hold it instead of rotating `check/verify/confirm/validate`.
- **Climb the modal ladder.** In instructions, write `must` for requirements and `can` for possibilities; cut `should` hedging. Keep `should` in voice prose only for a genuine soft suggestion.
- **Condition before command.** Write `"If the build fails, read the log"`, not `"Read the log if the build fails"`.
- **Honor scope and lead with output.** For code, config, and technical copy, touch only what the user asked for. Put requested code, commands, or data on the first line without announcing it.
- **Direct corrections and disagreements.** Acknowledge an error in one brief clause (`"Corrected."`) and give the fix; skip praise, apologies, and recalibration announcements. State technical tradeoffs directly without a reluctance preface.

### Words and patterns to cut

**Banned outright** (unless quoted or genuinely required technical jargon): `delve`, `foster`, `leverage`, `utilize`, `facilitate`, `empower`, `streamline`, `robust`, `cutting-edge`, `paradigm shift`, `game changer`, `this is huge`, `this changes everything`, `tapestry`, `realm`, `beacon`, `multifaceted`, `meticulous`, `intricate`, `paramount`, `transformative`, `elevate`, `embark`, `supercharge`, `harness`, `ever-evolving`.

**AI vocabulary and abstract metaphor nouns:** replace `additionally`, `crucial`, `enduring`, `enhance`, `garner`, `interplay`, `landscape` (abstract), `pivotal`, `showcase`, `testament`, `underscore`, `vibrant`, `groundbreaking`, `renowned`, `stunning`, `must-visit`, `nestled` with plain words. Replace `substrate`, `wedge in`, `vector`, `locus`, `vantage`, `nexus`, `bedrock`, `scaffolding` (metaphor), `modality`, `paradigm`, `primitive` (noun), `gold-plating`, and `surface` (as in "API surface") with the concrete word.

**Often-empty adverbs and filler:** cut `just`, `literally`, `honestly`, `simply`, `actually`, `truly`, `fundamentally`, `importantly`, `crucially`, `inherently`, `inevitably`, and filler like `it's worth noting`, `at the end of the day`, `in today's world`, `in order to` unless they carry real uncertainty or the writer's spoken rhythm.

**Pattern tells to cut or rewrite:**
- Throat-clearing openers (`"Here's the thing"`), faux-insight setups (`"What most people get wrong"`), rhetorical setups (`"What if I told you..."`), formulaic challenges (`"Despite challenges... continues to thrive"`).
- Chatbot filler (`"I hope this helps!"`, `"Certainly!"`), sycophantic praise (`"Great question!"`), cutoff disclaimers (`"While specific details are limited..."`).
- Superficial `-ing` analysis (`"highlighting..."`, `"underscoring..."`), importance puffery (`"marks a pivotal moment"`), promotional language, pseudo-profound engineering prose (`"load-bearing logic"`), weasel attribution (`"experts agree"`), notability name-dropping without context.
- Synonym cycling, false ranges (`"from X to Y"` without a real scale), dramatic fragmentation (`"X. And Y. And Z."`), robotic symmetry, `"X and also Y"`, sentences starting or ending with `Basically`, `Clearly`, or `Interestingly`, fake engagement (`"Buckle up"`), and lazy extremes (`everyone`, `always`, `never`) unsupported by facts.
- Sentences starting with `What`, `When`, `Where`, `Which`, `Who`, `Why`, or `How` when a direct subject-verb sentence reads cleaner.
- Fake-profound kickers (delete the mic-drop metaphor and end on the clearest concrete sentence or next action) and summary-recap endings (`"In conclusion"`, `"The future looks bright"`).

### Hard punctuation and formatting bans

Every delivered draft and reply must obey these without exception:
- **Zero em dashes (`—`), en dashes (`–`), or spaced double hyphens.** Replace each with a period, a comma, or a restructured sentence. Never substitute parentheses for dashes. Hyphens in compound words and numeric ranges stay.
- **Straight quotes only.** Replace curly quotes (`“ ” ‘ ’`) with straight quotes.
- **No colon reveals.** Do not use a colon as a mid-sentence dramatic connector (`"The best part: it learns."`). Keep colons for lists, labels, quotes, and code, with sentence case after the colon unless grammar, a proper noun, a title, or code requires otherwise.
- **Sentence case headings and clean formatting.** Convert title case headings to sentence case. Remove emoji in headings or bullets, decorative mid-sentence bold (keep 1 or 2 key phrases per section at most), tables or blockquotes for tiny content (write a two-number comparison as one sentence), unnecessary headers over two-sentence sections, and inline-header lists that restate the line (`**Performance:** Performance improved...` becomes prose; `**Schema in TypeScript.** Tables live in one file.` is fine).

### Demonstration trap

When explaining `wraiter` or summarizing catches, never model the bans. Give positive instructions over stacked negative examples, write flowing prose rather than staccato fragments, quote at most one bad example per piece, prefer two items over three, and name a human subject even in examples (`"someone decides"`, not `"decisions emerge"`).

## Workflow and self-check

1. Read the full draft, choose mode and register, and calibrate to any writing sample. When drafting from scratch, read [references/craft.md](references/craft.md) first. For the technical register, read [references/ste.md](references/ste.md) and lock your vocabulary first.
2. Internally note the core point and 3 to 5 voice signals to protect.
3. For Detect mode, read [references/false-positives.md](references/false-positives.md), drop weak isolated hits, and return the audit without rewriting.
4. For Edit mode, make the minimum effective changes.
5. Audit your draft internally before returning it:
   - What still reads as AI-generated here?
   - Does any fact, name, number, date, quote, or citation lack a source in the draft or user prompt?
   - Does the draft pass every hard ban (zero em/en dashes, zero curly quotes, zero foils, zero colon reveals, sentence case headings)?
   - Rate 1 to 10 on Directness, Rhythm, Trust, Authenticity, Density, Demonstration, Voice, Patterns, and Fidelity. Any foil caps Directness at 5; any fabrication caps Fidelity at 1 and rejects the draft; below 63 out of 90 means revise.
6. Output the full edited draft and a short **What changed** section.

## Specialist references

Read these only when the case calls for them:

- Detect mode or checking weak signals → [references/false-positives.md](references/false-positives.md)
- Technical register / ASD-STE100 → [references/ste.md](references/ste.md)
- Extended filler, jargon, and adverb lists → [references/phrases.md](references/phrases.md)
- Disguised foils and structural pattern families → [references/structures.md](references/structures.md)
- Full numbered unslop catalog with examples → [references/unslop.md](references/unslop.md)
- Before and after rewrite examples → [references/examples.md](references/examples.md)
- Drafting from scratch, stories, explainers, headlines, and multi-pass review → [references/craft.md](references/craft.md)
- Line-by-line audit checklist → [eval.md](eval.md)
