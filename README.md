# Capacities Review Skills

Two Claude skills that read my Capacities daily notes so I don't have to reread them myself. One drafts a monthly review and the other drafts a quarterly review.

I kept daily pages for almost a decade and almost never went back to them. These skills are how that finally changed. The backstory is in [*How I Get It All Done: I Left Notion and Didn't Pack a Thing*](https://annasxlog.substack.com/) on Anna's Log.

## What's here

| Skill | What it reads | What it drafts |
| --- | --- | --- |
| [`monthly-review`](monthly-review/SKILL.md) | Every daily note from the month, plus last month's review | **Patterns**, **Carry forward**, **Let Go** |
| [`quarterly-review`](quarterly-review/SKILL.md) | The quarter's three monthly reviews, goals, projects, highlights, and last quarter's review | **What changed?**, **What did I learn?**, **What am I carrying forward?**, **What am I leaving behind?**, **Next quarter** |

They stack. The monthly review is built from your daily notes, and the quarterly review is built mostly from your monthly reviews. A month you skip leaves the quarterly skill with less to work with.

Both skills show you a draft in chat first. Neither writes anything to Capacities until you say yes.

## What you need

- **Claude with skills turned on**, and the **Capacities connector** set up so Claude can read and write your notes.
- **A Capacities space set up roughly like mine.** The skills look for:
  - **Daily notes** with a section for what you did and an evening review (I use wins, challenges, improvements, highlights, and a moment of joy).
  - A **month** object type, with pages titled like `November 2026` and three headings at the bottom, each followed by an italic prompt line: *Patterns*, *Carry forward*, *Let Go*.
  - A **quarter** object type, with pages titled like `Q4-2026`, a `months` property that links the quarter's three month pages, and the five reflection headings from the table above.
  - Optional but helpful: **goal** and **project** object types, and a `Remember this quarter` tag for things you want the quarterly review to see.

Your setup doesn't have to match exactly. If your sections or object types are named differently, rename them in the SKILL.md files. It's plain text and the edits are quick.

## Install

1. Download this repo (green **Code** button → **Download ZIP**) and unzip it.
2. Zip each skill folder **on its own**, so the ZIP contains the folder, like `monthly-review/SKILL.md`, and not a loose `SKILL.md`.
3. In Claude, go to **Customize → Skills**, choose to create a skill, then **Upload a skill**, and upload each ZIP.

Anthropic's help article [How to create custom skills](https://support.claude.com/en/articles/12512180-how-to-create-custom-skills) has the current steps if those menus move.

## Use

At the end of the month, ask Claude something like:

> Do my monthly review for November.

At the end of the quarter:

> Let's do my Q4 quarterly review.

Read the draft, push back on anything that doesn't sound like you, and say yes when it's right.

## Make them yours

My versions also include a few personal house rules I left out of this repo. Good ones to add to yours:

- Things it shouldn't bring up, or should only mention in general terms.
- Tags or sections it should skip.
- How you want it to sound. Mine is told to keep it wry, plain, and specific, with no self-help voice.

## Fine print

These are shared as-is, from one person's setup to another's. Your notes stay in Capacities, and the skills only read and write them through the connector you've already approved.
