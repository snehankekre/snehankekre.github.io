---
title: My Mac keeps the last three hours of audio and transcribes only what I ask for
publishDate: 2026-12-05
excerpt: "I record conversations with a phone app and forget to press record about as often as I remember. So my laptop now records all the time into a three-hour ring buffer, built from one ffmpeg command, and nothing becomes text until I ask. 60 lines of shell, a 111-line menu-bar app, and one ffmpeg flag that took me a while to find."
image: '~/assets/images/og-a-microphone-that-keeps-the-last-three-hours.png'
draft: false
---

I record conversations with a recorder app on my phone. Afterwards I upload the file,
download it to my laptop, and hand it to Claude to transcribe. That part works. The part
that fails is me, at the start, remembering to press record. The conversations I most
want a transcript of are the ones that turn important halfway through, when it's too late.

So my Mac now records all the time. It keeps the last three hours in five-minute chunks
and throws away anything older. Nothing turns into text until I ask for it, and when I
ask, I say it in plain words: "what did he just ask me?" The whole thing is a 60-line
shell script, a 111-line Swift menu-bar app, ffmpeg and whisper.cpp.

This is a microphone that is always on, so the people around me know about it. macOS
tells them too, with an orange dot in the menu bar that I tried and failed to get rid of.
More on that below.

## The buffer is one ffmpeg command

```sh
ffmpeg -nostdin -f avfoundation -i ":default" -ac 1 -ar 16000 \
  -c:a libopus -b:a 16k \
  -f segment -segment_time 300 -segment_wrap 36 -reset_timestamps 1 \
  -segment_format_options flush_packets=1 \
  "$DIR/chunk%02d.opus"
```

`-f avfoundation -i ":default"` reads whatever macOS considers the current microphone.
The audio goes out as 16 kHz mono Opus at 16 kbps, which is plenty for speech and is
what whisper wants anyway.

The segment muxer cuts the stream into files of 300 seconds each, named `chunk00.opus`,
`chunk01.opus` and so on. `-segment_wrap 36` makes the counter go back to 00 after 35, so
the 37th chunk overwrites the first. 36 chunks of five minutes is three hours. The ring
buffer has no cleanup code, no cron job and no `find -mmin +180 -delete`. ffmpeg
overwrites the oldest file on its own.

The script starts this with `nohup` and writes the PID to a file. `ear.sh off` kills it
and deletes every chunk, so turning it off also forgets.

## The chunk that stayed empty

My first test recorded for 17 seconds and then tried to transcribe it. The live chunk
was 0 bytes. ffmpeg was running and using CPU, and the file was empty.

At 16 kbps, 17 seconds is about 34 KB, and ffmpeg's output buffer holds 32 KB, so I
assumed it was buffering and added `-flush_packets 1`. I restarted, spoke for a few
seconds, and the file was still 0 bytes.

The segment muxer opens a separate inner muxer for each chunk file. `-flush_packets 1`
on the command line sets the option on the outer segment muxer, and the Ogg muxer
writing the actual file never sees it. Options for the inner muxer go through
`-segment_format_options`:

```sh
-segment_format_options flush_packets=1
```

With that, the same test produced an 8,795-byte file within a few seconds. The most
recent stretch of audio is the one I usually want, and it is always in the chunk ffmpeg
is still writing, so without the flag the last few seconds before I asked were never in
a transcript.

## Getting text out

Getting the last N minutes out takes two ffmpeg calls and one whisper call.

```sh
ls -tr "$DIR"/chunk*.opus | tail -n $((min / 5 + 2)) \
  | sed "s|^|file '$PWD/|; s|\$|'|" > "$tmp/list"
ffmpeg -f concat -safe 0 -i "$tmp/list" -ar 16000 -ac 1 "$tmp/all.wav"
ffmpeg -sseof -$((min * 60)) -i "$tmp/all.wav" "$tmp/cut.wav"
whisper-cli -m ggml-large-v3-turbo.bin --vad -vm ggml-silero-v5.1.2.bin \
  -l auto -otxt -of "$out-transcript" -f "$tmp/cut.wav"
```

The chunks are sorted by modification time with `ls -tr`. Sorting by name stops working
the moment the counter wraps, because `chunk00.opus` is then the newest file. The script takes enough chunks to cover N minutes plus one on each side,
joins them with the concat demuxer, and `-sseof -N*60` keeps only the last N minutes of
the joined file. Then whisper.cpp transcribes it with the large-v3-turbo model and the
Silero voice-activity model, which skips the silence. Without voice detection, whisper
tends to invent text for long quiet stretches, and an always-on recording is mostly
quiet stretches.

There are two ways to ask. `ear.sh 60 trip-planning` saves the audio and transcript under
a name. `ear.sh peek 2` transcribes the last two minutes, prints the text, and saves
nothing. Peek is for the question someone asked me thirty seconds ago. I don't want a
file for each of those.

## Asking in plain words

I don't type `ear.sh peek 2`. I'd forget it exists. I talk to Claude Code in voice mode
and say "what did he just ask me, can you look that up?" Claude runs peek, reads the
transcript, finds the question, and answers on screen with the answer in the first line.

My spoken request ends up in the recording too, right after the question it refers to,
so the transcript marks its own spot.

The transcript has no speaker labels. Whisper writes the words and nothing about who
said them, so "what did he just ask" works only when the content makes the question
obvious. Naming the topic ("his question about the flights") fixes most cases.

Whisper also picks one language from the first 30 seconds of the clip. In a conversation
that switches languages, the other language can come out garbled.

## A menu-bar icon, and the orange dot

The Swift app puts an ear next to the clock: filled when recording, faded when off, and
a waveform while whisper runs. The menu has the status line from `ear.sh status`, "Grab
last 5 / 15 / 30 / 60 min", on and off, and a link to the folder. It's an
`NSStatusItem`, a 10-second timer that checks whether the PID in the file is alive with
`kill(pid, 0)`, and `Process` calls to the same shell script.

It needs to be a real `.app` bundle, built with `swiftc` and signed ad hoc, with an
`Info.plist` that has `NSMicrophoneUsageDescription`. macOS charges microphone access to
the app that started the process, so ffmpeg launched from my terminal uses the
terminal's permission, and ffmpeg launched from the menu-bar app needs the app to have
its own. I ran `say "checking the ear app microphone"` with the app-started recorder
running, and the chunk peaked at -6.1 dB, so it was picking up sound.

When I saw the orange microphone dot sitting there all day, my first idea was to swap it
for something nicer. You can't. Control Center draws it, System Integrity Protection
protects it, and the only route is turning SIP off. I left it alone, and I'm glad. It's
the one signal that tells the person next to me the microphone is on, and nothing I write
can turn it off. My ear sits right next to it.

## What it costs to run

I measured on an M3 Max, with the recorder running for 109 seconds.

| What | Measured |
|---|---|
| CPU | 6.07 s over 109 s, about 5.6% of one core (16 cores in the machine) |
| Memory | 29 MB resident |
| Disk | 165,153 bytes in 109 s, about 5.4 MB an hour, so the full buffer is around 16 MB |
| Transcribing | a 38-second clip took 1.45 s and peaked at 2.0 GB resident |

The disk rate is below the 7.2 MB an hour that 16 kbps works out to. libopus runs
variable bitrate by default, and my guess is that a quiet room costs less. The
large-v3-turbo model file is 1.6 GB, and it only loads when I ask for a transcript.

Recording costs no tokens. Each peek costs roughly 200 tokens per minute of speech for
Claude to read.

## What I haven't tested yet

The longest grab so far is two minutes, inside a single chunk. Joining chunks across the
five-minute boundaries, and the first overwrite after three hours, are the next things to
check, on the first long grab. When the laptop sleeps, the recording has a gap, and the
script will join the audio on either side of it as if no time passed. I also haven't
checked whether the recorder survives me quitting the terminal that started it. If it
dies, the menu-bar icon fades and I turn it back on.
