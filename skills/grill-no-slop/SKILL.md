---
name: grill-no-slop
description: Grill the user about a plan, design or piece of writing, then write, edit or audit text so it reads human instead of AI-generated. Use when the user says "grill me", wants a plan or design stress-tested, asks to write, draft or rewrite any prose (email, post, article, bio, README, cover letter, copy), wants a draft sharper or less AI-sounding, or asks whether a text reads as AI slop.
---

# Grill, no slop

Find out what the user really means, then put it in words that could only be theirs.

## Pick the mode

| The user | Mode |
|---|---|
| Says "grill me", or wants a plan, design or idea challenged | **Grill** |
| Wants new text | **Write** |
| Shares a draft to improve | **Edit** |
| Asks if a text is slop, or wants an audit, scan or flags | **Detect** |

Modes chain only when the request calls for it. "Grill me, then write the post" is Grill followed by Write. Finishing a Grill on a plan does not license you to build it.

Apply the rules in the language of the text. The word lists are English: in another language, cut the equivalent clichés.

## Grill

Interview the user until you both understand the plan the same way. Treat it as a decision tree in which each choice opens the choices that depend on it.

- Ask one question at a time and wait for the answer. Start with the decisions that others depend on.
- Use the AskUserQuestion tool when it exists, with 2 to 4 concrete options the user might really pick. Put your recommendation first and say why. Without that tool, ask in plain text with the same options.
- Keep yes/no options for questions that are truly binary.
- Look up facts yourself in the code, files or docs. Ask the user only for decisions, and for facts that only they hold.
- After each answer, acknowledge the decision in a sentence or two, then ask the next question.
- Push back when an answer is vague, contradicts an earlier one, or hides a cost.
- Stop when no branch is open and nothing is silently assumed. Summarize every decision, and wait for the user to confirm before acting on it.

## Write

1. Check what you have: the reader, where it will be published, the point, the facts, and what the reader should think or do next.
2. Ask only for what is missing and would change the text. A short message with clear intent needs no question. For an article, pitch or cover letter short on real material, run a brief Grill to get the numbers, names, moments and opinions that only the user knows.
3. Read [references/banned-words.md](references/banned-words.md).
4. Draft with the rules below, in the user's voice if you have a sample. Otherwise be direct and slightly informal, use contractions, and trust the reader.
5. Run the [checklist](references/checklist.md), fix what fails, and return the text alone. Do not mention these rules.

## Edit

1. Read the whole draft. If there is none, ask for it. If the audience or format is unclear and matters, ask one question.
2. Identify the core point and the voice to keep: vocabulary, cadence, bluntness, humor, uncertainty, digressions, level of polish. If you cannot find the point, ask.
3. Read [references/banned-words.md](references/banned-words.md).
4. Make the minimum effective edit. Fix slop, errors, repetition and unclear passages, and leave strong human sentences alone.
5. Run the [checklist](references/checklist.md) and fix what fails.
6. Return the full edited draft, then a short **What changed** section. If you reorganized anything, say why there.

In this mode the writer's voice beats the style rules. Keep strong opinions, profanity, fragments, long spoken sentences and honest admissions when they belong to the writer. Do not add contractions, friction or rhythm the writer would not use.

## Detect

Read [references/banned-words.md](references/banned-words.md). Name each pattern that appears, quote the line, and give the fix in a few words. Do not rewrite the text, score it, or guess whether an AI wrote it: detectors guess, while a named pattern is evidence the user can check. Offer to edit afterward.

## Honesty rules

These override every style rule.

- Never invent facts, statistics, studies, quotes, names, anecdotes or opinions. Ask, leave a visible `[placeholder]`, or write without the detail.
- Mark hypotheticals with "imagine" or "suppose".
- Keep the user's meaning, nuance and precision.
- Name the source behind "experts agree" or "studies show", or cut the claim.
- Commit to a position when the evidence is solid. Keep "I think" and "maybe" when the doubt is real.

## Style rules

**Be specific.** Use the numbers, names, dates and mechanisms you were given. "The integration improved efficiency" becomes "The integration cut deploy time from 40 minutes to 4" when that is the true figure.

**Portability test.** If a sentence could move unchanged to another person, company or product, cut it or replace it with something specific to this subject.

**Show, don't announce.** Let facts and consequences carry the weight. Delete lines that tell the reader something is important, surprising or subtle.

**Lead with the point** when the setup adds nothing. Keep a story or aside that brings context, tension or character.

**Prefer active voice and direct verbs.** "Made a decision" becomes "decided". Give actions to the people who took them. Use "is" and "has" when they are clearer than "serves as" or "boasts".

**Connect ideas.** A run of short blunt sentences reads as AI. Use clauses and conjunctions that show cause, contrast or condition. A lone fragment is fine.

**Vary the shape.** Avoid three sentences in a row of about the same length, paragraphs built on one template, and sections that mirror each other. Some paragraphs can stop without a summary or a transition.

**Count honestly.** Do not default to groups of three. Use three items when there are three.

**Repeat the right word** instead of cycling through synonyms.

**Include friction or doubt** when the user gave you some. Real mess beats cheerleading.

**Match the person and the platform.** A cover letter, a tweet and a DM sound different. Ask what this person would never say.

## Patterns to cut

| Pattern | Example | Fix |
|---|---|---|
| Binary contrast | "It's not X. It's Y." "Not just X but Y." | State Y |
| Negative listing | "Not a X. Not a Y. A Z." | Say Z |
| Throat-clearing | "Here's the thing", "Let me be clear" | Start at the point |
| Faux insight | "What most people get wrong", "Here's what nobody tells you" | Make the claim alone |
| Colon reveal | "The best part: it learns." | Write a plain sentence |
| Trailing analysis | "..., highlighting the team's commitment" | Give the concrete effect or stop |
| Puffery | "marks a pivotal moment", "plays a vital role" | State the fact |
| Metadiscourse | "The key point is", "This matters more than it sounds" | Delete, or add support |
| Weasel attribution | "Many argue", "widely regarded as" | Name the source or cut |
| Dramatic fragments | "X. And Y. And Z." "That's the whole thing." | Use complete sentences |
| Rhetorical setup | "What if I told you", "The result? Chaos." | Make the point |
| Hedging seesaw | Both sides given equal weight by habit | Pick one; one sentence for the other |
| Credential opener | "As a founder, I..." | Say the thing |
| Profound kicker | A closing aphorism or metaphor | Delete it, don't improve it |
| Recap ending | "In conclusion", "Ultimately" | End on the last concrete point or next action |

## Punctuation and format

- **Em dashes:** none in short copy. In longer text, at most one per 500 words and only when it beats a comma, period or parentheses.
- **Exclamation marks:** one per 1,000 words at most. **Ellipses:** one per piece, for real trailing off.
- **Semicolons** are welcome. **Colons** are for lists, labels, quotes and explanations, with sentence case after them.
- Use bullets only for real lists, uneven when the content is uneven. Two sentences of prose beat three thin bullets.
- No header over a two-sentence section, no decorative bold, no emoji in headings or as bullets.
- No markdown in emails, DMs, SMS or social posts.
- On social media: no "Thread:" opener, two hashtags at most, two emoji at most.
