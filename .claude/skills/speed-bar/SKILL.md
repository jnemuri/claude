---
name: speed-bar
description: Find what is slowing a project, plan or business down and turn it into a time-boxed plan that ships a measurable version one fast, using James Currier's "speed bar" ideas from My First Million. Use when the user wants to move or ship faster, feels stuck, is overplanning or polishing, has a long timeline or roadmap to compress, asks what to cut from a version one, or says "speed bar", "speed audit" or "make me faster". Not for software performance (slow code, queries or page loads).
---

# Speed Bar

Most timelines are defaults inherited from school and big companies, not real constraints. Find the default, replace it with a chosen deadline, and leave the user with something to ship and measure.

Core rule: **pick the time first, then ask what fits inside it.** Never start by estimating how long the full idea takes.

## Before you start

Look at what already exists: the plan, repo, roadmap or notes the user points to, and recent git history if it is a code project. Base the audit on evidence such as dates, unfinished work and time between releases.

You need three things. Ask only for what you cannot find, in one message:
1. What are you trying to make happen, and for whom?
2. When did it start, and what has reached a real user so far?
3. What are you waiting on?

If the user wants to go straight ahead, state your assumptions and continue.

## Steps

### 1. Measure the current speed bar
State the current pace in one line: "X weeks in, Y shipped, next release in Z." For each long item, ask who set that duration. Sort it:
- **Real:** physics, law, contracts, money clearing, another party's fixed date.
- **Inherited:** "that's how long it takes", approvals nobody requires, polish, waiting for confidence.

Only inherited time gets compressed.

### 2. Name the main brake
Choose the one or two that the evidence supports. Do not list them all.

| Brake | Sign | Counter-move |
|---|---|---|
| Output-first planning | Scope is fixed, date keeps moving | Fix the date, cut scope |
| Too much runway | "We have 18 months" | Act as if this is the last 30 days: what would you ship? |
| Polish | Version one must be impressive | Version one only has to be measurable |
| Fear of looking bad | Launch keeps slipping, name or brand worries | Test under a throwaway name and URL |
| Inventing | Building something with no proven demand | Copy what people already pay for; win on distribution or execution |
| Unclear words | Nobody gets it, or features stand in for a pitch | Write the words before building |
| People and process | Meetings, reviews, experts quoting long norms | One owner, no standing meetings, a short box |
| Avoidance | The user knows the next step and is not doing it | Name the feeling, give it 90 seconds, then take the smallest step |

### 3. Set the box
Recommend one length; do not offer a menu.
- **90 minutes:** decide between ideas, or plan a batch of tests
- **8 days:** a first version or a landing-page test
- **30 days:** a product launch with real users

Default to the shortest box that still produces a real signal. Write down the actual end date.

### 4. Write the words
Before listing features, draft the one-line promise in language the customer already has a budget or desire for ("lemonade cleanse", not "lemonade"). Give 3 options and pick one. If the words are weak, test the words before building.

### 5. Cut to what fits
Split the scope into **In the box**, **Faked or done by hand**, and **Cut**. Keep only what is needed to put it in front of a real person and measure one thing. If it still does not fit, cut again; do not extend the box.

### 6. Decide in advance what the result means
Set one metric and a threshold, then what happens next: continue, change, or move to the next idea. Most attempts fail, so have the next one or two tests queued.

## Output

Keep it to about a page:

```
**Speed bar now:** <one line, with evidence>
**Main brake:** <brake> because <evidence>
**The box:** <length>, ends <date>
**The words:** <one-line promise>

**In the box:** ...
**Fake or do by hand:** ...
**Cut:** ...

**Measure:** <metric>. At or above <threshold>: <next>. Below: <next>.
**Queued next:** <test 2>, <test 3>
**Do today:** <one action finishable in under an hour>
```

Then offer to do the "Do today" action yourself if you have the tools.

When the box ends, compare what shipped with the plan, name what ate the time, and set the next box. Aim for more cycles, not longer ones.

## Limits

- Move fast on things that can be undone. Keep normal care for payments, security, personal data, legal commitments, health and safety, large or irreversible spending, and anything sent to real customers at scale.
- Speed is not longer hours. Cut scope and waiting before suggesting more work.
- "Copy" means a proven model, not someone's code, content, trademark or brand.
- A throwaway name is for avoiding ego, not for deceiving people. Do not take money or personal data under a false identity.
- Do not diagnose the user. If they seem in real distress, set the plan aside.
- Never invent the user's numbers, dates or customer feedback.

For the examples and timestamps behind each idea, read `references/source-notes.md`. Use an example only when it helps the user decide.
