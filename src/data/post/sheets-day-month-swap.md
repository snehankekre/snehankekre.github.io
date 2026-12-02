---
title: A Google Sheet swapped the day and month in 521 of our dates
publishDate: 2026-12-01
excerpt: "A shared Google Sheet was set to a US locale while everyone typing into it wrote dates day first. Sheets stored 5/2/2025 as 2 May and kept 16/01/2025 as text, and both cells looked right to the people reading them. The way the dates split into those two piles is enough to repair them."
image: '~/assets/images/og-sheets-day-month-swap.png'
draft: false
---

At work I inherited a shared Google Sheet that tracks a few hundred customers through a
sequence of steps. Each step has a date column, and several people have been typing into
it since at least 2022. On my second day I wrote a script to count the steps finished
each week, which meant reading those dates with code for the first time. Hundreds of them
were in the wrong month, and nobody using the sheet could see it.

## What Sheets did with the dates people typed

The spreadsheet's locale was United States. The Sheets API reports it as
`"locale": "en_US"`. I don't know who set it or why. It may have been the default of
whoever created the file. The locale decides how Sheets parses what you type into a
cell, and in en_US a date is month first.

Everyone who typed into this sheet writes dates day first. When someone typed
`5/2/2025` meaning 5 February, Sheets parsed it as May 2, stored May 2, and gave the cell
the format `mm/dd/yyyy`. The cell then displayed `05/02/2025`, the same characters the
person typed. Everyone who read it later read it day first too, so nobody saw a problem. Sorting, filtering, and every formula saw 2 May.

When someone typed `16/01/2025` meaning 16 January, Sheets could not parse it, because
there is no month 16. It kept the cell as text. In the grid, text is left-aligned and
dates are right-aligned, and that was the only visible difference.

Every date typed day first therefore ended up either stored as a wrong date or kept as
text, depending only on whether its day of the month was 12 or less.

## Counting both kinds of cell

The last export of the sheet has 632 cells stored as dates with a numeric format such as
`mm/dd/yyyy`, and 942 text cells that contain something shaped like a date.

| | Cells | Pattern |
|---|---|---|
| Stored as dates | 632 | 621 have a day of the month of 12 or less |
| Text that looks like a date | 942 | 925 have a first number greater than 12 |

If the stored dates were what they claimed, their days would be spread across the month,
and about 12 in 31 of them, or 39%, would fall on day 12 or earlier. In this sheet 621 of
632 do, which is 98%. The day of the month of every stored date:

```text
day  count
 1 ██████████████████ 54
 2 █████████████████████████████████████ 111
 3 ██████████████ 43
 4 ██████████████████████████ 79
 5 ████████████ 35
 6 █████████████████████ 63
 7 ███████████ 34
 8 ██████████ 31
 9 ████████████████ 49
10 █████████ 28
11 █████████████████████ 62
12 ███████████ 32
13 ▏ 1
15 ▏ 2
19 ▏ 2
21 ▏ 1
22 ▏ 1
26 ▏ 1
27 ▏ 1
29 ▏ 1
30 ▏ 1
```

The "day" in that chart is the month people typed. The chart stops at 12 because there
are only 12 months.

In 925 of the 942 text cells, the first number is greater than 12, so it can only be a
day. These are the dates Sheets could not parse. Together with the stored dates they
account for nearly every date anyone typed.

Thirteen cells look typed month first: 11 stored dates with a day above 12 (a stored 13
February can only have come from `2/13/2026`), and 2 text cells such as `7/24/2026`.
Eight of the 11 are on one tab. Some of the 11 may come
from the date picker, which inserts a correct date whatever the locale. I can't tell
those apart from typed ones.

## Changing the locale leaves the stored dates wrong

A date cell in Sheets stores a number, the count of days since 30 December 1899. The
locale controls how typed text becomes that number, and how the number is displayed
afterwards. Switching the file to en_GB would not touch the stored numbers. The swapped
cells would start showing `02/05/2025`, which is 2 May written day first and no longer
matches what the person typed. Sheets discarded what the person meant when it parsed the
input, so the dates have to be reconstructed from the cells.

## Repair rules

I wrote a script that reads an xlsx export of the sheet with
[openpyxl](https://openpyxl.readthedocs.io/). For a date cell openpyxl returns the stored
value as a Python `datetime` and the cell's display format as a string such as
`mm/dd/yyyy`. The rules use both, and the script applies them in order.

1. A stored date whose format spells out the month, such as `d mmm yyyy`, is kept as it
   is. Anyone who looked at that cell saw the month as a word, so a wrong month would
   have been visible.
2. A stored date with a day above 12 is kept, because only month-first input could have
   produced it. So is one whose day and month are equal, since both readings are the same
   date.
3. Every other stored date has its day and month swapped back.
4. Text is read day first, unless the second number is above 12 and can't be a month.
5. A date in the future, in a column that records something that has already happened (a
   signature, a sent message), is suspect. If the other reading is in the past, the
   script uses that one. If not, it leaves the cell blank and flags it for a person.

The code for stored dates:

```python
if isinstance(v, datetime.datetime):
    d = v.date()
    if "mmm" in fmt or d.day > 12 or d.day == d.month:
        raw = d  # unambiguous as stored
    else:
        # typed day first, stored month first; keep the stored reading as the alternative
        raw, other = datetime.date(d.year, d.day, d.month), d
```

Rule 3 assumes everyone typed day first, which the chart above supports for most of the
sheet. On one tab it doesn't hold.

## A tab where people typed both ways

Eight of the 11 month-first dates are on one tab of 129 stored dates. At least one person
on that tab typed month first, so a stored `6/10` there could mean either 6 October or 10
June, and rule 3 would be a guess.

For the date columns on that tab, the script uses the rest of the row. The steps for one
customer usually happen within weeks of each other, so the script measures how far each
reading is from the dates in the same row that are beyond doubt, and keeps the closer
one. If the two distances differ by less than 20 days, it flags the cell for a person
instead. Thirty-eight cells were settled this way. One of them held the
text `6/10/2026 special`. The same row had dates of 8 September and 21 September 2026
that could only be read one way. 6 October is 15 days from the nearer of them, and 10
June is 90 days away, so the cell became 6 October 2026.

## Notes and typos in the text cells

Forty-nine cells had a date followed by a note, such as
`23 June 2026, resent: 8 Sept 2026`. The script takes the first date for the column and
moves the whole text into a Notes column, so the note survives.

The typos included years typed as `20252`, `20216`, `206` and `0205`. A missing
separator, `10/102024`. A shifted key, `07{3-2024`. A missing month, `16/0/2023`. The
letter O typed for a zero, four times. A year of 2028 on something signed in 2018. Where
another document settled the question, such as a later step in the same row or a separate
tracker that records the signed paperwork, I decided the date by hand and wrote the reason
into the script, so it appears next to the change. Nineteen cells needed someone who knew
the customer, and went to a Date review tab with a suggested date and the reason it needed
a person.

## The change log

The script changed 1,658 date cells:

| Rule | Cells |
|---|---|
| Text turned into a date | 934 |
| Day and month swapped back | 521 |
| Already a correct date, given the new format | 60 |
| First date of several in one cell, full text kept in Notes | 49 |
| Reading closest to the other dates in the row | 38 |
| Typo settled by hand, with the reason written down | 56 |

Every one of them has a row in a Change log tab with the original cell's address, the old
value as stored, the new value, and the rule that produced it. Nothing was deleted. Text
that didn't fit a date column went to Notes. Anyone who doubted a date could look up the
original cell and read why it changed.

The cleaned copy replaced the old sheet on 5 November 2026. Every date column in it uses
the format `d mmm yyyy`. That doesn't stop Sheets from parsing `5/2/2025` as 2 May, but
the cell now shows `2 May 2025` as soon as the person presses Enter, so they can see the
mistake and fix it.

## Checking another sheet

If people in different countries share a sheet, look at File > Settings > Locale before
they start typing, and give date columns a format with the month as a word. If you have
inherited a sheet that already has years of dates in it, count the days of the month of
its stored dates. In a sheet without the problem, roughly 39% fall on day 12 or earlier.
This one had 98%.

```python
import datetime, openpyxl
from collections import Counter

wb = openpyxl.load_workbook("export.xlsx", data_only=True)
days = Counter(
    c.value.day <= 12
    for ws in wb for row in ws.iter_rows() for c in row
    if isinstance(c.value, datetime.datetime) and "mmm" not in c.number_format.lower()
)
print(f"{days[True] / sum(days.values()):.0%} of stored dates fall on day 12 or earlier")
```
