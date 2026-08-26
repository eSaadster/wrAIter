# wrAIter

A skill for removing AI tells from prose.

## What this is

AI writing has patterns. Predictable phrases, structures, rhythms. This skill teaches Claude or any LLM to catch and remove them while keeping natural sentence length and human rhythm.

## Skill Structure

```
wrAIter/
├── SKILL.md                    # Core instructions
├── eval.md                     # Pre-delivery checks the editor runs on itself
├── references/
│   ├── phrases.md              # Phrases to remove
│   ├── structures.md           # Structural patterns to avoid
│   ├── examples.md             # Before and after transformations
│   ├── false-positives.md      # What not to flag, and human features to preserve
│   ├── ste.md                  # ASD-STE100 Simplified Technical English
│   └── unslop.md               # The unslop AI-tell catalog and soul rules, applied in full
├── README.md
└── LICENSE
```

## Quick start

**Claude Code.** Add this folder as a skill.

**Claude Projects.** Upload SKILL.md and reference files to project knowledge.

**Custom instructions.** Copy core rules from SKILL.md.

**API calls.** Include SKILL.md in your system prompt. Reference files load on demand.

## What it catches

**Banned phrases.** Throat clearing openers, emphasis crutches, business jargon, all adverbs, vague declaratives, meta commentary. See references/phrases.md.

**Structural clichés.** Foil constructions, binary contrasts, negative listings, dramatic fragmentation, rhetorical setups, false agency, narrator from a distance voice, passive voice, forced telegraphic shortness. See references/structures.md.

**Sentence level rules.** No Wh sentence starters, no em or en dashes, no curly quotes, no staccato fragmentation, no lazy extremes, active voice required. Length follows the thought. Crisp cuts filler. It does not chop every sentence short.

**The unslop catalog.** Cutting AI tells and adding soul. The Adding soul section of SKILL.md keeps edits from landing sterile: opinions, varied rhythm, acknowledged complexity, first person, some mess, concrete specifics. See references/unslop.md for the numbered catalog applied in full.

**What it refuses to do.** It never invents a fact, number, date, quote, or citation to make a vague sentence concrete. It calibrates to your own writing sample when you give it one, and the sample outranks the skill's style rules, except the punctuation bans on dashes and curly quotes. Before flagging anything it checks the finding against references/false-positives.md, because polish, formal vocabulary, and a lone em dash are not evidence of a model.

## Scoring

Rate 1 to 10 on each dimension.

| Dimension | Question |
|-----------|----------|
| Directness | Statements or announcements? |
| Rhythm | Syncopation or metronome, including forced shortness? |
| Trust | Respects reader intelligence? |
| Authenticity | A voice or a template? |
| Density | Any filler left, without chopping meaning for length? |
| Demonstration | Does output accidentally model banned patterns? |
| Voice | Does the edit preserve the writer's real cadence, vocabulary, and personality? |
| Patterns | Are AI slop patterns removed? |
| Fidelity | Is every fact, number, and citation traceable to the source? |

Below 63 out of 90 means revise. An invented fact caps Fidelity at 1 and sends the draft back regardless of the total.

## License

MIT. Use freely, share widely.
