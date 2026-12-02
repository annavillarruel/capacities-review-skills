---
name: monthly-review
description: Draft a monthly review in Capacities (Patterns, Carry forward, Let Go) from that month's daily notes, then add it to the month page once the user approves. Use when the user asks for their monthly review or to review a month.
---

# Monthly review

The user keeps a monthly review in Capacities. Each month page (object type `month`, titled like "November 2026") ends with three sections, each followed by an italic prompt line:

- **Patterns**: *What kept showing up?*
- **Carry forward**: *What deserves attention next month?*
- **Let Go**: *What am I no longer carrying forward?*

Fill in those three sections. Leave everything else on the page alone, including any embedded queries, plans, or properties.

> **Customize:** If your month pages, sections, or daily-note headings use different names, change them here.

## Step 1: Pick the month

- If the user names a month, use it.
- Otherwise use the month that just ended. If today is in the last few days of a month, assume they mean the current month and say so in one line.

## Step 2: Gather the material

Read everything before drafting. Batch independent reads together.

1. Find the month page with a Capacities search for the month name (object type `month`), then get its content. If the three sections already have content, show it and ask whether to add to it or start fresh. Never overwrite silently.
2. List daily notes (object type `Daily Note`). Their titles are ISO dates. Keep only the days in the month under review.
3. Read **every** daily note for the month in full. A daily note usually has:
   - what the user did that day
   - an evening review (for example: wins, challenges, improvements, highlights, moment of joy)

   A day with an empty review still counts. Use whatever else is on the page, and mention which reviews aren't filled in yet.
4. Read the **previous month's page** for its Carry forward and Let Go. Continuity is one of the most useful things to point out: did the user follow through on what they meant to carry forward, and does something they meant to let go keep coming back?
5. If they're relevant, look at current goals and projects (object types `goal` and `project`, plus dated tasks) so Carry forward lines up with what's actually planned for next month.

## Step 3: Draft in chat first

Show the draft in chat. Don't write anything to Capacities yet.

**Patterns** (usually 5–8 bullets). Look for:
- The shape of the month (busy stretches, rest stretches, turning points), with dates
- Recurring challenges and how the user responded
- Habits or rituals that stuck and ones that dropped off (count how often things happened when you can)
- People and social energy, plus any need for alone time
- What brought joy (often small)
- Progress on goals and projects
- Things the user keeps coming back to
- Comparisons with last month ("October asked for X; on 11/24 you did it")

Ground every observation in the notes. Cite dates and quote the user's own phrases. Be honest about things that slipped, but stay warm, not preachy.

**Carry forward** (about 4–6 bullets): what's working and worth protecting, plus concrete next steps tied to real projects and dated tasks.

**Let Go** (about 3–5 bullets): patterns the user has flagged, things that keep resurfacing, or guilt and habits that no longer help. Phrase them as releases, not scolding.

End with: "Want me to add these to your [Month Year] page?"

## Step 4: Write it to the page once approved

1. Read the month page's blocks to get their IDs.
2. Insert each section's bullets directly after its italic prompt line. Don't append everything to the bottom of the page.
3. Rewrite the bullets in **first person, in the user's voice** ("I took a full reading day without guilt"), shorter than the chat version.
4. Confirm in a sentence or two what you added and that nothing else on the page changed.

## Tone and care

- Match the user's voice as it shows up in their notes.
- Don't invent anything. If part of the month is thin, say so instead of filling it in.
- If the notes include health details, mention them only briefly and in general terms, and only when they matter for a pattern.

> **Customize:** Add your own house rules here: topics to leave out, tags to skip, or how you want the review to sound.
