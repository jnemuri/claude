# Capital Signal

An automated business and finance newsletter. One command searches the news, reads the articles, writes an HTML issue with Claude, and sends it through [Buttondown](https://buttondown.com).

## How it works

`tools/run_newsletter.py` runs these steps in order:

| Step | Script | What it does |
|---|---|---|
| 1. Search | `search_web.py` | Runs 7 Brave Search queries covering markets, income investing, startups and macro |
| 2. Scrape | `scrape_single_site.py` | Reads up to 10 articles, using the search snippet when a site blocks scraping |
| 2b. Book insight | `get_box_insight.py` | Optional: pulls a tip from a finance book in Box. Not working yet; the run continues without it |
| 3. Write | `generate_newsletter.py` | Claude writes the issue: top stories, a market insight and an income strategy tip |
| 4. Send | `post_to_buttondown.py` | Creates a draft in Buttondown, or emails all subscribers |
| 5. Critique | `run_newsletter.py` | Claude reviews the issue and logs notes that feed into the next one |

The run stops if fewer than 3 articles are usable.

## Setup

Requires Python 3.9 or later.

```bash
git clone https://github.com/jnemuri/capital-signal.git
cd capital-signal
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root. It is gitignored; never commit it.

```
BRAVE_SEARCH_API_KEY=...
ANTHROPIC_API_KEY=...
BUTTONDOWN_API_KEY=...
BOX_ACCESS_TOKEN=...      # optional, for book insights
```

## Usage

> **A plain `python tools/run_newsletter.py` emails your subscribers immediately.** Use one of the first two commands to review an issue first.

```bash
# Write an issue without sending it
python tools/run_newsletter.py --dry-run

# Save the issue as a draft in Buttondown
python tools/run_newsletter.py --status draft

# Send to all subscribers
python tools/run_newsletter.py --status confirmed
```

To preview an issue, open `.tmp/newsletter_draft.html` in a browser. Every run, including a dry run, uses paid Brave and Claude API calls.

**Check facts and links before sending.** An early dry run made up a news story when it had too few articles to work from.

### Schedule

The changelog records a macOS launchd job that runs Monday to Friday at 11:00 AM. The job file lives on the Mac, not in this repo: `~/Library/LaunchAgents/com.josephnemuri.newsletter.plist`.

## Project structure

```
tools/              Python scripts that do the work
workflows/          Step-by-step instructions for each process
.claude/skills/     Claude Code skills (speed-bar: find what is slowing a project down)
.tmp/               Generated files and the run log (gitignored)
CLAUDE.md           Instructions for Claude, including the WAT framework
AGENTS.md           Which AI agents work in this repo
CHANGELOG.md        History of changes and fixes
```

The project follows the **WAT** pattern: **W**orkflows describe the job, **A**gents make the decisions, and **T**ools do the work.

Keep `.tmp/newsletter_log.json`. It holds the issue count and the notes that improve later issues.

## Known issues

- **Wrong subject line:** if an article can't be scraped, its headline can replace the newsletter's title in the email subject (`tools/run_newsletter.py`).
- **Book insights:** the Box lookup can't find the PDFs in its folders.
- **No open or click tracking:** `workflows/newsletter_improve.md` describes `tools/improve_newsletter.py`, which hasn't been written.
- **Dry runs use up issue numbers:** each one is logged as an issue.
- **Outdated workflows:** the files in `workflows/` still describe Beehiiv and a Monday schedule. Buttondown replaced Beehiiv; `post_to_beehiiv.py` is no longer used.
