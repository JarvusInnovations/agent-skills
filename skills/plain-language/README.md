# plain-language

This skill makes the agent write in plain language: clear, concise, well organized, and
pitched at the reader. The rules come from the digital.gov Plain Language Guide, which
carries forward the federal guidelines behind the Plain Writing Act of 2010.

The skill turns that framework into things the agent does on every piece of prose. It leads
with the answer, writes in active voice and present tense, and says "you" and "we". It
uses familiar words, cuts words that do not work, and shapes the page with short
paragraphs, informative headings, lists, and tables.

The skill adds one rule that is not in the guide. The agent does not start a sentence,
heading, label, or list item with "What", "Which", "When", "Where", "Why", or "How" unless
it is a real question that ends with a question mark.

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

Setup has two steps: install the skill, then add one line to an instruction file. The
agent loads the skill from its description when it judges that a request calls for it, and
it does not always load a skill before a chat reply. The line makes the agent apply the
skill every time, starting with the next session. You can do each step for the whole
computer or for one repo.

The instruction file for Claude Code is `CLAUDE.md`. Other agent tools read a different
file, often `AGENTS.md`, so put the line there.

### Sources

You can install either the stable version or the development version of this skill. The
development version is updated more often, but may have bugs. Replace `<repo>` in the
commands below with one of these sources:

- Stable: `JarvusInnovations/agent-skills`
- Development: `mmatis/agent-skills`

### Global setup

Install the skill for every session on the computer:

```bash
npx skills add --global <repo> --skill plain-language
```

Add this line to `~/.claude/CLAUDE.md`, and create the file if it does not exist:

```
Use the plain-language skill for all documents and for every reply to me.
```

You can also have Claude do it for you with this prompt:

```
Add the following line to my global CLAUDE.md file at ~/.claude/CLAUDE.md: "Use the
plain-language skill for all documents and for every reply to me." Create the file if it
doesn't exist.
```

### Repo setup

To limit the skill to one repo or workspace, run the install from the repo's root folder:

```bash
npx skills add <repo> --skill plain-language
```

The install puts a copy of the skill in the repo. Add this line to `CLAUDE.md` at the
repo root:

```
Use the plain-language skill for all documents and for every reply.
```

You can also have Claude do it for you with this prompt:

```
Add the following line to this repo's CLAUDE.md file: "Use the plain-language skill for
all documents and for every reply." Create a CLAUDE.md file in this repo if it doesn't
exist.
```

If you commit the skill and the line, they apply to everyone who works in the repo.

You can also install the skill globally and add the line to one repo only. The skill is
then available everywhere, and the agent always applies it in that repo.

## With Humanizer

[Humanizer](https://github.com/blader/humanizer) is a separate skill that removes patterns
common in AI-written text. The two skills are compatible. If Humanizer is installed,
plain-language tells the agent to load it and to apply both skills to every chat reply and
to all text it generates for a document. If Humanizer is not installed, this skill works
alone.

Each skill fixes problems the other leaves in:

| | plain-language | Humanizer |
|---|---|---|
| Works on | A draft, as the agent writes it | A finished draft |
| Fixes | Passive voice, long sentences, formal words, a buried main point, missing structure | Inflated claims, staged contrasts, one-line closers, dashes between clauses, stock AI words, chat leftovers |
| Leaves in | Inflated claims that are clearly worded | Formal words that are not on its lists, long sentences, a buried main point |

### Order

For a document, the agent works in this order:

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

To install Humanizer, follow the
[installation instructions in the Humanizer repo](https://github.com/blader/humanizer#installation).
Install it at the same scope as plain-language.

No other setup is needed. Once the agent loads plain-language, the skill tells it to load
Humanizer too.

The agent decides from the plain-language description when to load the skill, and it does
not always load a skill before a chat reply. To apply both skills to every reply without
relying on that, add the `CLAUDE.md` line from "Install" above.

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
