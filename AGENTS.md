# The Forge: how to edit this page

AGENTS.md and CLAUDE.md are the same text, so any AI finds it. If you change one, change the other.

## What this is
One web page for the men in The Forge, the men's discipleship program at Living Word Church.
It shows this week's focus, the weekly call button, the next gathering, messages and the full schedule.
The page is `index.html`. Pictures are in `img/`. There is no build step and nothing to install.
GitHub Pages publishes the `main` branch. A change is live within about 10 minutes of reaching `main`.

Josh leads The Forge and decides all the words. If you don't have the words, ask Josh. Never make up a week title, focus, project, Scripture, date or link.

## What changes, and where
Search `index.html` for the comments in capitals.

**1. `WEEKLY 1 of 2: THIS WEEK`, every Monday**

| What | Find |
| --- | --- |
| Month number and name | `id="month"` |
| Week dates, in capitals | `id="weekdates"` |
| Week number and title | `id="weektitle"` |
| This week's focus | `id="lead"` |
| Practical project | `id="project"` |

Get the week and dates from "View all weekly workbook dates" lower on the same page. Weeks run Monday to Sunday.
Christmas Week and Easter Week have no number. See "Holiday Weeks" on the page.
Months follow the schedule: Month 1 is Weeks 1-4, Month 2 is 5-8, Month 3 is 9-12, Month 4 is 13-16, Month 5 is 17-20, Month 6 is 21-24.
Week titles, focus and projects come from the workbook, so ask Josh for them.

**2. `WEEKLY 2 of 2: NEXT GATHERING`, the day after each gathering**

Change the date, time and place in the words. Then change the ADD TO CALENDAR link right under them to match:
- `UID`: the date in `forge-gathering-YYYYMMDD`
- `DTSTART` and `DTEND`: the start and end in UTC, from the table
- `SUMMARY`: which month is being previewed (`%20` is a space, `%7C` is a bar)
- `LOCATION`: only if the place changes
- `download="..."`: the date in the file name

Values for a 4:00 PM Eastern start and one hour. Confirm the time with Josh; the page gives a start time only for the next gathering.

| Gathering | DTSTART | DTEND |
| --- | --- | --- |
| January 3, 2027 | 20270103T210000Z | 20270103T220000Z |
| January 31, 2027 | 20270131T210000Z | 20270131T220000Z |
| February 28, 2027 | 20270228T210000Z | 20270228T220000Z |
| April 4, 2027 | 20270404T200000Z | 20270404T210000Z |
| May 2, 2027 | 20270502T200000Z | 20270502T210000Z |

April and May are one hour earlier in UTC because of daylight saving time.

**3. `MESSAGES`, when Josh adds or swaps one**

Copy a whole existing card (`<a ... class="forge-george-card">` to `</a>`). Change the link, picture, `alt` text, title and speaker.
Put new pictures in `img/`, wide shape, under 300 KB, lowercase file name with no spaces.

## Design rules
- Keep the look: charcoal background, off-white text, orange accents, Impact headings, square corners.
- Reuse the styles already in the file. Add no fonts, frameworks, scripts or trackers.
- No text on top of photos.
- Keep week titles short so they fit on a phone.
- Links to files on this page stay relative, like `img/logo.png`. Never start them with `/`, or they break at this address.

## Don't touch unless Josh asks
- The logo and the long `<filter>` code above it. It turns the logo light for the dark page.
- The `<style>` block.
- The `noindex` line near the top. It asks search engines to leave the page out.
- The Round 1 schedule and holiday dates.
- `.nojekyll`, the repository settings and the GitHub Pages settings.

## Check before you finish
1. Preview: run `python3 -m http.server 8000` in this folder and open `http://localhost:8000`.
2. Look at phone width (390) and desktop width (1440). Nothing cut off, every picture showing.
3. The week number, week dates and month agree with the schedule on the page.
4. The gathering words and the calendar link say the same date and time.
5. Every link you changed opens.
6. Only the lines you meant to change are different.
7. Tell Josh exactly what changed, old words and new words, and what you could not check.

## Saving
- One small change per commit, with a plain message such as `Update page to Week 8`.
- Work on a new branch and open a pull request. Josh merges it. Push straight to `main` only if Josh says so.
- Never force push, delete `main` or rewrite history.

## Undo
Revert the pull request or the commit, so the history stays. Don't retype the old words from memory.

## Privacy
Everything here is public, including old versions.
Never add passwords, keys, private phone numbers, email addresses, home addresses, prayer requests, attendance or the names of men in the group.
