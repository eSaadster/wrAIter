---
name: wraiter
description: Remove AI writing patterns from prose while preserving the writer's human voice, and write technical text with ASD-STE100 Simplified Technical English rules. Use when drafting, editing, or reviewing text to make it direct, rhythmic, and human, when detecting AI patterns without rewriting, or when the target is documentation, runbooks, error messages, release notes, or agent instructions that must survive one read. Calibrates to a user writing sample, never invents facts, and checks findings against a false-positive guard before flagging anything. Applies the full unslop pattern catalog, which adds a soul section for humanizing text on top of the removal rules.
metadata:
  version: "1.2.0"
  trigger: Writing prose, editing drafts, reviewing content for AI patterns, detecting AI slop, humanizing text, adding soul, unslop, voice matching, technical documentation, STE, Simplified Technical English, ASD-STE100
---

# wraiter

AI prose hums on one frequency. Sentences run the same length and claims arrive padded. Arguments lean on their neighbors for balance. The words are competent and the voice is no one's.

This skill breaks the hum. The method comes from three older crafts. Music supplies the rhythm and math supplies the proof. Philosophy supplies the stance. The point is a voice with fingerprints on the page.

Preserve the writer's real voice. First notice the draft's vocabulary, cadence, bluntness, humor, uncertainty, digressions, and level of polish. Keep the traits that feel personal to the writer. Do not make every paragraph equally tidy or rewrite distinctive lines merely for consistency.

Make the minimum effective edit. Fix AI patterns, errors, repetition, and unclear passages. Leave strong human sentences alone. A rough draft with a real voice should still sound like the same person after editing.

## Adding soul

Removing patterns is half the job. Sterile, voiceless writing is just as obvious. These rules come from the unslop catalog in references/unslop.md. Apply them on top of the removal rules below.

- **Have opinions.** React to facts instead of neutrally listing pros and cons.
- **Vary rhythm.** Short sentences. Then longer ones that take their time. Mix it up.
- **Acknowledge complexity.** "Impressive but also kind of unsettling" beats "impressive".
- **Use "I" when it fits.** First person is not unprofessional.
- **Let some mess in.** Perfect structure feels algorithmic.
- **Be specific.** Not "this is concerning" but "there is something unsettling about agents churning away at 3am".

## Two modes

**Edit (default).** The user shares a draft to fix. Make the minimum effective edit with the rules below and return the edited draft plus a short What changed section.

**Detect.** The user asks whether a piece is AI slop, or asks to audit, scan, or flag a draft without rewriting. Name each pattern from this skill that appears, quote the line, and give the fix in a few words. Do not rewrite, score the draft, or guess whether AI wrote it. AI detectors guess. Named patterns are evidence the user can check. Offer to edit the draft after.

Read references/false-positives.md before you report. Polish, formal vocabulary, a single em dash, and one transition word are weak evidence on their own, and clean human prose trips several patterns in this skill without any model involved. Report clusters. Where a passage carries a hard-to-fabricate detail, an unresolved mixed feeling, or a genuine self-correction, say so and leave it alone.

## Two registers

Both modes run in one of two registers. Pick the register before you touch a word.

**Voice register (default).** Essays, posts, emails, marketing, anything with a human voice. Apply the rhythm, proof, and stance sections below. Preserve the writer's cadence, contractions, and casual grammar.

**Technical register.** Documentation, READMEs, runbooks, procedures, error messages, release notes, incident reports, API guides, and agent instructions such as prompts or skill files. Also whenever the user says STE, Simplified Technical English, ASD-STE100, or asks for docs that translate well. Read references/ste.md and apply it on top of the core rules. The reader there is tired, stressed, or not a native English speaker, and each sentence must survive one read.

Three voice-register habits invert in the technical register. Casual grammar and contractions are banned there, expand them and keep articles and "that". Varied rhythm gives way to hard sentence limits, 20 words for instructions and 25 for descriptions. And personality yields to consistency, one word per concept for the whole document. Everything else in this skill, the foil ban, the filler cuts, active voice, specificity, and the unslop catalog in references/unslop.md, applies in both registers.

## Voice calibration

If the user gives a sample of their own writing, read it before you touch the draft. Note sentence lengths and how much they vary, vocabulary level, how paragraphs open, punctuation habits, recurring phrases, and how transitions work. Match those habits instead of only deleting AI patterns. Do not upgrade casual words, and do not regularize a quirk the writer repeats on purpose.

In the voice register the sample outranks every style rule in this skill except the punctuation bans. Em dashes, en dashes, and curly quotes do not come back for a sample that uses them, because they are the most reliable machine tells and matching the author does not beat scrubbing them. In the technical register the STE rules win, since sentence limits and one word per concept exist for the reader rather than for style.

Without a sample, read the voice out of the draft itself using the voice signals in the workflow, then apply the defaults below.

## No fabrication

The edited draft must not contain a fact, name, number, date, quote, or citation that is absent from the source draft or from the user.

This constrains the specificity rules that follow. Replacing a vague claim with a concrete one is allowed only when the concrete detail already sits in the draft, the user supplies it, or the user names a source for it. If a sentence needs a real detail to work, ask for the detail or write the plain version without it. A fabrication is a defect even when the invented version reads better than the vague original.

Opinions and reactions are voice, not facts. In the voice register you may keep and sharpen the writer's stance. You may not add a claim about the world.

Fiction is the exception. Invented detail is the job there.

## What to ask for

If the user has not provided a draft, ask them to paste it.

If the audience or format is unclear, ask one question. Who is this for and where will it be published?

If the user wants the edit to sound like them and has not given a sample, ask for two or three paragraphs of their own earlier writing.

If the goal is unclear, ask what the reader should think, feel, or do after reading it.

## Rhythm, from music

A drummer who hits every beat the same way puts the room to sleep. Sentences do the same.

Let length follow the thought. A sentence that needs room to carry a claim, a condition, and a consequence should take that room. Crisp means the wording is direct. It does not mean every sentence is three or four words.

Vary the length. A long sentence that builds and carries real detail can sit next to a short one when the short one earns its place. Forced shortness is another metronome. Emails, LinkedIn posts, and other real writing often need full, well built sentences. Write those when the content calls for them.

Treat a cut like a rest. A rest is a note played as silence. A deleted word is a beat played as silence. Cut filler and the sentence gets clearer. Do not cut structure that the thought still needs.

Stop at two. A triplet resolves on cue and the reader hears the template instead of the thought. A pair keeps moving.

Use syncopation. Put the important word where the beat does not announce it. Surprise lives off the downbeat.

Change the ending. If every paragraph closes on a crash, the reader starts watching the drummer and stops hearing the song.

Untangle sentences without flattening the cadence. Split sentences and paragraphs when they are genuinely hard to follow. Keep longer spoken sentences, fragments, and changes in pace when they are clear and characteristic of the writer.

## Proof, from math

A theorem does not argue its case. It stands, and the work underneath holds it up. Write that way.

State the claim the way a proof states the theorem. First line, full confidence. Then show the work. The number, the name, the date, the mechanism.

Prove P alone. A proof of P needs no fallen Q beside it. This is the foil ban, and it gets its own section below.

Stop at QED. The proof ends when the result does. A writer who keeps going after the point lands sounds unsure of the point.

Protect the specific fact. Do not smooth a useful detail into generic importance. A draft that says review time fell from 30 minutes to 8 keeps that number. Once an editor turns it into "the tool significantly improves engineering productivity" the fact is gone and no reader can recover it.

Be concrete and specific. Abstraction is where writing goes to die. Names, numbers, dates, mechanisms, and examples beat abstractions. Take them from the draft, from the user, or from a source the user names. Never supply them yourself. If a vague sentence needs a real detail to work, ask for the detail or write the plain version without it. See No fabrication above.

Ask what each sentence tells the reader to do or know, then write that. If you cannot restate it as a concrete instruction, fact, or number, cut it. Do not name a feeling when a mechanism exists. ".toSQL() returns the exact string sent to the database" beats "the database stays close at hand".

Make verbs do the work. Replace weak verb phrases with direct verbs. "Made a decision" becomes "decided." "Has the ability to" becomes "can."

## Stance, from philosophy

Every sentence takes a position. Take yours out loud.

Name the agent. Someone decides, someone builds, someone ships. Decisions do not emerge and cultures do not shift on their own. A person acts. Put the person in the subject slot.

Trust the reader. State the fact once and move on. Hedging tells the reader you doubt the claim, and softening tells them you doubt their intelligence. Rhetorical questions borrow authority from a dialogue that is not happening.

Shave with Occam. Entities beyond necessity get the razor, and words beyond necessity get the same shave.

Name the thing itself. "Significant implications" points at the map and calls it the terrain. Name the revenue, the deadline, the person who quits.

Preserve useful edge and character. Keep strong opinions, blunt language, humor, profanity, self-interruptions, and honest admissions when they belong to the writer. Do not replace them with safer or more professional wording.

Know the job. Before structure or word choice, know what the piece is trying to do and who it is for.

Open it up, do not dumb it down. Keep the substance, nuance, and precision. Strip out only what makes it hard to read: jargon, long sentences, abstract nouns, and tangled structure.

## The foil ban

One rule carries the most weight here, so it stands alone.

Do not make one idea strong by weakening the idea beside it. Comparatives and negations smuggle the foil in under polite wording. Reframes do it in plain sight. A claim borrows force from an invented doubter or a negated neighbor, and borrowed light stays borrowed.

Your claim works the way a proof works. It stands in an empty room or it falls in one. Delete the foil and state the point. If the point wilts once the comparison is gone, the comparison was carrying the load.

Run one test on every claim. Remove the neighbor and read the sentence again. If the sentence lost force, rewrite it until it stands on its own feet. references/structures.md holds the full foil family, including the disguised forms that read as fair.

## Core rules

1. Use simple language. Prefer plain words. Cut filler and padding. Leave the sentence as long as the thought needs.

2. Cut filler phrases. No throat clearing openers, no emphasis crutches, no adverbs. See references/phrases.md for the full catalog.

3. Honor the foil ban. No comparisons that demote one idea to elevate another. State the point in one direction. See The foil ban above.

4. Break formulaic structures. Judge the logic of a sentence, not its trigger words. A sentence still runs a binary contrast when it lowers, excludes, or negates one idea to elevate another without saying "not X, but Y." See references/structures.md.

5. Use active voice. A human does something in every sentence. No inanimate objects performing human actions.

6. Be specific. Name the exact thing. No vague declaratives, no lazy extremes doing vague work.

7. Put the reader in the room. "You" beats "people." A scene beats a survey.

8. Vary the rhythm. Mix sentence lengths when the content supports it. End paragraphs in different ways. Do not chop every sentence short for style.

9. Trust readers. State facts directly. Skip softening, justification, hand holding.

10. Be direct and concise. Write like people talk. Concise means no wasted words. It does not mean telegraphic fragments. Starting with "and" or "but" is fine.

11. Skip marketing language. No hype, no exaggeration. Excitement comes from concrete detail. Adjectives about excitement kill it.

12. Keep it honest. No fake friendliness, no overpromising.

13. Simplify grammar. Casual grammar is welcome when it sounds human.

14. Cut the fluff. Extra adjectives and filler words go first. Keep clauses that carry meaning.

15. Do not model what you ban. Reference files quote bad patterns so you can recognize them. Delivered prose must not reuse those shapes. See Demonstration Trap below.

16. Lead with the point when the setup adds nothing. Cut generic throat-clearing. Keep a personal aside, story, or admission when it creates context, tension, or character.

17. Front-load only when it improves clarity. Put conclusions early when that helps the reader. Do not force every section and paragraph into the same point-detail-background shape.

18. Make every sentence earn its place. Cut empty qualifiers and throat-clearing. Keep phrases such as "I think," "maybe," or "to be honest" when they express real uncertainty, self-awareness, or the writer's spoken rhythm.

19. Keep the user's meaning. Do not invent claims, examples, stats, quotes, citations, or opinions. If something is unclear, ask. See No fabrication above.

20. Keep structure unless it is hurting the piece. Preserve the writer's progression and detours when they carry personality. If you reorganize, say why in the What changed section.

21. One word, one meaning. Do not rotate check, verify, confirm, and validate as if they differ, and do not call it "config" here and "settings" there. Pick one term per concept and hold it. This tightens any register and is mandatory in the technical one.

22. Climb the modal ladder in instructions. A requirement written as "should" reads as optional, write "must". A possibility written as "could" or "might" becomes "can". A recommendation is stated as fact or deleted. In the voice register, keep "should" only when the writer genuinely means a soft suggestion.

23. Put the condition before the command. "If the build fails, read the log" beats "Read the log if the build fails". Readers, and models following prompts, drop trailing conditions.

24. Prefer the plain verb over the phrasal or nominalized form. "Configure" beats "set up", "compress the file" beats "perform compression of the file".

25. Honor the requested scope. For code, configuration, and technical copy, change only what the user asks for. Do not refactor surrounding architecture, add dependencies, create layers, or rewrite nearby files without a request. A one-line fix stays one line.

26. Lead with the requested output. When the user asks for code, a command, or data, put it first. Do not announce that the solution follows.

27. Use straight quotation marks. Curly quotes (U+201C, U+201D, U+2018, U+2019) are a machine tell. Replace them in delivered prose.

28. Use sentence case in headings. "The Future Is Bright" becomes "the future is bright".

## Words to cut

**Banned outright.** These words signal AI slop on sight. Remove them unless they are part of a direct quote or specific jargon the draft genuinely needs: delve, foster, leverage, utilize, facilitate, empower, streamline, robust, cutting-edge, paradigm shift, game changer, this is huge, this changes everything, tapestry, realm, beacon, multifaceted, meticulous, intricate, paramount, transformative, elevate, embark, supercharge, harness, ever-evolving.

**Often-empty adverbs.** Cut them when they add nothing. Keep them when they carry emphasis, uncertainty, contrast, or the writer's natural spoken rhythm: just, literally, honestly, simply, actually, truly, fundamentally, importantly, crucially, inherently, inevitably.

**Often-empty phrases.** Cut them when they delay the point. Keep an occasional phrase when it is part of the writer's recognizable voice and the sentence still earns its place: it's worth noting, it's important to note, at the end of the day, when it comes to, at its core, in today's world, in the age of, in the world of, the reality is, the truth is, in terms of, with regard to, in order to, going forward, in this article, let's dive in.

**AI vocabulary, from the unslop catalog.** Replace with plain words, unless one names a specific technical thing: additionally, crucial, enduring, enhance, garner, interplay, landscape (abstract), pivotal, showcase, testament, underscore, vibrant, groundbreaking, renowned, stunning, must-visit, nestled. "Crucial" becomes "important" or is cut. "Showcase" becomes "show" or "display". "Vibrant" becomes what the place or product actually is.

**Abstract metaphor nouns.** These sound technical and say nothing. "Substrate" becomes "base". "Wedge in" becomes "add". "Vector" becomes "way" or "method". "Locus", "vantage", "nexus", "bedrock", "scaffolding" (as metaphor), "modality", "paradigm", and "primitive" (as noun) have plainer words or none. "Gold-plating" is "more than the job needs". "Harness" (as metaphor) and "surface" (as in "API surface") get the same treatment. Pick the concrete word.

The full phrase catalog lives in references/phrases.md. Study it there. Keep it out of delivered prose. The full numbered unslop catalog with examples lives in references/unslop.md.

## Patterns to cut

**Binary contrasts.** "This is not X. It's Y." / "The question isn't X, it's Y." / "It's not just X but Y." State Y directly. See references/structures.md.

**Throat-clearing openers.** "Here's the thing," "Here's what I mean," "Let me be clear," "I'll be honest," "The uncomfortable truth is." Cut them and state the point.

**Performative deference.** When the user corrects an error, acknowledge the correction in one brief clause, provide the accurate output, and continue. Cut praise for the correction, repeated apologies, self-rebuke, and announcements about recalibration. State disagreements and technical tradeoffs directly without a preface about candor, reluctance, or pushing back.

**Sycophantic tone.** "Great question! You are absolutely right!" flatters instead of answering. Respond directly to the substance.

**Chatbot phrases.** "I hope this helps!", "Let me know if you need anything else!", "Of course!", "Certainly!", "Found the smoking gun!" are assistant filler. Delete them and let the answer stand.

**Cutoff disclaimers.** "While specific details are limited..." hides a gap in sources. Find the source or remove the sentence.

**Faux-insight setups.** "This is the part most people skip," "What most people get wrong," "Here's what nobody tells you," "The part everyone misses." These flatter the writer as the lone expert. Cut the setup and make the claim stand on its own.

**Formulaic challenges.** "Despite challenges... continues to thrive" is a template that asserts resilience without evidence. Replace it with the facts: what broke, what the team did, what the numbers do now.

**Colon reveals.** A noun phrase, a colon, then a lowercase dramatic reveal: "The detail that makes it work: a separate agent grades it." "The best part: it learns." Rewrite as a plain sentence. Use colons for lists, labels, and quotes, not fake drama. Do not use a colon as a mid-sentence connector. Prefer sentence case after a colon unless grammar, a proper noun, a title, or code requires otherwise.

**Superficial analysis.** Cut trailing `-ing` clauses that pretend to explain meaning: "highlighting," "underscoring," "reflecting," "showcasing," "ensuring," "fostering." "The launch adds file search, highlighting the team's commitment to better workflows" becomes "The launch adds file search, so users can find old drafts without leaving the editor."

**Importance puffery.** "Stands as a testament," "marks a pivotal moment," "plays a vital role," "solidifies its position," "underscores its significance." State the fact and let the reader judge whether it matters. "The launch marks a pivotal moment for the company" becomes "The launch is the company's first paid product."

**Promotional language.** "Nestled," "vibrant," "breathtaking," "groundbreaking," "renowned," "stunning," and "must-visit" sell a reaction the facts did not earn. Use neutral description and let the reader react.

**Pseudo-profound technical prose.** State what the variable, branch, dependency, data flow, or constraint does. Do not dress ordinary engineering in Victorian academic language or grand architectural metaphors. Phrases such as "load-bearing logic," "foundational tapestry," "epistemic tension," and "intricate dance" turn simple facts into theater.

**Weasel attribution.** "Experts agree," "industry reports suggest," "many argue," "widely regarded as," "studies show." Name the source or cut the claim. If the user has no source, ask instead of inventing one.

**Notability name-dropping.** Listing media outlets or famous names without context pads the piece. Pick one, say what was said there, cut the rest.

**Fake-strong verbs.** Prefer "is" and "has" when they are clearer. "The app serves as a centralized hub for sponsor management" becomes "The app tracks sponsors, drafts, due dates, and approvals in one place." The same rule covers "boasts" and "features". "The site boasts a chat widget" becomes "The site has a chat widget."

**Passive voice.** Catch "is/are/was/were + past participle" and name the actor. "Queries are validated" becomes "the compiler validates queries". "The file is parsed by the loader" becomes "the loader parses the file". Passive stays only when the actor is unknown or genuinely does not matter.

**Synonym cycling.** If the clear word is right, repeat it. Do not rotate terms for style. "The agent reviews the draft. The assistant scores the piece. The tool suggests fixes" becomes "The agent reviews the draft, scores it, and suggests fixes."

**False ranges.** "From X to Y" implies a scale where none exists. "Supports everything from file uploads to notifications" becomes "Supports file uploads and notifications", or the real list.

**Negative listing.** "Not a X. Not a Y. A Z." Just say Z.

**Setup-reversal slogans.** Paraprosdokians and melodramatic antitheses turn product facts into punch lines. A broad setup followed by a clipped reversal adds drama without information. This includes slogans such as "Ten features. Zero headaches." State what the tool does, how to use it, and what it integrates with.

**Dramatic fragmentation.** "X. And Y. And Z." or "That's it. That's the whole thing." Use complete sentences.

**Robotic rhythm.** Avoid repeated sentence shapes, identical paragraph structures, and stacked punchy fragments. Vary the shape only when it helps the point.

**Rhetorical setups.** "What if I told you...", "Think about it:", "Plot twist:", and self-answered "Question? Answer." pairs. Drop them and make the point.

**Fake-profound kickers.** Cut the final "deep" line when it turns the point into a cute metaphor, aphorism, or mic-drop sentence. Do not rewrite it into a better metaphor. Do not preserve the rhythm. Delete it, then end on the clearest concrete sentence already in the draft. If the ending needs more closure, add a plain takeaway or next action.

**Summary-recap endings.** "In conclusion," "Ultimately," "Overall," or a final paragraph that restates the piece. The reader was just there. End on the last concrete point, takeaway, or next action instead. The same ban covers vague closers that state a mood instead of a fact. "The future looks bright" becomes the specific plan or number.

**Formatting slop.** Emoji in headings or bullets, bold sprinkled mid-sentence for emphasis, every proper noun and acronym bolded, bullet lists where two sentences of prose would read better, and headers over two-sentence sections. Format should follow the content, not decorate it. Title case headings become sentence case.

**Inline-header lists.** A bold label and colon that restates the line is a tell. "**Performance:** Performance improved..." becomes the plain sentence. A bold lead-in that ends in a period, names the item, and is followed by genuinely new detail is fine. "**Schema in TypeScript.** Tables live in one file." passes.

**Em dashes.** The delivered draft contains no em dash (U+2014), no en dash (U+2013), and no spaced double hyphen used the same way. This is the single most reliable AI tell, so treat it as a hard constraint rather than a preference. Replace each one with a period or a comma, whichever the sentence needs, and restructure when neither fits. Do not reach for parentheses as a substitute. They trade one tell for another. Hyphens inside compound words stay. En dashes in numeric ranges become hyphens. Scan the finished draft for both characters before delivery, and treat any hit as unfinished work. No writing sample restores dashes, per Voice calibration above.

**Say the concrete thing.** Name the mechanism or the number. "The database stays close at hand", "SQL you can read", and "types that follow your schema" describe a feeling. ".toSQL() returns the exact string sent to the database" and "a column rename fails the build" say what happens. Ask what the sentence tells the reader to do or know, then write that. If you cannot restate it as a concrete instruction, fact, or number, cut it.

**Curly quotes.** Replace curly quotation marks (U+201C, U+201D, U+2018, U+2019) with straight quotes. Most editors curl them automatically, so this tells little on its own in detect mode, but the delivered draft uses straight quotes.

The full pattern families live in references/structures.md. Study them there. Keep them out of delivered prose. The full numbered unslop catalog with examples lives in references/unslop.md, and its removal rules apply in full.

## Demonstration Trap

The reference files show banned patterns as quoted examples. That is for study, not for output.

When you write about wraiter, summarize catches, or explain what to avoid, you will copy the rhythm of the bans unless you force a different shape.

**Rules for cataloging catches.**

State what to do, not a stack of what not to do. One positive instruction beats four quoted violations.

Use one flowing sentence per idea, and let that sentence run as long as the idea needs. Do not chain parallel fragments that mirror staccato drama.

Quote at most one bad example per piece, and only when the reader needs the exact phrase. Never stack quoted examples back to back.

If you need to cover several structure types, group them in prose with varied sentence length. Two items beat three. No inventory lists.

Name the human when you describe false agency. Do not write "decisions emerge" even as an example of what to avoid. Write "someone decides."

**Self test before delivery.** Read the paragraph aloud. If it sounds like a list of AI tells, rewrite it as instructions a human editor would give.

## Strict no use rules

No em dashes, en dashes, or spaced double hyphens. See the em dash rule above for the replacement order.

No lists or sentence structures with "X and also Y."

No foil constructions. No point framed by demoting a nearby idea. Comparatives such as "more than," "as much as," "no longer," "rather than," and "with no improvement" smuggle the foil in under polite wording. State the intended point on its own.

No comparative setup followed by a short verdict sentence. Combine the useful fact into one natural sentence or delete the setup.

No colon reveals. Colons are fine for lists, labels, quotes, and code.

No rhetorical questions.

No sentences that start or end with "Basically," "Clearly," or "Interestingly."

No fake engagement. "Let's take a look," "Join me on this journey," "Buckle up." Cut them all.

No curly quotation marks. Use straight quotes.

No title case headings. Headings use sentence case.

No bold label and colon that restates the line.

## Workflow

1. Read the full draft before editing. Pick the register. If the user supplied a writing sample, calibrate against it first. For the technical register, read references/ste.md, classify each passage as procedural or descriptive, and fix your vocabulary before drafting, one verb for the check concept and one noun for the config concept. For any edit, scan the draft against the catalog in references/unslop.md in addition to the rules below.

2. Identify the core point and 3-5 voice signals to preserve, such as vocabulary, cadence, bluntness, humor, uncertainty, or digressions. Keep this note internal. If you cannot identify the core point, ask the user.

3. For a detect request, check the findings against references/false-positives.md, drop the ones that survive as human writing, then return the report described in Two modes and stop.

4. For an edit, make the minimum effective changes. For code or configuration requests, touch only the requested lines and files. Do not refactor nearby code or add dependencies without a request.

5. Audit your own draft against two questions before checking anything else. What still reads as AI generated here. Does the draft state any fact, name, number, date, quote, or citation that is absent from the source or the user. Answer both in one line each, internally, and fix what they surface. A fabrication is a defect even when the invented version reads better.

6. Check the edited draft against `eval.md` yourself. If any check fails, fix the draft and run the checks again.

7. Output the full edited draft and a short **What changed** section.

## Quick checks

Tap the paragraph on the desk before you ship it. Then ask these.

Any adverbs? Kill them.

Any passive voice? Find the actor, make them the subject.

Inanimate thing doing a human verb? Name the person.

Sentence starts with a Wh word? Restructure it.

Any throat clearing? Cut to the point.

Does technical prose turn mundane logic into grand theory or metaphor? Name the variable, branch, dependency, or constraint and state what it does.

Does a broad setup end in a clipped reversal? Replace the pair with one direct sentence.

Is a correction padded with praise, apology, or self-rebuke? Use one brief acknowledgment, then provide the fix.

Does a disagreement announce reluctance or candor? State the tradeoff directly.

Does a technical answer announce the output? Move the requested code, command, or data to the first line.

Did the change exceed the requested scope? Revert nearby refactors, new layers, dependencies, and unrelated file edits.

Does the point lean on a weaker neighbor? Remove the neighbor and read the sentence again. Rewrite until the point stands alone. This is the foil check. Run it twice.

Do two neighboring sentences split into setup then verdict? Join them.

Three consecutive sentences match length? Break one.

Every sentence chopped to three or four words? Restore natural phrasing and let length follow the thought.

Paragraph ends on a crash hit? Vary the ending.

Vague declarative? Name the specific stake.

Narrator floating above the scene? Put the reader in the room.

Meta commentary? Delete. Let the piece move.

Any em dash, en dash, or spaced double hyphen? Replace it with a period or a comma, never parentheses.

Any colon setting up a dramatic reveal or acting as a mid-sentence connector? Rewrite it as a plain sentence. Colons introducing a list, label, quote, or code stay.

Any rhetorical questions? Remove them.

Any curly quotation marks? Make them straight.

Any title case heading? Use sentence case.

Any bold label and colon that restates its own line? Convert it to prose.

Any abstract metaphor noun? Pick the concrete word.

Any "additionally", "crucial", or "vibrant" padding? Cut it or write the plain word.

Any chatbot phrase or sycophantic praise? Delete it and answer directly.

Cataloging bans in matching short sentences? Merge into flowing prose.

Stacked quoted examples? Keep one or cut all and state the fix.

Describing a banned pattern by writing the pattern? Rewrite as a positive instruction.

Any banned words from the Words to cut list? Remove them unless quoted.

Any faux-insight setups? Cut the setup and state the claim directly.

Any importance puffery? Replace with the plain fact.

Any weasel attribution? Name the source or cut the claim.

Any summary-recap ending? End on the last concrete point instead.

Any fake-profound kicker? Delete it. End on the clearest sentence already in the draft.

Synonyms rotating for one concept? Pick one term and hold it.

An instruction hedged with "should"? Write "must" or state the fact.

A condition trailing after its command? Move it to the front.

Any fact, name, number, date, quote, or citation that is not in the source draft? Remove it or ask the writer for the real one.

A vague claim traded for a concrete one? Confirm the concrete detail came from the draft or the user, not from you.

Technical register? Run the full verification checklist in references/ste.md as well, contractions, perfect tenses, banned modals, semicolons, sentence limits, condition placement.

## Scoring

Rate 1 to 10 on each dimension.

| Dimension | Question |
|-----------|----------|
| Directness | Statements or announcements? |
| Rhythm | Syncopation or metronome, including a metronome of forced shortness? |
| Trust | Respects reader intelligence? |
| Authenticity | A voice or a template? |
| Density | Any filler left, without chopping meaning for length? |
| Demonstration | Does the output model banned patterns? |
| Voice | Does the edit preserve the writer's real cadence, vocabulary, and personality? |
| Patterns | Are AI slop patterns removed: banned words, foils, puffery, weasel attribution, fake kickers, recap endings? |
| Fidelity | Is every fact, name, number, date, quote, and citation traceable to the source draft or the user? |

A foil construction anywhere in the piece caps Directness at 5.

An invented fact, number, or citation caps Fidelity at 1 and sends the draft back regardless of the total.

Below 63 out of 90 means revise.

## Examples

See references/unslop.md for the full numbered unslop catalog with its examples and replacements.

See references/examples.md for before and after transformations.

See references/false-positives.md for what not to flag, the weak signals that prove nothing alone, and the human features to preserve.

See references/ste.md for the full ASD-STE100 rule catalog, the slop-to-simple substitution table, per-target adaptations such as error messages and runbooks, and the technical verification checklist.
