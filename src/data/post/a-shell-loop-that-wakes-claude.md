---
title: A 61-line shell loop that wakes Claude Code when a message arrives
publishDate: 2026-12-03
excerpt: "I kept asking my coding agent to check WhatsApp and email for me. Claude Code's Monitor tool turns every line a background command prints into an event that wakes the session, so a shell loop that prints only new messages, and stays silent otherwise, made the agent watch my inbox without being asked."
image: '~/assets/images/og-a-shell-loop-that-wakes-claude.png'
draft: false
---

I use Claude Code for most of my day job, which is mostly answering customers on WhatsApp
and email. For the first month the agent only saw a message when I told it to look. On 27
November I typed this, half to myself:

> I need to keep asking you to check wa, email etc... can't you do that yourself every
> minute or 90 seconds... instead of me always chasing like a glorified intern?

The agent can't look at anything between my messages. A turn starts when I write
something and ends when it answers. To check WhatsApp on its own, it needed something
outside it to notice a new message and start a turn.

## The Monitor tool

Claude Code has a tool called Monitor. The agent starts a command in the background, and
every line that command prints to stdout arrives in the session as an event, which wakes
the agent even when I'm not typing. The agent reads the line, decides what to do, and goes
back to waiting.

So I needed a shell script that prints one line for each new message and nothing else.
Each line costs a turn, which costs tokens, so the script should print nothing when
nothing has arrived.

## The scheduled syncs

Two scheduled jobs were already collecting my messages under launchd, independently of
any Claude session:

- every 15 minutes, a WhatsApp sync that copies the desktop app's database, extracts the
  messages, and appends each new inbound message to `wa-new.jsonl`, one JSON object per
  line, deduplicated by message id;
- every hour, a Gmail sync that saves the print view of every recent thread through a
  signed-in Chrome profile, and keeps a JSON file of threads with the sender and date of
  each thread's last message.

Both only write to files. The watcher reads those files and prints a line for each new
message.

## The loop

The watcher is a `while true` with a 90-second sleep. Condensed, with two inline
Python snippets replaced by function names:

```bash
while true; do
  dow=$(date +%u); hm=$(date +%H%M)
  if [ "$dow" -le 5 ] && [ "$hm" -ge 0800 ] && [ "$hm" -lt 1800 ]; then
    python tools/sync_wa.py --quiet >/dev/null 2>&1 || echo "WA sync failed $(date +%H:%M)"
    total=$(wc -l < raw/inbox/wa-new.jsonl)
    if [ "$total" -gt "$seen_wa" ]; then
      tail -n $((total - seen_wa)) raw/inbox/wa-new.jsonl | print_new_messages
      seen_wa=$total; echo "$seen_wa" > raw/status/watch-seen
    fi
    if [ $((n % 10)) -eq 0 ]; then check_gmail; fi
    n=$((n + 1))
  fi
  sleep 90
done
```

On weekdays between 08:00 and 18:00 it runs the WhatsApp sync itself every 90 seconds,
ten times as often as the scheduled job. Because `wa-new.jsonl` is append-only, the
watcher only has to remember how many lines it has already seen. Each new line becomes
output like this:

```text
WA 14:02 chat 87 <chat name> | <sender> : <first 160 characters of the message>
```

Every tenth pass, about every 15 minutes, it runs the Gmail sync, takes a sorted snapshot
of the threads whose last message came from outside the company, and compares it with the
previous snapshot using `comm -13`. A thread id that appears, or whose last-message date
changes, is a new email waiting on me:

```bash
gm_snap | sort > "$gm_state.new"
comm -13 "$gm_state" "$gm_state.new" | while read -r id _; do print_thread "$id"; done
mv "$gm_state.new" "$gm_state"
```

Each snapshot line is a thread id and a date, so `comm` catches both new threads and new
replies on old ones. A thread drops out of the snapshot when someone at the company
replies, so it can't wake the agent twice for the same message.

## Restarting every 30 minutes

A Monitor run has a maximum timeout, and the longest I could give it was 30 minutes. The
agent re-arms it when it expires. Without saved state, each new run would start counting
from zero, and every message from the past half hour would arrive again. Or, if it
initialised from the current line count, any message that arrived during the gap would be
lost.

The WhatsApp position is saved in a file, `raw/status/watch-seen`, every time the count
changes. A new run reads it and continues from there. The Gmail snapshot is taken
fresh at start-up, which means an email that arrives in the seconds between two runs is
missed by the watcher. It still lands in the inbox file the agent reads every morning.

## Failures

If the WhatsApp sync fails, the loop prints `WA sync failed 14:02`. Without that line, a
broken sync would look the same as an afternoon with no messages.

Gmail has a failure that repeats: when the Chrome profile is signed out, every sync fails
the same way. The loop prints `GMAIL SIGNED OUT` once and then stays quiet until a sync
succeeds again. Printing it every 15 minutes would wake the agent 40 times a day with the
same news.

## What the watcher leaves out

Some of the chats I'm in are with colleagues, drivers and suppliers who confirm things all
day. A file of muted chat names keeps those out of the output. My personal chats never
reach `wa-new.jsonl` in the first place, because the extractor drops them before writing
anything.

The rest of the filtering happens in the agent. The instructions it reads at the start of
every session say what to do with an event: open the chat or thread at the source, then
bring me either the answer or a draft reply. The first version reported every event to me,
including "nothing here needs you", and I asked it to stop. If there is nothing for me, it
should say nothing. A turn woken by a
message that needs nothing from me now ends without any text.

## Result

The agent now sees a customer's WhatsApp message within about 90 seconds of it arriving,
reads the chat's history, and starts on a reply without my asking. It never sends
anything. I send the drafts myself.

The watcher only runs while a Claude session is open. When no session is open, the
launchd jobs keep collecting, and the next session starts by reading what they collected.
