# plain-language

This skill makes the agent write in plain language: clear, concise, well organized, and
pitched at the reader. The rules come from the digital.gov Plain Language Guide, which
carries forward the federal guidelines behind the Plain Writing Act of 2010.

The skill turns that framework into things the agent does on every piece of prose. It leads
with the answer, writes in active voice and present tense, and says "you" and "we". It
uses familiar words, cuts words that do not work, and shapes the page with short
paragraphs, informative headings, lists, and tables.

Plain language keeps all of the content. It removes the work of decoding the sentence, so
the reader's attention goes to the message.

## When you'd want it

Use it any time the agent produces text a person will read: reports, proposals, emails,
memos, README files, release notes, summaries, and its own replies in chat. It also applies
when you ask the agent to simplify, shorten, or clarify text, or to review it for jargon,
passive voice, or wordiness. You do not have to say "plain language".

Pair it with `doc-drafting` for documents that go through review. `doc-drafting` governs
the workflow and the state of the document; this skill governs the sentences inside it.

It also works with Humanizer, a separate skill that removes patterns common in AI-written
text. See "With Humanizer" below.

## Install

**Recommended scope: global.** Writing happens in every repo and every chat, and
few projects would think to install a writing skill locally.

```bash
npx skills add --global JarvusInnovations/agent-skills --skill plain-language
```

The agent loads the skill from its description whenever it is about to write prose. To
apply the skill to every reply without relying on that, add a line to your global
`CLAUDE.md`:

```
Use the plain-language skill for all documents and for every reply to me.
```

## With Humanizer

[Humanizer](https://github.com/blader/humanizer) is a separate skill that removes patterns
common in AI-written text. The two skills are compatible, and you can apply both to the
same text. If Humanizer is not installed, this skill works alone.

Each skill fixes problems the other leaves in:

| | plain-language | Humanizer |
|---|---|---|
| Works on | A draft, as the agent writes it | A finished draft |
| Fixes | Passive voice, long sentences, formal words, a buried main point, missing structure | Inflated claims, staged contrasts, one-line closers, dashes between clauses, stock AI words, chat leftovers |
| Leaves in | Inflated claims that are clearly worded | Formal words that are not on its lists, long sentences, a buried main point |

### Order

When both skills apply to a document, the agent works in this order:

1. It drafts with plain-language.
2. It runs Humanizer on the draft in Humanizer's embedded mode, which returns only the
   final text.
3. It repeats the plain-language final check, because a Humanizer edit can merge sentences
   past 25 words.

For a chat reply, the agent applies both sets of rules as it writes and sends one reply.

### Disagreements

The two skills disagree in a few places. The "With Humanizer" section of `SKILL.md` has a
table that settles each one. These are the main rules:

- Humanizer decides the writer's voice, dashes, and stock words.
- plain-language decides headings, lists, and tables.
- The plain-language limit of about 25 words per sentence still applies after Humanizer
  merges sentences.
- Neither skill may drop or change a fact.

Four plain-language rules are written to avoid a conflict with Humanizer:

- A list lead-in must carry information, and a list under a heading that names it needs no
  lead-in. The digital.gov guide says to always use a lead-in, so this rule departs from
  the guide.
- The first sentence under a heading must not repeat the heading.
- Sentences stay under about 25 words and vary in length below that limit.
- Informal text keeps its slang, fragments, and asides.

### Setup

Install Humanizer:

```bash
npx skills add --global blader/humanizer
```

To apply both skills to every reply, add this to your global `CLAUDE.md`, after the line
from "Install" above:

```
Also use the humanizer skill for all documents and for every reply to me. Draft in plain
language first, then remove the patterns Humanizer lists. Give me only the final text,
without Humanizer's first draft or its list of tells.
```

The "With Humanizer" section of `SKILL.md` was checked against Humanizer 4.0.0. Humanizer
changes its patterns between releases, so check that section again after a major Humanizer
release.

## Files

- `SKILL.md`: the framework distilled into rules for audience, organization, sentences,
  word choice, and page design, with a chat-reply mode, a section on working with
  Humanizer, and a self-check list
- `references/principles.md`: guide section on audience, organization, short and simple
  writing, and jargon
- `references/writing.md`: guide section on active voice, tense, hidden verbs, familiar
  terms, style, and FAQs
- `references/design.md`: guide section on headings, lists, tables, visuals, and links
- `references/testing.md`: guide section on paraphrase, usability, and comparative testing
- `references/plain-writing-act.md`: the law and OMB memo M-11-15
- `references/word-list.md`: substitution tables compiled from the guide, plus a marked
  set of additions
- `scripts/fetch_guide.py`: scrapes the guide and regenerates the reference files

The reference files reproduce the guide's text as published. It is U.S. Government work and
in the public domain. Source: https://digital.gov/guides/plain-language

## Update the references

```bash
cd skills/plain-language
python3 scripts/fetch_guide.py
```

The script requires Python 3, `beautifulsoup4`, and `pandoc` on the path. It fetches each
guide page, keeps only the page body, converts it to Markdown, and writes one file per
section into `references/`.
