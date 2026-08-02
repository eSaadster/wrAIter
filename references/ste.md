# ASD-STE100 Simplified Technical English rules

Apply this file when the draft is technical text. Documentation, READMEs, runbooks, procedures, error messages, release notes, incident reports, API guides, and agent instructions. Adapted from ASD-STE100 Issue 9 (2025-01-15) with software examples. The official standard is a free download at asd-ste100.org. This skill is unofficial and not endorsed by ASD or STEMG.

STE is the controlled language that aerospace manufacturers use for maintenance manuals. The rules exist so a tired reader who is not a native English speaker cannot misread an instruction. Each sentence must survive one read. As a side effect the rules remove AI slop, which is why they belong in this skill.

## Two modes

**Pragmatic (default).** Docs, READMEs, error messages. Apply all structural rules. Domain words stay ("idempotent", "webhook").

**Strict.** The user names STE, ASD-STE100, or compliance. Apply structural rules plus full vocabulary discipline, and tell the user that full compliance needs the official dictionary at asd-ste100.org.

## Step 1, classify the text

Every other rule depends on this split. Do not mix the two in one passage. A "Getting started" section is procedural. An "Architecture" section is descriptive. A note inside a procedure is descriptive.

**Procedural (instructions).** Tell the reader what to do. Imperative verbs ("Install the pump."). Maximum 20 words per sentence. One instruction per sentence unless two actions happen at the same time.

**Descriptive (explanations).** Explain what a thing is or does. Simple present, past, or future. Never imperative. Maximum 25 words per sentence. One topic per paragraph, one new fact per sentence, maximum six sentences per paragraph.

## Step 2, fix vocabulary before drafting

One word, one meaning, one part of speech. Before you draft, pick ONE verb for the check/verify/confirm/validate concept and ONE noun for config/settings, and use no other word for those concepts in the whole document.

Collapse these common rotations to one term each:

- check / verify / confirm / validate / ensure, pick one
- config / configuration / settings / options, pick one
- delete / remove / drop / destroy, one per meaning, kept consistent
- error / issue / problem / failure, "error" for errors, "failure" for failed operations
- run / execute / invoke / launch, pick one
- show / display / render / present, pick one

## The rule catalog

### Words (Rules 1.1-1.14)

- 1.1-1.4 Use only approved words, in their listed part of speech, approved meaning, and approved forms.
- 1.5 / 1.12 You can use domain words as technical nouns ("webhook", "commit") and technical verbs ("deploy", "compile").
- 1.7 Do not use technical nouns as verbs. 1.13 Do not use technical verbs as nouns.
- 1.9 When you pick a technical noun, pick a short and clear one. 1.10 No regional, slang, or jargon words as technical nouns.
- 1.11 One item, one name. Do not call it "config" here and "settings" there.
- 1.14 Use American English spelling.

Before: "You can webhook the event, then do a deploy." After: "Send the event to the webhook. Then deploy the service."

### Multi-word nouns (Rules 2.1-2.2)

Write multi-word nouns of three words or fewer. Break longer chains with prepositions. "The connection pool timeout configuration value" becomes "the timeout value for the connection pool". When a technical noun needs more than three words, write it in full once, then give a short form.

### Verbs (Rules 3.1-3.7)

- 3.2 Use only infinitive, imperative, simple present, simple past, simple future, and past participle as adjective.
- 3.3 Use the past participle only as an adjective ("the cached response").
- 3.4 No complex constructions. No present perfect, no "is to be installed", no "is being rebuilt".
- 3.5 Use an "-ing" form only as a technical noun or inside one ("logging"). Never as a verb, and never as a trailing clause (", making restarts unnecessary").
- 3.6 Active voice. In descriptive text passive is legal only when the agent is unknown.
- 3.7 Describe an action with a verb, not a noun. "Compress the file", not "perform compression of the file".

Approved modals: can, will, must. Banned: should, would, may, might, could. The modal ladder:

- should (requirement) becomes must
- should (recommendation): delete it, or state it as fact. "X is better because Y."
- may / might / could (possibility) becomes can
- may (permission) becomes can
- would (hypothetical): restructure. "If X occurs, Y occurs."

This matters double for agent instructions. Models read "should" as optional.

Before: "The migration has completed and the table is being rebuilt." After: "The migration is complete. The database rebuilds the table."
Before: "The temperature must be adjusted." After: "Adjust the temperature."

### Sentences (Rules 4.1-4.5)

- 4.1 Write short and clear sentences.
- 4.2 Do not omit words or use contractions to shorten sentences. Keep articles, keep "that". This is the anti-terseness rule. STE is short sentences with complete grammar, not telegraph style. Wrong shortening: "Ensure file exists before running." STE: "Make sure that the file exists before you run the command."
- 4.3 Use a vertical list for complex text.
- 4.4 Use connecting words between related sentences ("Then", "As a result").
- 4.5 Put an article or a demonstrative adjective before nouns where applicable.

### Procedural writing (Rules 5.1-5.5)

- 5.1 Maximum 20 words per sentence, warnings included.
- 5.2 One instruction per sentence, unless two actions happen at the same time.
- 5.3 Write instructions in the imperative. "Run the migration."
- 5.4 Put a required condition before the command, divided by a comma. "If the build fails, read the log."
- 5.5 Notes give information, never instructions. Notes get the 25-word limit.

Before: "You'll want to grab the API key from the dashboard before configuring the client, which you can do under Settings." After: "Get the API key from the dashboard, under Settings. Then configure the client with this key."

### Descriptive writing (Rules 6.1-6.6)

Give information gradually, one new fact per sentence. Maximum 25 words per sentence. One topic per paragraph. Maximum six sentences per paragraph. No imperative in descriptive text.

### Safety instructions (Rules 7.1-7.3)

Use a word that shows the risk level. WARNING means injury, CAUTION means damage. Start with a clear command or condition, then give the risk. Never bury the instruction after the explanation. The pattern transfers to destructive CLI flags, irreversible migrations, and dangerous API options.

Before: "Note that data loss may occur in some circumstances if the destructive flag happens to be enabled when running against production." After: "CAUTION. Do not use the `--force` flag against production. The flag deletes rows that do not match the source."

### Punctuation and word count (Rules 8.1-8.7)

- 8.1 All standard punctuation is legal except the semicolon. Write two sentences instead.
- 8.5 Text inside parentheses counts as one word.
- 8.6 Count as one word each: numbers, numbers with units, abbreviations, identifiers, quoted text, titles, labels, proper nouns. A backticked command counts as one word, so long identifiers do not blow the sentence budget.
- 8.7 A hyphenated word counts as one word.

### Writing practices (Rules 9.1-9.4, GR-1 to GR-8)

- 9.1 When a word-for-word replacement does not work, restructure the sentence.
- 9.3 Do not build phrasal verbs. "Go down" becomes "decrease". "Set up" becomes "install" or "configure".
- 9.4 Keep one consistent style and terminology through the whole document.
- GR-1 to GR-8. Keep the conjunction "that". Give pronouns clear referents. Prefer "this + noun" over bare "this". Avoid Latin abbreviations. Use inclusive language. Use the possessive apostrophe only when you are sure it is correct.
- GR-6 for software docs. "e.g." becomes "for example". "i.e." becomes "that is". Delete "etc." and name the items or write "and more".

## Known part-of-speech rulings

- test, check, work are nouns only. "Do a test", not "test the pump". "Check that X" becomes "make sure that X".
- help is a verb only. For the noun write "aid", as in "with the aid of".
- fall means "to move down by gravity" only, never "decrease".
- follow means "to come after" only, never "obey". Write "obey the instructions".
- above and below are physical positions only. For limits write "more than" and "less than".

## Slop-to-simple substitutions

This table maps words AI docs overuse to plain replacements. If the word carries no fact, delete it instead of replacing it.

| Slop | Write instead |
|---|---|
| leverage, utilize | use |
| in order to | to |
| prior to | before |
| ensure | make sure that |
| it is worth noting that, it's important to, crucially | delete, state the fact |
| simply, just, easily, seamlessly, effortlessly | delete |
| robust, powerful, comprehensive, performant | delete, or give the measurable property |
| functionality | function, feature |
| enables you to, allows you to | you can |
| is designed to, aims to | delete, say what it does |
| facilitate | help, make possible |
| dive into, delve into | read, examine |
| when it comes to | for |
| in the event that | if |
| due to the fact that | because |
| as needed, as necessary | state the condition |
| and/or | pick one, or write "X, or Y, or both" |
| e.g. / i.e. / etc. | for example / that is / name the items |
| gracefully handles | say what it does, "retries three times, then stops" |
| out of the box | by default |
| under the hood | internally |
| blazingly fast, state-of-the-art | fast, with the number, or delete |
| streamline | make simpler, make faster |
| plethora, myriad | many |
| addresses the issue, tackles | corrects the fault, removes the error |

## Untouchables

Leave these exact, even when they break vocabulary rules: code blocks, inline code, identifiers, CLI commands, flags, file paths, quoted error messages and log lines, product names, API endpoint names, config keys, numbers with units.

## Adaptations by target

**Error messages and CLI output.** Procedural, the highest-value target. An error message is a 2 a.m. instruction to a stressed reader. State what happened in simple past, state the cause if known, give the fix as an imperative. No "Oops", no "Please ensure", no apology filler. Before: "Oops! Something went wrong while attempting to establish a connection. Please ensure your credentials are properly configured and try again." After: "Connection to the database failed. The password for user `app` was not correct. Set `DB_PASSWORD` and connect again."

**Runbooks.** Strict-leaning procedural, STE's home turf. Every step imperative, one instruction per step, conditions first, warnings before the step with the command first and the risk second. The 20-word limit is enforced hard because an operator under pager stress reads each sentence once.

**Incident reports and postmortems.** Descriptive, simple past only. A timeline in present perfect hides when things happened. Before: "We have identified an issue that may have impacted some users' ability to access the service." After: "Between 14:02 and 14:31 UTC, 12% of requests failed. A deploy at 14:00 removed the cache warmup step." State what is known and say "unknown" for the rest.

**Commit messages and PR descriptions.** Imperative subject line, plain past facts in the body with the 25-word limit. Delete "this PR aims to".

**Release notes and changelogs.** Descriptive. One entry, one change, one sentence where possible. Breaking changes follow the warning pattern, command first: "Update your calls to `v2/users`. The `name` field split into `first_name` and `last_name`."

**Agent instructions (prompts, AGENTS.md, skills).** Procedural. A system prompt is a procedure for a reader that cannot ask questions. One instruction per sentence keeps rules independently quotable. One word one meaning stops the model from treating "check", "verify", and "validate" as three operations. Condition-first beats trailing conditions, which models drop. No "should", write "must" or delete the rule.

**Support macros and status updates.** Descriptive, 25-word limit. No "we sincerely apologize for any inconvenience this may have caused". Write "The API was down for 18 minutes. Uploads made during this time were saved and will process today."

**UI copy and empty states.** Procedural with hard length limits. Buttons and labels are technical names and exempt. "No projects yet. Create a project to start."

**Translation prep.** Strict mode. One meaning per word plus complete grammar removes most translation ambiguity and cuts localization cost.

## Verification checklist

Run this pass on every technical draft before you deliver it, mechanical checks first.

Search the draft for each pattern. Every hit outside code blocks and quoted text is a violation.

| Search for | Violation | Fix |
|---|---|---|
| 'll, 're, 've, n't, it's | Contraction (4.2) | Expand it. |
| has been, have been, had been | Perfect tense (3.4) | Simple past or simple present. |
| should, would, may, might, could | Unapproved modal (3.2) | Use the modal ladder. |
| is being, are being, was being | Progressive passive (3.4, 3.5) | Active, simple tense. |
| ", making", ", allowing", ", enabling", ", ensuring" | "-ing" clause as verb (3.5) | New sentence with a real subject. |
| semicolon | Rule 8.1 | Two sentences. |
| e.g., i.e., etc. | Latin abbreviation (GR-6) | "for example", "that is", name the items. |
| simply, easily, seamlessly, robust | Filler | Delete. |
| mid-sentence "if" or "when" | Trailing condition (5.4) | Move the condition to the start, add a comma. |

Countable checks. Count words in the three longest sentences against the 20/25 limits, backticked text counts as one word. Maximum six sentences per paragraph. Break noun chains over three words. One instruction per sentence.

Judgment checks. Each passage is cleanly procedural or descriptive. Passive only where the agent is unknown in descriptive text. Every condition stands before its command. One term per concept across the document. Warnings put the command first. Articles and "that" are present, no telegraph style. Untouchables are unchanged.

When reporting violations in detect mode, give the rule number, the offending text, and a compliant rewrite. Cite only rule numbers that appear in this file. Models invent STE rule numbers from memory, so never cite one you cannot see here. When the user asked for STE compliance, end with this statement. "No tool can guarantee ASD-STE100 compliance. Final approval rests with the writer. The official standard is a free download at asd-ste100.org."

## Where STE does not fit

Marketing pages, launch posts, blog voice, brand writing, personal essays. STE deletes persuasion and personality by design. For those, use the voice rules in SKILL.md alone. When a user asks for STE on marketing text, say so and offer it for the docs instead.
