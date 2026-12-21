# The Morning Paper

My own newspaper. Runs on my laptop. Python, Flask and SQLite, with Claude as the writer.

![The Morning Paper, with made-up stories](docs/screenshot.png)

Why build this? Feeds don't end. I wanted one thing in the morning that does - a front page I can
skim in five minutes, deeper stuff if I've got time, a link to the original on every story. Then done.

## How it works

Three boxes, plain words:

- **Interests** - what I like reading about
- **Goals** - what I'm trying to figure out
- **Always on** - what it covers every day, no matter what

The paper turns that into its own plan - sections, sources, how it picks stories. Every morning it
pulls the sources, drops duplicates and old news, writes short briefs, checks links, dates and maths,
then publishes. Once it's out it doesn't change. Old papers sit in the archive.

Random question during the day? Dump it in the **Notebook**. Tomorrow's paper digs into it -
with sources, not vibes.

## Under the hood

- **Every section runs on its own** - fetch, filter, merge duplicates, pick, write. If one breaks, the
  paper comes out shorter instead of not at all.
- **Claude answers against a JSON schema**, through the API or the Claude Code CLI. If neither is around, it falls
  back to rules and extracts.
- **The maths is never made up** - the model writes formulas, a small safe evaluator does the arithmetic.
- **Old news gets caught** - stories are compared with the last 30 days of papers, and dated sections only look back 48 hours
  before widening to a week.
- **Published means published** - an edition is saved in one transaction and never edited after.

## Running it

Refer to [CLAUDE.md](CLAUDE.md).

### Mac app

There's a Morning Paper icon in my Dock. Click it - the paper opens in its own window. No browser, no tabs. Building the app is in CLAUDE.md too.


---

Built by [Vishruth Shambhat](https://vshamb.dev). More about this one [on my site](https://vshamb.dev/projects/morning-paper).
