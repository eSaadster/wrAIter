# What not to flag

Every pattern in this skill fires on human writing sometimes. A careful person with a formal education and a copy of a style guide will trip half of them in a single essay. This file is the brake.

Two rules govern the whole file. Report clusters, not isolated hits. And when a passage could be either, leave it alone, because over-editing destroys the exact features that make prose sound like a person.

## Weak evidence on its own

**Perfect grammar and consistent style.** Polish is not authorship. Copy editors exist, and so do careful writers.

**Formal or unusual vocabulary.** This skill bans a specific set of words that models overuse. It does not ban difficult words. Leave "ostensibly," "apropos," and "recondite" alone. A writer reaching for a precise word is doing the job.

**One transition word.** A single "however" or "moreover" means nothing. Four "additionally" in six paragraphs means something.

**Mixed casual and formal register in one piece.** Often a person in a technical field, a writer working in a second language, a young writer, or ordinary neurodivergent prose habits. Models are more consistent than people, not less.

**Bland prose.** Dryness is not a tell. AI prose has specific fingerprints, and a dull memo without them is a dull memo.

**Curly quotation marks.** Most editors curl them automatically. Count them only next to other evidence.

**One em dash.** Plenty of journalists and essayists use them constantly. The dash rule in this skill governs what you deliver, not what you accuse.

**One short emphatic sentence.** Flag staccato only when the fragments stack.

**Unsourced claims.** Most writing is unsourced. Ask for a source rather than treating the absence as evidence of a model.

**Three-item lists.** Some things genuinely come in threes. Flag the triplet when it recurs as a rhythm across the piece.

**Passive voice in the technical register.** Some procedures have no useful actor. "The file is written to disk" is fine when naming the writer adds nothing.

**Text written before December 2022.** Check the date before you audit the prose.

## Secondhand text, never edit it

Do not rewrite a watched phrase when it appears inside a quotation, a title, a proper name, a code block, a citation, or an example where the phrase is under discussion rather than in use. This skill's own reference files are full of banned words for exactly this reason.

## Signs of a human, preserve these

When you see these, lean toward leaving the passage as it is.

**Specific, unusual, hard-to-fabricate detail.** A street address, an odd brand name, a number with an awkward remainder, a quote that does not quite fit. Models round detail off. People hoard it.

**Mixed feelings and unresolved tension.** "It works and it still bothers me, and I cannot say why." Models resolve; people sit in it.

**Dated, era-bound references.** Slang, in-jokes, and product names that pin the writing to one year and one subculture.

**First-person editorial choices the writer could defend.** "I cut the benchmark section because nobody ran it twice."

**Genuine asides, parentheticals, and self-corrections.** A writer interrupting themselves is one of the hardest things for a model to fake and one of the easiest things for an editor to delete.

**Real variation in sentence and paragraph length.** Long, then short, then a fragment, then a paragraph that runs half a page.

**Profanity, bluntness, and jokes that a professional editor would soften.** These belong to the writer.

## How to use this in Detect mode

Report a finding when the pattern is unambiguous, such as "I hope this helps" left in the text, a testament to something, or a negative parallelism.

Report a finding as tentative when it is one of the weak signals above and it sits alone, and say which stronger evidence would settle it.

Report the piece as clean when only weak signals appear. Say so plainly and name the human features you found. A writer who gets accused of using a model for writing well stops trusting the audit.
