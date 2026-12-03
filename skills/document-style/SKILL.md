---
name: document-style
description: How written documents should look and read, including the markdown-plus-HTML pair. Use before writing or revising any document a person will read - reports, briefs, plans, research write-ups, applications and handoffs for people. Not for chat replies, slides or agent-to-agent notes.
---

# Document style

The one skill I still use on nearly every job. Edit it to match how you want documents to read.

## Two versions of one document

Research, plans, reports and specs come as a pair with the same file stem and date: `plan-2026-10-14.md` and `plan-2026-10-14.html`. Write the markdown first, then make the HTML from it.

**Markdown is the full record for agents.** Facts, decisions, sources, evidence limits, open questions and verification all live here. Plain markdown, no styling.

**HTML is the finished handover for people.** It reads as a finished piece, not a record of the work.

- Take the audience from the brief. Ask if it is unclear. Write for that reader only.
- No sections for decisions still open, evidence limits, sources or change tracking. No "updated" badges or revision notes.
- Link each source inline, on the claim it supports. Name a source that has no public URL in plain words. Never link a local path.
- State facts, not where they came from. "Rule-based sorting is built", not "the audit says rule-based sorting is built".
- Open with a 3 to 5 line summary, then a short **Where we start** section: what this is, where things stand today, and what that means.
- Explain each metric, and each term this reader may not know, the first time it appears.
- If a limit changes what the reader should do, say it once where it matters. Everything else stays in the markdown.
- Show a calculation as one worked example in plain numbers. Full formulas stay in the markdown.

A short document only a person will read can be HTML alone. Agent-only notes stay markdown.

## Writing

- **Headings say what the section contains.** No slogans, puns, rhetorical questions or colon taglines.
- **No "not X, it's Y" framing.** State the claim directly.
- **No em dashes.** Use a full stop, comma or colon. Write ranges as "18 to 30".
- **Answer first, then the reason.**
- **Concrete over general.** Real numbers, units and dates. Named tools and providers.
- **Use the right technical term and explain it once.**
- **Scale claims to the evidence.** "We think", "points to", then what would prove it. Do not turn a plan into a result.
- **No hype or filler.** No "powerful", "seamless" or "leverage". No lists of three for rhythm. No closing summary that repeats the opening.

## Shape and density

1. **Summary first.** The reader should get the point from the first five lines.
2. **Every word earns its place.** Depth is welcome. Bloat is not. Cut restated context, hedging, reassurance and discarded options.
3. **Keep depth, fold it away.** Show the short version and put detail in folds or an appendix. Do not delete good material to look short.
4. **Visual over walls of text.** Prefer a chart, comparison, diagram or grid to paragraphs. Size it to use the space, with labels that can be read.
5. **Dot points, not paragraphs.** One line per point. About three points per heading.
6. **Polished.** Consistent spacing, aligned columns, real hierarchy. Generic card layouts read as generated.
7. **Written for its reader.** Name the audience, then cut everything they do not need.
8. **Proportionate length.** If it runs past a few pages, distil it.

## Look

Keep one house look and build every HTML document from it: one stylesheet, one template, fonts and images inlined so the file opens anywhere. Do not write new CSS for each document. Colour carries meaning and stays sparse.

## Check before delivering

- Can the reader get the point from the first five lines?
- Does the HTML open with the summary and "Where we start", and explain every metric on first use?
- Does the summary keep the markdown's conclusion and its qualifier?
- Does the markdown hold everything the HTML left out?
- Any slogan heading, "not X, it's Y" line or em dash left?
- Is anything there only because it was easy to include?
- Open the finished file and check headings, links and visuals.
