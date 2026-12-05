---
title: I made 62 promises to customers in 11 days, and 58 had no date
publishDate: 2026-12-04
excerpt: "\"I'll get back to you\" is a promise, and nothing tracks it. I wrote a script that finds those sentences in my sent email and WhatsApp, gives each a due date, and closes it when I write to that person again. The first thing it showed me is that I almost never say when."
image: '~/assets/images/og-finding-the-promises-in-my-sent-mail.png'
draft: false
---

Most of my job is answering customers, and a lot of my answers end with some version of
"I'll check and come back to you." Nothing tracks those promises except my memory, and
the customer usually remembers them better than I do.

I wrote a script that reads what I send, finds the sentences that promise something,
gives each one a due date, and puts it on a list. I wrote it on 25 November, ran it back
over the previous week, and since then it runs every hour. Over the 11 days from 18 to 29
November it found 62 promises, and 58 of them didn't name a date.

## What counts as a promise

A promise here is a sentence in a message I sent to someone outside the company, in an
email or a customer's WhatsApp chat, that matches this pattern:

```python
PROMISE = re.compile(
    r"\b(?:I'll|I will|we'll|we will|I'm going to)\s+(?:\w+\s+){0,3}?"
    r"(?:come back|get back|send|confirm|update|let you know|follow up|share|forward"
    r"|pass (?:it |this )?on|chase|check|reply|answer|write)"
    r"|\b(?:вернусь|сообщу|пришлю|отправлю|напишу вам|уточню|проверю|передам)", re.I)
```

The English half needs a first-person future ("I'll", "we will") followed within three
words by a verb of delivery, so "I'll send", "I'll get back to you" and "we will confirm
the date" all match. The Russian half is a list of single words, because Russian doesn't
need the "I'll". `сообщу` ("I'll let you know") and `пришлю` ("I'll send") are perfective
verbs in the first person singular, and in Russian that form already means a future
action by me, so one word is enough to make a promise.

For email, the script reads each message only down to the first line of quoted text
(`>`, `On ... wrote:`, `From:`), so a promise I made last week and quoted today doesn't
count twice. It splits the message into sentences and keeps every one that matches. An
earlier version kept only the first, and lost a promise about a video that came after a
promise about a payment in the same email.

## Due dates

If the sentence names a time, that's the due date. The parser handles the forms I use:

```python
wed = dt.date(2026, 11, 25)
assert due_from("I'll come back to you by Friday", wed) == dt.date(2026, 11, 27)
assert due_from("I'll send it tomorrow", wed) == dt.date(2026, 11, 26)
assert due_from("we will reply by 13 November", wed) == dt.date(2026, 11, 13)
assert due_from("by the end of November", wed) == dt.date(2026, 11, 30)
assert due_from("I'll confirm next week", wed) == dt.date(2026, 12, 4)
assert due_from("сообщу в пятницу", wed) == dt.date(2026, 11, 27)
assert due_from("I'll update you in January", wed) == dt.date(2027, 1, 1)
assert due_from("I'll let you know", wed) is None
```

"Next week" means the Friday of next week. A date in the past by more than 60 days moves
to next year, so a promise in November about "15 January" lands in January 2027.

When the sentence names no time, the script sets a default. A sentence that waits on something
else ("I'll update you as soon as it's filed", "once they confirm", "when I hear back")
gets 7 days. Anything else gets 2 days.

## Closing a promise

A promise closes automatically when I send another message in the same email thread or WhatsApp
chat at least 30 minutes after the promise. I often send two or three messages in a row,
and a follow-up five minutes later is part of the same reply.

Rows I type by hand into the same list never close automatically. The script only touches
rows it created, which it marks with a key prefix.

## Results

| | Promises |
|---|---|
| Found | 62 |
| Named a date or day | 4 |
| No date, waiting on something (7-day default) | 32 |
| No date, nothing to wait on (2-day default) | 26 |
| Closed by a later message | 40 |
| Closed by hand | 6 |
| Still open on 29 November | 16 |

Thirty-six of the 62 were on WhatsApp and 26 in email.

In 58 of 62 promises I told a customer I would come back to them and didn't say when.
Almost every due date on my list is one of the script's defaults, and the customer never
sees those dates because they aren't in the message I sent.

## Limits

The closing rule is loose. Any later message from me in the same thread counts as the
promise kept, even if it's about something else. If I write to the same customer about
anything else 30 minutes later, the promise closes. I haven't measured how often that
happens. The six I closed by hand don't tell me either, because those were promises kept
somewhere the script doesn't look, such as a group chat or a message a colleague sent.

The pattern also misses promises that don't use its words. "Let me check" isn't a match,
and neither is "I'm on it". I can't count the misses without reading every message I
sent.
