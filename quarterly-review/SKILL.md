---
name: quarterly-review
description: Draft a quarterly review in Capacities (What changed, What did I learn, carrying forward, leaving behind, Next quarter) from that quarter's monthly reviews, goals, and projects, then add it once the user approves. Use when the user asks for their quarterly review or to review a quarter.
---

# Quarterly review

This skill fills in the reflection half of the user's **quarter** page in Capacities. It works from what they already recorded during the quarter: three monthly reviews, goals, projects, and tagged highlights. It drafts the review, checks it with the user, and writes to the page only after they approve.

The `monthly-review` skill is the layer below this one. Its Patterns, Carry forward, and Let Go sections are the main source here. This skill zooms out and looks for what held across the whole season, not what happened in one month.

## The page this fills

Quarter objects are titled like `Q4-2026`. Each one has a **months** property that links its three month pages (for example `October 2026`, `November 2026`, `December 2026`). The page has these reflection sections, each followed by an italic prompt line:

- **What changed?** What is different about my life, capabilities, or direction than it was at the beginning of the quarter?
  - **What did I learn?** Could be personal, professional, creative, practical, anything.
  - **What am I carrying forward?** Things that genuinely need another season.
  - **What am I leaving behind?** Projects, goals, assumptions, habits, obligations, etc.
- **Next quarter**: Potential goals / things worth considering. Don't plan the whole quarter here; real goals get set during quarterly planning.

Write only these five sections. Leave the prompts, embedded queries, and page properties alone.

> **Customize:** Rename the sections, object types, or tag to match your own setup.

## Step 1: Pick the quarter

- If the user names a quarter, use it.
- Otherwise use the quarter that just ended. If today is in the last two or three weeks of a quarter, assume they mean the current one and say so in one line.
- Find it with a Capacities search (object type `quarter`, query like `Q4-2026`), then get its content.
- If the reflection sections already have content, show it and ask whether to add to it or start fresh. Never overwrite silently.
- If there's no quarter page yet, say so and ask whether to create one or stop.

## Step 2: Gather the quarter

Read everything before drafting. Batch independent reads together.

1. **Monthly reviews (main source).** Open the three month pages linked in the quarter's **months** property. If fewer than three are linked, find the missing ones by title, mention the gap in one line, and offer to fix the links. From each month, pull Patterns, Carry forward, Let Go, and any highlights.
2. **Goals.** Goal objects linked to this quarter, with each one's status (for example Planned, In Progress, Completed, Abandoned, Paused).
3. **Projects.** Projects completed or worked on during the quarter, with status.
4. **Highlights.** Anything tagged `Remember this quarter`.
5. **Last quarter.** The previous quarter's carrying forward, leaving behind, and Next quarter sections, so you can see whether those things actually happened.
6. **Gaps.** If a month has no review yet (common for the last month of a quarter), fill in from that month's weekly reviews and daily notes, and tell the user which month you reconstructed this way.

## Step 3: Find the season-level signal

Look across all three months before writing anything:

- **Recurring across two or more months** (a pattern, a carry-forward item, or a let-go item that keeps coming back). This is the strongest material.
- **Before and after.** Where the user was at the start of the quarter compared with now: life, capabilities, direction.
- **Follow-through.** Did last quarter's carry-forward items get attention? Did the things they said they were leaving behind actually stay behind?
- **Goal outcomes.** Completed, abandoned, paused, or quietly stalled.

## Step 4: Draft

- **What changed?** 2–4 concrete differences between the start and end of the quarter: a new skill or credential, a change in direction or routine. Facts, not feelings dressed up as facts.
- **What did I learn?** 2–4 insights, preferably ones that showed up more than once. Each should be something the user could act on or would want to remember.
- **What am I carrying forward?** Only things that genuinely need another season: recurring carry-forward items, in-progress goals they still care about, practices that are working. Leave out one-off to-dos.
- **What am I leaving behind?** Let-go items that held, abandoned or paused goals, and habits or obligations they've outgrown. If a let-go item came back every month, say honestly that it may not be gone yet.
- **Next quarter.** 3–6 candidate goals or things worth considering, one short line each. No plans, steps, or dates. It's a menu to choose from, not a commitment.

**Voice:** First person, as the user. Short, plain, specific bullets, the way their own entries read. Use real names of tools, places, and projects instead of abstractions. No corporate or self-help language, and don't invent feelings they didn't record.

## Step 5: Check with the user

Show the full draft in chat, laid out like the page. Then:

- Note anything you inferred rather than read (for example, "December has no monthly review yet, so this comes from weekly notes").
- Ask at most two questions, and only where the notes can't answer. Usually that's about **What changed?**
- Revise until they approve. Don't write to Capacities before they say it's good.

## Step 6: Write it to the page

1. Read the quarter page's blocks to get their IDs.
2. Insert each section's bullets directly after its italic prompt line. Don't append everything to the bottom of the page.
3. Don't change goal statuses or create next quarter's goals. Offer that as a separate step.
4. Re-read the page to confirm everything landed under the right headings, then tell the user in a line or two.

> **Customize:** Add your own house rules here: topics to leave out, or how you want the review to sound.
