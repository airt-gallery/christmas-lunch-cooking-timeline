# Christmas lunch cooking timeline

A free, offline Christmas lunch cooking timeline for your phone. Pick the time you want to eat, add each dish with its prep, cook and rest (or cool) times, and it works backwards to a start time for every step, sorted into one timeline.

Built by MSTR BLDR on **AiRT Official**, to teach working backwards from a deadline.

## What it does

- **When do you want to eat?** Pick a serving time (it starts at 1:00 pm).
- **Add a dish.** A name (up to 40 characters), prep, cook and rest or cool times in whole minutes (0 to 1440; a blank box counts as 0), and a tick for dishes that go in the oven. A dish name that's already on the list, in any mix of capitals, is refused. Up to 30 dishes.
- **Your timeline.** Every step from every dish in one list, sorted by clock time, for example "11:25 am Start prepping: Glazed ham (20 min)", ending with "Serve lunch". A summary says when to start and how long before you eat.
- **The day before.** Steps that fall before midnight get a "Day before" tag (for example a pavlova that cools in the oven overnight).
- **Oven clash.** If two oven dishes are in the oven at the same time, a gentle warning says when they overlap. That's fine if they fit together at the same heat; if not, change a time.
- **Edit and delete.** Edit fills the form and saves the dish in place. Delete and Clear everything each need two taps, and disarm after 5 seconds.
- **Food safety, the general rules.** A short general note: keep hot food hot and cold food cold, check meat is cooked right through, and put leftovers in the fridge straight away (don't leave cooked food out for more than 2 hours). General guide only.
- Saved in this browser only (key `christmas-lunch-cooking-timeline-data`). Works offline. One file, plain HTML, CSS and JavaScript. No libraries, web fonts, pictures, logos, trackers or Ai features. Anything you type is shown as plain text.

Use the times from your own recipe or packet. The dishes and times in the video are made up.

## Working backwards (today's skill)

- **Start at the finish line:** all times are minutes from midnight on lunch day. For each dish, *done cooking* = serving time minus rest; *start cooking* = done minus cook time; *start prepping* = start minus prep time.
- **Sort by the clock:** every step from every dish goes into one list, earliest first. At the same minute, prepping comes before cooking, and Serve lunch is always last.
- **Before midnight:** a negative number of minutes is the day before. The clock turns it back into a normal time with a "Day before" tag.
- **Oven clash:** for every pair of oven dishes, the overlap starts at the later of the two start times and ends at the earlier of the two finish times. If the start is before the end, they overlap.

## How it was tested

Checked in headless Chrome with the internet blocked (69 automated checks, all pass). 600 random lunches (1 to 12 dishes, any serving time, cook and rest times up to 24 hours): every step time, the sort order, every clock time and day label, and every oven clash matched a separate Python calculation. A hand-checked 1:00 pm lunch (four dishes) matched step by step, including the oven clash times. Serving at 12:30 am and 6:00 am put the early steps on the day before; a pavlova with a 15-hour cool lands the evening before. Also checked: adding dishes with the button and Enter, doubles, empty names, bad times (-5, 1.5, 1441) and all-zero dishes refused, blank boxes as 0, the 30-dish limit, editing in place (and a clash going away), Cancel, renaming to a name already used refused, the two-tap delete and its 5-second disarm, the serving-time change, saved after a reload, the two-tap clear, odd names (like `<img ...>`, `<script>`, quotes, emoji and right-to-left text) shown as plain text in the list, timeline and warnings, odd or broken saved data falling back safely, every visible button and field at least 44 px, no sideways scroll at 320 px, 390 px and 1280 px, no console errors and no network requests.

## How to run

**Use it free:** https://airt-gallery.github.io/christmas-lunch-cooking-timeline/

Or run it locally:

1. Download `index.html`.
2. Open it in any modern browser, on your phone or computer.
3. On a phone, use the browser's "Add to Home Screen" so it opens like an app.

## The ASTARR prompt used

PROBLEM: Every Christmas I cook lunch for the family, and every year something is late or cold because I lose track of when each dish has to start. I want to pick a serving time and have the start times worked out for me.

ASTARR PROMPT

ACT AS: A friendly Australian app builder and home cook who plans big family meals and explains the maths in plain words.

SPECIFIC TOPIC: A Christmas lunch cooking timeline for a home cook. I pick the time we eat, add each dish with its prep, cook and resting times, and it works backwards to a start time for every step.

ACTIONS: Let me set the serving time and add, edit and delete dishes, with prep, cook and rest or cool times in minutes, and a tick for dishes that go in the oven. Work backwards from the serving time and show one timeline sorted by clock time, like "10:40 am Start prepping the glazed ham". Mark any steps that fall the day before. If two oven dishes are in at the same time, show a gentle oven clash warning. Add a short, general food-safety note. Then test it: times across midnight, edits, deletes, odd dish names and a reload.

RESULT&RULES: I want one mobile web page with big buttons, saved on this phone only. No connections to the internet or Ai tools, and no outside fonts, pictures or logos. Plain summery colours. Show anything I type as plain text. Food-safety wording general only, with no medical claims. Australian English, family-friendly, no personal details.

ASTARR = Act As, Specific Topic, Actions, Result, Rules.

## Licence

Code and wording: MIT. See [LICENSE](LICENSE).

---
Sponsored by BizWithAi.ai, your Ai solutions partner.
