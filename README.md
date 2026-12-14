[See it live](https://kieranforde1.github.io/content-design-tools/)

# Content design tools

Tools for keeping a product's language consistent. They find where the words don't agree
(one thing with two names, a retired name still in use, the same message written five
ways) and help new text get it right the first time.

They run here on **Fernway**, a fictional company. Its docs, Help Center, blog, pricing
and app text were written for this repo, with those problems planted in them, and live in
[`sample-site/`](sample-site/README.md). Point the tools at a real company by adding a
config in `targets/` that lists its public pages.

| Tool | What it does | Where it is |
| --- | --- | --- |
| Glossary | The settled terms: what to use, what to avoid, what's retired and what each one means | [`data/fernway/glossary.csv`](data/fernway/glossary.csv) |
| Check | Finds the strings that break the glossary or a pattern, and can fail a build on new ones. The same text always gives the same result | `content check` |
| Pattern finder | Finds messages written several ways, so each can become one string | `content patterns` and [`data/fernway/patterns.csv`](data/fernway/patterns.csv) |
| content-skill | A skill for writing new text with the glossary and the patterns, with a script that checks a draft | [`content-skill/`](content-skill/SKILL.md) |
| DESIGN.md | The viewer's design language in the [DESIGN.md format](https://github.com/google-labs-code/design.md), with a terms and strings section that `content skill` generates | [`DESIGN.md`](DESIGN.md) |
| Viewer | Everything in one page: how it works, a test box, the terms with problems, the patterns, the glossary, the evals, a case study, the source data and how the tools were made | Open [`docs/index.html`](docs/index.html) in a browser |

## How it works

```mermaid
flowchart LR
  pages["Published pages<br>and app text"] --> table["Strings table"]
  table --> found["Words that vary<br>(content terms)"]
  found -- a person decides --> glossary["Glossary<br>+ patterns<br>+ exceptions"]
  glossary --> rules["One copy of the matching<br>(matching.py)"]
  rules --> site["content check<br>on the site"]
  rules --> skill["content-skill<br>on a draft"]
  rules --> gate["Pre-commit and CI<br>on a strings file"]
  site --> sample["Precision sample<br>(a person marks it)"]
```

The glossary, the patterns and the exceptions are the source of truth, and a person
writes all three. Everything to the right of them is generated and runs the same way
each time.

1. **Collect.** Crawl the published pages and split them into strings, each with a link
   to where it came from. App text is typed in or transcribed from screenshots of normal
   use. For Fernway, the pages come from `sample-site/` and the app text is invented.
2. **Define.** The tool lists the terms that are written more than one way. A person
   decides which to use, which to avoid and what each one means, and why. That's the
   glossary.
3. **Check.** Every string is tested against the glossary and the patterns, like a spell
   checker: the same text always gives the same result. The Words to fix tab lists each term with a problem, how
   many strings break it and where, with the words that break it marked.
4. **Patterns.** The tool groups sentences that say the same thing in different words. A
   person picks the real ones and writes one string to reuse, so a change made once
   reaches every page. The check then reports the pages that still say it another way.
5. **Skills.** `content skill` turns the glossary and the patterns into the
   content-skill, so the glossary and patterns used to check the public text are the same ones used to write new
   text. Anyone can run its script on UI text in a prototype or in code, or build it into
   code review tools, such as PR checks.

The tools suggest and a person decides, at every step.

Working on this with an AI tool, or contributing? Start with [AGENTS.md](AGENTS.md).

## Stop bad copy from shipping

The same check runs in four places, so a term the check flags on the site is flagged in a
draft, before it ships:

- **On any file.** `python content-skill/scripts/check_text.py draft.md en.json` checks
  Markdown, text and JSON strings files (each string by its key) and exits 1 if a word
  breaks the glossary. `--json` prints the problems for another tool to read. It needs
  only Python 3.9 or later.
- **In another AI tool.** `content-skill/instructions-for-other-tools.md` is a short
  version to copy into that tool's own instructions file, such as
  `.github/copilot-instructions.md` for GitHub Copilot and its code review, a Cursor rules
  file, `AGENTS.md` or `CLAUDE.md`. It tells the tool to run the script on changed text.
- **Before a commit.** Another repo can add the `content-skill` hook from
  [`.pre-commit-hooks.yaml`](.pre-commit-hooks.yaml).
- **In CI.** This repo's CI runs the script on
  [`tests/fixtures/sample_strings.json`](tests/fixtures/sample_strings.json), the way a
  product repo would.

For the public site, `content check --baseline data/fernway/findings.csv` writes nothing
and exits 1 only if a string has a problem that the committed findings don't already
list. So the check can be switched on before the backlog is fixed. Phrases that contain a
glossary word but mean something else ("Slack thread") are listed once in the config, and
the check, the script and the viewer's test box all skip them.

## Limits

- Fernway is invented. Its pages were written with the problems in them, so the demo
  shows how the tools work, not how often a real site goes wrong.
- Outside-in. On a real company, everything comes from public, first-party pages, so the
  reasons behind a choice aren't known. Where only the team can answer, the tools ask.
- A snapshot. Pages change. Each string records the date it was captured.
- App text is typed in by hand from normal use, or transcribed from screenshots of normal
  use. Nothing automates an app, and screenshots aren't committed.

## Status

All five steps work. Recommendations and scoring tone were scoped and then dropped. See
[ROADMAP.md](ROADMAP.md).

Next, in order:

1. **Mark the precision sample**, so the evals can say how often the check is right.
2. **Run the writing evals** on the Fernway glossary, with and without the skill.

Open questions for Fernway's team are on each pattern and in `data/fernway/terms.csv`.

[EVALS.md](EVALS.md) has the evals, which test whether the tools give right answers, with
each one's results and limits.

## Run it

Needs [uv](https://docs.astral.sh/uv/) and Python 3.12. uv reads `.python-version` and
uses 3.12 for you. Python 3.13 and later can reject valid cross-signed certificate
chains, which makes fetch fail on some sites. If fetch still reports a certificate error,
your Python's list of trusted certificates may be out of date. Point `SSL_CERT_FILE` at a
current one, such as the one Homebrew's OpenSSL installs.

```bash
uv run content fetch --target fernway      # reads sample-site/, no network needed
uv run content extract --target fernway
uv run content terms --target fernway
uv run content check --target fernway
uv run content view --target fernway    # then open viewer/fernway/index.html
uv run content skill --target fernway   # rebuilds content-skill/
```

`uv run content --help` lists the steps in order.

For a real site, `fetch` needs `FETCH_CONTACT` set to an email address, which goes in the
user agent so site owners can reach you. It reads robots.txt and obeys it, waits at least
a second between requests, and saves full pages to `cache/`, which is never committed. A
config with a `sample_site` folder, like Fernway's, is read from disk instead. `extract` builds the strings
table from those pages. `terms` writes `data/<target>/terms.csv` for review and
`term_candidates.csv`, which lists every candidate with its decision and the reason, so
nothing is dropped silently.

On a fresh clone, run `fetch` and `extract` before `terms`. The viewer also works from
the committed data alone. Its first tab, Try it, has a test box and explains the method.

### Review terms and add app strings

```bash
uv run content review --target fernway    # opens http://127.0.0.1:8765
```

This opens the viewer with editing switched on:

- **Source data** (linked at the foot of the page): accept or reject each term and write its definition.
- **Glossary proposals tab:** accept or reject drafted glossary rows, then apply the
  accepted ones.
- **Precision sample tab:** mark each flagged string as a real problem or not.
- **App strings tab:** add text typed in from normal use of the app.

Edits save straight into the matching file in `data/<target>/` on your computer. The page only answers requests from your own machine. Nothing is hosted and
nothing is stored anywhere else.

### The glossary and the check

`data/<target>/glossary.csv` holds the terms a person has settled on: each one's status
(`use`, `avoid` or `deprecated`, shown as retired), what to use instead, the reason
for an avoid or retired row (the check quotes it), a definition, and its basis (published by the company, observed in its text, or the reviewer's
recommendation). Only a person edits it.

```bash
uv run content glossary --check --target fernway   # reports problems by line
uv run content check --target fernway              # writes data/<target>/findings.csv
```

`check` reports where words to avoid and retired names still appear, one finding per
surface, and other spellings of the terms to use, with labels and running text compared
separately. It also reports, for each pattern in `data/<target>/patterns.csv`, the
strings that say its message without its shared wording. Each finding has a category
(capitalization, spelling or spacing, retired name, avoided term, other variant, or
same message, different words), the term or pattern, what was written, what's wrong, the
fix and, where only the team can answer, a question. It lists every string it counts.

### Patterns

A pattern is a message said in more than one place that should read the same each time,
such as an instruction or a plan description.

```bash
uv run content patterns --target fernway           # writes cache/<target>/pattern_candidates.csv
uv run content patterns --check --target fernway   # checks the two pattern files by line
```

The candidate list quotes whole sentences, so it stays in `cache/`. A person decides
which candidates are real: drafts go in `data/<target>/pattern_proposals.csv`, and
accepted ones in `data/<target>/patterns.csv`.

### Typed app strings

A typed string is a short piece of text you saw while using the product normally, such
as a button label, an error or an empty state, copied in by hand or transcribed from your
own screenshot. The screenshot itself is never committed, and nothing is collected
automatically. Each one is 20 words at most and says
where you saw it: a web address, or a short description like "web app, sign-up screen".

```bash
uv run content typed --template                  # the CSV header and two example rows
uv run content typed --check --target fernway # reports problems by line
```

After adding strings, run `extract` and `terms` again to include them.

### How often the check is right

```bash
uv run content sample --target fernway            # draws data/<target>/precision_sample.csv
uv run content sample --score --target fernway    # counts the marked rows, by kind of problem
```

The sample is about 100 flagged strings, the same every time it's drawn, with every kind
of problem represented. A person marks each one `yes` (a real problem) or `no` (the check is
wrong) in the `right` column. `sample --score` then prints how often each kind of problem
is right. `sample` never overwrites the file, because the marks in it are a person's. To
mark it, run `content review` and open the Precision sample tab, or edit the CSV in a
spreadsheet.

## Keep the work safe

- **`cache/` holds the full text of the strings.** It's gitignored, because for a real
  company the repo commits evidence (20 words at most per string), not a copy of its
  pages. For Fernway, `content fetch` rebuilds it from `sample-site/` in a second.
- **Set up another computer.** Run `uv sync`.
  Install Node, because the test that holds the viewer's JavaScript to the Python matching
  is skipped without it. Then run `uv run pytest -q`, `uv run ruff check .` and
  `uv run mypy`.
- **Rebuild the live page** after any change to the viewer or committed data:

  ```bash
  uv run content view --target fernway --evidence-only
  cp viewer/fernway/evidence.html docs/index.html
  ```

- **The viewer is published** with GitHub Pages from `docs/` on `main`, with a noindex tag.

## The strings table

Each row is one string: a piece of text from a page or typed in from the app, with where
and when it was found. The repo commits evidence, not a copy of the company's pages: the
full text stays in `cache/` on your computer, and the committed table fills in a 20-word
excerpt only for strings cited as evidence. The columns and every other file's contract
are in [AGENTS.md](AGENTS.md) under "Data contracts".

## License

MIT
