---
name: asd-ste100
description: Use when the user wants to convert or rewrite text into ASD-STE100 Simplified Technical English, or when text needs to be made unambiguous for machine or non-native readers.
---

# ASD-STE100 Simplified Technical English

ASD-STE100 is a controlled-language standard from the aerospace and defense
industry. It removes ambiguity by enforcing: one meaning per word, one part of
speech per word, short sentences, active voice, and no phrasal verbs.

This skill rewrites text to follow STE principles. It does not reproduce ASD's
official ~900-word dictionary (copyrighted); it applies the underlying
principles instead.

## When to use

- The user asks to convert, rewrite, or simplify text into STE / Simplified
  Technical English.
- Text is for an AI agent, translation pipeline, or non-native reader and
  misreading has a real cost (error messages, tool descriptions, procedures,
  safety text).
- Text reads as dense, hedged, jargon-heavy, or easy to misparse.

Not for creative or marketing copy where voice and nuance are the point.

## Two modes

Pick a mode; infer from text type if the user does not say. Do not announce
the mode unless the user asks for a rule table.

**Strict** — procedures, error messages, tool/function descriptions,
inter-agent instructions, safety text. Apply every rule including hard length
caps and one-word-one-meaning discipline.

**STE-flavored** — READMEs, PR descriptions, changelogs, explanatory prose.
Apply structural rules in full; treat lexical rules (approved-word dictionary)
as advisory. Keep sentence caps, active voice, simple tenses, no phrasal
verbs, no semicolons, no nominalization, no marketing adjectives. Drop the
one-word-one-meaning lockdown.

## Core rules

### Structural rules (apply always)

| Rule | Do | Don't |
|---|---|---|
| Active voice | "The agent deletes the file." | "The file is deleted (by the agent)." |
| No phrasal verbs | "Remove the panel." / "Start the job." | "Take off the panel." / "Spin up the job." |
| One instruction per sentence | "Open the file. Read line 3." | "Open the file and read line 3, then check." |
| Sentence length | ≤20 words (instructions), ≤25 words (descriptions) | Long compound/subordinate-clause sentences |
| No semicolons | Split into separate sentences | Any semicolon at all |
| Noun clusters | ≤3 words ("fuel pump valve") | 4+ word stacks ("high pressure fuel pump inlet valve assembly") |
| No ellipsis | Keep subject, verb, article explicit | Drop words to save space |
| Keep modality | "The request may have failed." stays "may have" | Promote a hedge to a fact |
| Paragraph limits | One topic per paragraph, ≤6 sentences | Multi-topic paragraphs |
| Lists for sequences | Numbered/bulleted list for 3+ steps | Bury a sequence in prose |

### Lexical rules (direction of travel; Strict mode only)

| Rule | Do | Don't |
|---|---|---|
| One word, one meaning | Pick one verb per action; reuse it | Rotate synonyms ("check"/"verify"/"confirm" for the same action) |
| One part of speech per word | "Apply oil to the valve" (oil = noun) | "Oil the valve" (oil = verb) |
| Verb, not noun | "Analyze the log." | "Perform an analysis of the log." |
| Domain terms | Keep necessary technical terms; define once | Use jargon without defining it |

### Simple tenses

Use infinitive, imperative, simple present, simple past, simple future, past
participle as adjective. Avoid present perfect and compound forms ("we
received", not "we have received"). Exception: keep the compound form when it
carries information the simple form cannot (current relevance, or a hedge like
"may have failed") — flag the departure.

## Scan checklist

Check all six before rewriting:

1. **Synonym rotation** — same thing gets several names. Pick one, use it always.
2. **Hedge stacking** — helper verbs/qualifiers pile up. State the claim or delete it.
3. **Nominalization** — action frozen into a noun ("perform an analysis of"). Use the verb ("analyze").
4. **Marketing adjectives** — seamless, robust, powerful, cutting-edge. Delete or replace with measurement.
5. **Run-on sentences** — several ideas joined by semicolons or em dashes. One idea per sentence.
6. **Soft phrasal verbs** — spin up, reach out, dive into. Use the plain verb (start, contact, read).

## Process

1. Pick the mode (Strict or STE-flavored). Keep it internal unless the user asks for the rule table.
2. Read the input once for meaning. Do not rewrite before understanding what it must still say.
3. Walk sentence by sentence. Flag every violation from the tables above and every habit from the checklist.
4. Rewrite each flagged sentence to fix the violation while preserving the original meaning exactly. If a rewrite would drop necessary precision (a safety condition, scope qualifier, number), keep the longer phrasing and flag it.
   - Check modality before committing: hedges ("may", "could", "sometimes") carry the author's confidence. A shorter sentence that upgrades a hedge to a fact is a different claim, not a simplification.
   - Never add a fact the source did not state.
5. Output the rewritten text (see Output Format).
6. If the input already complies, say so — do not force changes.

## Output format

**Default: the rewritten text, and nothing else.** Print the simplified text on
its own. No preamble, mode announcement, violation count, summary, rule table,
or closing offer.

One permitted addition: if a longer phrasing was kept on purpose, add a single
line after the text prefixed `Kept as-is:` naming the phrase and the precision
that would have been lost. Omit when there is nothing to report.

**On request: the rule table.** When the user asks to see the reasoning
("show the diff", "which rules", "explain", "before/after"), output:

```markdown
| Rule violated | Original | Simplified |
|---|---|---|
| Present perfect tense | "We have received your request." | "We received your request." |
| Noun cluster (4+ words) | "the agent task queue priority handler" | "the handler that sets task-queue priority" |

Mode: Strict. 7 violations found.
```

Follow with a one-line note on anything deliberately not simplified, and why.

## Boundaries

**Will:**
- Rewrite ambiguous or dense English into short, single-meaning, active-voice sentences.
- Return the rewritten text alone by default; name the rules applied when asked.
- Preserve every fact, condition, and scope qualifier in the original.
- Preserve the strength of every hedge; add no claim the source did not make.
- Suggest a one-line glossary entry for domain terms that must stay.

**Will not:**
- Reproduce ASD's official ~900-word dictionary. Treat the official standard as source of truth for exact approved wording.
- Simplify creative, marketing, or persuasive copy where voice and nuance are the point.
- Silently drop a safety condition, exception, or scope qualifier to shorten a sentence — flag the trade-off instead.
- Convert "may have failed" into "failed", or "could be caused by X" into "X is the cause" — losing a hedge changes the claim.
- Guarantee aerospace/defense-grade STE compliance. This is a general-purpose clarity tool inspired by STE, not a certified STE authoring tool.
- Make weak content true or useful. STE fixes the form, not the substance.
- Shorten past the point of clarity. Removing ambiguity is the goal, not shortest possible text.
