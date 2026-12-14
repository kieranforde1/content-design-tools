# Guide for AI tools and new contributors

Read this before changing anything. It covers what the project is for, the rules it
follows, where things live and how to work on it. [README.md](README.md) explains how to
run it and what to do next, and [ROADMAP.md](ROADMAP.md) explains what's later. The
owner's decisions are in "Decisions to keep" below. Update one in the same pull request as
the change it describes.

## What this project is for

Content rules for a company's published product language, built from the outside as working tools
rather than a one-off report. The tools run on Fernway, a fictional company whose site is
the folder `sample-site/` and whose app text is invented, so the repo can be shared as an
example without copying any real company's text. A real company can be added as another
config in `targets/`. The tool is meant to show a systematic way of solving content
problems:

1. **Collect** public text into one table, with a source link for every piece.
2. **Define** the terms: find them, show where the wording varies, and settle them in a
   glossary.
3. **Check** the public text against the glossary, the same way every time.
4. **Patterns:** group messages said in more than one place, each with one string to
   reuse.
5. **Skills:** turn the glossary and the patterns into a skill that checks new text.

All five steps are built. A person settles the terms in a glossary and picks the real
patterns, and `content check` tests the public text against both. `content skill` turns the
glossary and the patterns into a skill, `content-skill/`, that a writer, or an AI writing
tool, uses on new text. Recommendations, tone and style were dropped on 2026-12-03. Their notes
are under "Dropped" and "Design notes" in [ROADMAP.md](ROADMAP.md). Don't build them
unless the owner asks.

The code has to stay simple enough for a content designer to explain every part:
plain names, small files, and comments that say why. If a choice is between simple and
clever, choose simple.

## Rules you must follow

These aren't preferences. Breaking one can cause real harm to the owner or the company
being audited.

**Sources**
- Fernway is fictional. Its pages and app text are invented. Keep them plausible, keep
  the planted problems the kind real product text has, and never copy a real company's
  text into them. Don't name or describe a real company anywhere in the repo.
- For a real company, the tools' data comes from first-party, public sources: pages the
  company publishes itself, readable without signing in. Only these go into `strings.csv`.
- Third-party public pages (reviews, tutorials, forum posts, news) may be read as
  research, never presented as the company's wording or rule. Quote 20 words at most.
- Never use brand analyses made by outsiders, community "design system" reconstructions,
  or leaked or compiled prompts.
- Never use anything behind a sign-in or an organization-only page, even if an account
  could open it.
- Never automate a company's apps. App text is typed in by hand, or transcribed from
  the owner's own screenshots. Screenshots are never committed.
- Fetch politely. `content fetch` obeys robots.txt, waits at least a second between
  requests and names a contact in its user agent. Don't work around any of that, and
  don't crawl from CI. A target with a `sample_site` folder is read from disk instead.

**What gets committed**
- Committed data holds excerpts of 20 words at most. Full page text stays in `cache/`,
  which is gitignored and can be rebuilt with `content fetch`.
- Never commit `cache/`, `private/`, `viewer/`, `reports/`, `.env` or `uv.lock`. Tests
  check that `private/` stays untracked and that committed excerpts stay short.
- No code reads `private/`. It's for the owner's own notes.
- Never name individual people who work at a company the tools look at, anywhere in the
  repo: code, data, docs or commit messages.
- The viewer uses its own neutral palette. No logos, no brand font files, no screenshots.
- Don't publish anything (GitHub Pages, hosting, `reports/`) unless the owner asks.

**How findings are worded**
- Write findings the way an in-house content designer would write to their team: what's
  wrong, the fix, and a short question only where only the team can answer it.
- State facts as facts. Never present a guess about the reasons behind a choice as a
  fact.
- Recommendations are suggestions backed by evidence. Each one carries a question for
  the team, because outside-in work can't know the reasons behind a choice.
- A standard is only called a company rule if the company published it.

**How everything is written** (the owner's style, for code comments, docs, the viewer,
cards and commit messages)
- Plain statements. Nothing that reads as AI-written: no em dashes, no "ensure",
  "leverage", "seamless", "robust" or "comprehensive", and no clever or question titles.
- Say a fact once, where it belongs. No label or boilerplate repeated on every row or card.
- Keep the deterministic tools (glossary, check, patterns, skill) apart from the analysis
  (the Patterns tab).
- This is a demo of a method for one reader, not a production system. Build what shows
  the method; leave out what only production would need.

**Ask the owner before you**
- change the columns of `data/<target>/strings.csv` (later steps and hand labels
  depend on them)
- add a source, a surface, a stage or a real company
- add a dependency
- delete or overwrite anything a person has filled in (`review`, `definition`,
  `typed_strings.csv`, `glossary.csv`, `patterns.csv`, a proposal's `decision`, the
  `right` and `note` columns of `precision_sample.csv`)
- run `content terms` while the review page may be in use: it rewrites `terms.csv` and can
  overwrite edits saved during the run
- change the meaning of a page in `sample-site/`: the glossary, the patterns and the
  evals all count its strings

## Decisions to keep

Each of these came from the owner. Don't undo one without asking, and update the entry in the pull request that changes it.
The tools were first built on a real company's public pages, from 2026-11-25. On
2026-12-14 the owner had every trace of that company removed so the repo could stay an
example. Git history before that date still holds the old data.

- **A fictional company (2026-12-14).** The tools run on Fernway, an invented team
  workspace with an AI assistant and an API. Its site is `sample-site/`, on the reserved
  domain `fernway.example`, and its app strings are invented. Its problems are planted:
  renamed features (Folders, Automations, the Basic plan), one console with three names,
  capitals that drift, words to avoid, and messages said several ways.
- **Repo name (2026-12-14).** `content-design-tools`. The local folder can keep an older name.
- **Palette (2026-12-14).** The viewer uses a neutral palette: Paper and Ink, one blue for
  links and edges, and one red for problems only. DESIGN.md lists the values, and a test
  holds them to `viewer.css`.
- **Publishing.** Pages stays published with the noindex tag. The README links to the
  Pages address near the top. Any pull request that changes the viewer or committed data
  rebuilds `docs/index.html` (see "Rebuild the Pages copy" below). `test_pages` enforces it.
- **Precision sample.** `data/<target>/precision_sample.csv` is drawn once. It's the
  owner's to mark. Never redraw or overwrite it. Its strings count toward the excerpt cap.
  Fernway's was drawn on 2026-12-14 and isn't marked yet.
- **Spelling.** US spelling throughout, except a company's own text and the
  `aria-labelledby` attribute.
- **Paused commands fail.** `recommend`, `style` and `tone` print "Not built yet" and
  exit 2, so a script can't mistake them for a success.
- **Plain names.** The command and package are `content`, not `audit`. A row of the
  strings table is a "string" everywhere, in code too. `FETCH_CONTACT` names the contact.
  The words the project uses are listed under "Words this project uses". Don't call the
  tools "the audit".
- **`term_candidates.csv` stays committed.** It's the record of why each candidate term
  was kept or rejected, so nothing is dropped silently. It holds counts and reasons, not
  page text.
- **The viewer source is three files.** `viewer.html`, `viewer.css` and `viewer.js`.
  `content view` pastes them, and `viewer_check.js`, into one page, so the built page still
  works offline.
- **One set of matching.** `src/content/matching.py` is the only Python copy of the
  matching. The skill's script carries it word for word. The viewer's JavaScript copy is
  held to it by a test over every committed excerpt. Phrases that contain a glossary word
  but mean something else live once, in the config's `check.other_things`, and the check,
  the skill and the viewer all read them.
- **Retired, everywhere.** The check's category for a retired name is `retired name`, in
  `findings.csv`, `precision_sample.csv`, the script's output and the Try it box. The
  glossary's status value stays `deprecated`.
- **Instructions aren't replacements.** A word to avoid whose fix is to delete it or name
  something specific (`simply`, `seamlessly`, `Enterprise-grade`) keeps `use_instead`
  blank, with the instruction in its reason.
- **Glossary reasons.** `glossary.csv` has a `reason` column, and the check says it in
  each message: "Don't use 'comprehensive', because it doesn't say what's covered." Rows
  without one skip the "because".
- **Capitalization.** A term is capitalized only when it is a branded name: Fernway
  Assistant, Deep Search, Developer Console, Collections, Routines. A generic feature word
  is lower case (`file uploads`, `workspace admin`) and takes a capital only at the start
  of a sentence or in a title or label.
- **No "our".** Suggested strings and new product text don't call the product, its plans
  or its features "our", because the product belongs to the user. The skill says so. It
  isn't a glossary term, so the check doesn't flag it.
- **One word per idea.** "Glossary", not "database"; "string", not "content string". Flag
  any wording from the owner that breaks the list below.
- **Patterns hold one message each.** Every version in a pattern has to say the same thing
  as its suggested string. Versions that add a second message are left out.
- **Patterns read as before and after.** Each pattern lists today's versions, the one on
  the most pages first, each with its pages, then the suggested string. In a version, the
  words the suggested string doesn't use are underlined, ignoring capitals. Versions are
  put together by the strings table's `hash`, and the committed copy keeps one excerpt for
  each version. `patterns.first` in the config names the pattern listed first.
- **Five tabs and a footer.** The tabs run Try it, Words to fix, Patterns, Glossary, Case
  study. About (linked as "How I made this"), Evals, Source data and the code on GitHub are
  links at the foot of the page. The code keeps the `overview` and `check` IDs.
- **Try it.** The first tab has the test box above "How it works". The three samples under
  the box are listed under `try_samples` in the config, one per kind of problem: a retired
  name, capitals and a word to avoid.
- **Words to fix.** The tab lists terms only, one row per term, opening to a table of
  strings with the problem underlined, the fix in words and the page. Patterns are on the
  Patterns tab.
- **In the product.** Both tabs can be narrowed to the product: the web app, iOS app and
  desktop app.
- **No cards.** The viewer has no highlight cards. Every problem is on the Words to fix or
  Patterns tab.
- **Type and color.** Body text uses the system interface font. Counts, dates and short
  labels use mono. Headings and page intros are in the text color, and blue marks links,
  the active tab, suggested strings and edges.
- **Source data shows strings only.** The published page shows the strings. The local
  review page also shows the term table, because that's where terms are reviewed.
- **Hand-written tabs.** The case study, Evals and "How I made this" are written by hand in
  `viewer.html`, in the owner's first person, with numbers from EVALS.md. Change a number
  there in the same pull request as the eval it comes from.
- **Brand principles.** Fernway's five principles (Clear, Brief, Calm, Honest, Human) are
  on its brand page. The case study says how they steered the tools, and the skill's
  critique reference asks one review question for each.
- **Wording by place.** `pattern_places.csv` holds drafts of a pattern for other places,
  shown under its suggested string and listed in the skill. A person writes it. The check
  doesn't read it.

## Where things live

| Path | What it is |
| --- | --- |
| `targets/<name>.yaml` | Everything company-specific: sources, stage rules, boilerplate, term settings. `fernway.yaml` is the fictional company |
| `sample-site/` | Fernway's invented site, one Markdown file per page. `content fetch` reads it in place of the web |
| `src/content/cli.py` | The `content` command and its subcommands |
| `src/content/fetch.py` | Polite crawler, or a reader for a sample site's folder. Writes `cache/<target>/` |
| `src/content/extract.py` | Turns cached pages into the strings table |
| `src/content/strings.py` | The strings table: columns, IDs, allowed values |
| `src/content/terms.py` | The term map: candidates, clusters, decisions, questions |
| `src/content/patterns.py` | `content patterns`: groups look-alike sentences. Writes `cache/<target>/pattern_candidates.csv` |
| `src/content/pattern_table.py` | Rules for `patterns.csv` and `pattern_proposals.csv`, used by `content patterns --check` |
| `src/content/view.py`, `viewer.html`, `viewer.css`, `viewer.js` | The offline viewer. The build pastes the style and scripts into one page |
| `src/content/review.py` | The local review page, which saves a person's edits |
| `src/content/typed.py` | Rules for typed app strings, used by `content typed`, extract and review |
| `src/content/glossary.py` | Rules for the glossary, used by `content glossary --check` and by applying proposals |
| `src/content/matching.py` | The only copy of the matching (how a term is found and judged). Standard library only. `check` and `terms` import it, and `content skill` pastes it into the skill's script |
| `src/content/check.py` | `content check`: tests the public text against the glossary and the patterns table |
| `src/content/precision.py` | `content sample`: draws flagged strings for a person to mark, and scores the marks |
| `src/content/evidence.py` | Decides which excerpts are committed |
| `src/content/skill.py`, `skill_template.md`, `skill_check_text.py` | `content skill`: builds the content-skill from the template, the check script and matching.py's matching |
| `src/content/viewer_check.js` | The Try it box: a JavaScript copy of the matching, held to the Python answers by a test over every committed excerpt |
| `data/<target>/` | Committed outputs: the public strings table, terms, term candidates, typed app strings, patterns |
| `content-skill/` | The generated skill, named by the config's `skill.name`. Committed, never edited by hand |
| `DESIGN.md` | The viewer's design language, in the DESIGN.md format. Its "Voice & Content Strategy" section is the one in `content-skill/design-md-section.md`, and a test holds them equal |
| `evals/` | Test cases for the skill: `script` cases that tests run, and `writing` cases that need a model |
| `tests/` | One test file per step, plus checks on the committed data |

### Words this project uses

Use these words, and only these, in code, docs, the viewer and commit messages. Keep every
page and doc consistent with them, with one word for each idea ("glossary", not
"database" or "terminology database"; "string", not "content string"). If the owner's
wording breaks this, flag it in the reply before using it.

- **string**: one row of the strings table, a piece of text from a page or the app.
- **term**: a word or name in the glossary.
- **term or pattern**: what a string can have a problem with. A word to avoid, a retired
  name or a different spelling is a problem with a term. A message said in different words
  is a problem with a pattern. Say "words to avoid" for the glossary's `avoid` rows, and
  don't call any of these a "rule" in the viewer or the docs. In code, `rule` still names a
  term or pattern (`check_rules`, `data.rules`).
- **problem**: one string having a problem with one term or pattern, as the script, the test box and
  `--baseline` report it.
- **finding**: one row of `findings.csv`, which groups the problems with one term or pattern by surface.
- **pattern**: a message said in more than one place, with one shared string to reuse.
- **retired**: what the tools, the viewer and the docs call a glossary row whose status
  is `deprecated` (the glossary's value stays `deprecated`). A finding about one has the
  category `retired name`.
- **the check**: `content check` and the matching it runs. **The tools**: the whole repo.
  Don't call either "the audit".

### Data contracts

`strings.csv` columns (locked): id, excerpt, kind, source_url, surface, stage,
captured_on, method, hash. Allowed values are in `src/content/strings.py`. There are two
copies of the table:

- `cache/<target>/strings.csv` (local, gitignored): every row with its excerpt. `terms`
  and `view` read this when it exists.
- `data/<target>/strings.csv` (committed): every row, but the excerpt is only filled in
  for evidence, meaning strings cited in `terms.csv`, the first `evidence_per_finding`
  strings of each row in `findings.csv`, the first string of each version of a pattern
  in `patterns.csv`, and typed strings. Every other string a glossary finding lists
  keeps an 8-word window around the flagged words, when the local copy has its text. The
  config's `max_committed_excerpts` caps how many, windows included, and a test enforces it. The repo commits
  evidence, not a copy of the company's pages.

`cache/<target>/full_text.csv` holds each string's full text by ID, for counting.

`terms.csv` is written by `content terms`, but a person owns three columns: `term`,
`review` (accept, reject or blank) and `definition`. They're matched on the `key`
column and kept on every re-run. Never write to them from code, except through the
review page.

`skill_examples.md` is written by a person: do and don't pairs for terms, patterns and
guardrails, all invented. `content skill` copies it into `references/examples.md`. Every
"Do" line in its tables has to pass the check script, and a test checks that. It adds no
term or pattern of its own.

`glossary.csv` is written by a person, either directly or through "Apply accepted" on
the review page, and never by other code: term, status (use, avoid or deprecated),
use_instead, reason (why an avoid or retired row is one, which the check quotes), definition, basis and source_url. `basis` says how sure we can be:
`published` (the company said it, and source_url points to where), `observed` (its public
text uses the term this way) or `recommendation` (the reviewer's suggestion, never
presented as the company's rule). `content glossary --check` checks the file.

`glossary_proposals.csv` holds drafted glossary rows for a person to review: section,
the glossary columns, change (`update` an existing term or `add` a new one), evidence_id,
note and decision (blank, accept, reject, or `applied` once "Apply accepted" has written
it into `glossary.csv`, after the same check as `content glossary --check`).

`patterns.csv` holds the patterns a person has accepted, and is never written by code:
pattern_id, message (one sentence), shared_wording, basis (as in the glossary), variants
and pages (counts from the string IDs), surfaces (space-separated), question and
string_ids (space-separated IDs from `data/<target>/strings.csv`). There's no status
column: every row is a real pattern, and every row asks the team a question. Shared
wording uses the glossary's `use` terms, and it's a recommendation unless the company
published it.

`pattern_proposals.csv` holds drafted patterns for a person to decide: the same columns,
plus note (how the draft was made, and where it was changed to match the glossary) and
decision (blank, accept or reject). For now a person copies accepted rows into
`patterns.csv`; a review tab will do it later. `content patterns --check` checks both files,
including that quoted text is 20 words at most.

`typed_strings.csv` holds app text from normal use of the product, typed in by hand or
transcribed from the owner's screenshots and checked by the owner: text, kind, source_url,
surface, stage, captured_on. 20 words at most per string. `source_url` is a web address,
or a short description such as "web app, sign-up screen". `content typed --check` checks
the file. For a real company, never add strings that didn't come from a person's own use
of the product, and leave out anything personal: usernames, account details and the
person's own chats. Fernway's typed strings are invented, like its site.

`precision_sample.csv` is drawn once by `content sample` and then belongs to a person:
standard_id, category, string_id, flagged (the words the check marked), source_url,
right (blank, yes or no) and note. Its strings are committed as evidence, so they count
toward `max_committed_excerpts`.

`pattern_places.csv` is written by a person: pattern_id, place and wording (20 words at
most), a pattern's message worded for another place. A row marked "as published" quotes
the company.

`content-skill/` (the folder named by the config's `skill.name`) is written by `content skill` and by nothing
else: `SKILL.md` (150 lines at most, so the lists live in `references/terms.md`, `patterns.md`,
`critique.md`, `output.md`, `maintenance.md` and `examples.md`), `instructions-for-other-tools.md` (a short copy for
other AI tools), `design-md-section.md` (the content section of DESIGN.md), `references/glossary.csv` (the glossary's columns, copied),
`references/patterns.csv` (pattern_id, message, shared_wording, how_to_use, question,
where how_to_use is the first sentence of the proposal's "How to use it:" note),
`references/exceptions.csv` (term, phrase: the config's `check.other_things`, so the
script skips the same phrases `content check` skips) and `scripts/check_text.py` (standard
library only). It has no build date, so a test can compare the committed copy with a
fresh build. To change it, change the glossary, the patterns, the config's exceptions or
the template, then run `content skill` again. The viewer's Try it box reads the same
exceptions, and a test runs it and the script over every committed excerpt.

## How people take part

The tool proposes and a person decides. Three steps need a person:

- **Reviewing terms:** accepting or rejecting each proposed term and writing definitions
  in their own words.
- **Adding app strings** from normal use of the product.
- **Marking the precision sample:** saying whether each flagged string is a real problem.

All three are done in the local review page:

```bash
uv run content review --target fernway
```

## How to work on it

```bash
uv sync                     # Python 3.12 is pinned in .python-version
uv run pytest -q            # tests
uv run ruff check .         # lint
uv run mypy                 # types
```

Run all three before committing. CI runs them on every pull request.

- **Work on a branch** and open a pull request into `main`.
- **Commit messages say why** the change was made. The diff already shows what changed.
- **Check `git config user.email` before committing.** Commits must use the owner's
  personal identity for this repo.
- **This is a personal project**, outside any employer's systems. Push and use `gh` as the
  owner's personal GitHub account, and never use an employer's tools or build system.
- **Commits use the owner's GitHub noreply address.**
- **CI doesn't start on its own for pull requests.** Run `gh workflow run ci.yml --ref <branch>`.
- **Merge pull requests with merge commits, only after the owner says yes.**
- **Rebuild the live page** in any pull request that changes the viewer or committed data,
  or `test_pages` fails:

  ```bash
  uv run content view --target fernway --evidence-only
  cp viewer/fernway/evidence.html docs/index.html
  ```

- **Fetch needs `FETCH_CONTACT` set for a real site.** Fernway's fetch reads
  `sample-site/` and needs nothing. `extract`, `terms`, `view` and `review` run from the
  cache and the committed data.
- **New behavior gets a test.** Fixtures in `tests/fixtures/` are invented examples, not
  copies of the company's pages.
