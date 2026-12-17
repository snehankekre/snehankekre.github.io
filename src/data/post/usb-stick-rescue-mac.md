---
title: Copying a USB stick that froze after 450 MB
publishDate: 2026-12-17
excerpt: "A USB stick froze after about 450 MB every time I copied from it, with Finder, cp and dd. GNU ddrescue, capped at 4 MB/s and run from a loop that resumes after each replug, copied 7.19 GB in about 35 minutes, and that held every file. macOS had called the stick unreadable because it was exFAT behind a FAT32 partition label, and the .mp4 files on it were HEVC in an MPEG program stream."
draft: false
image: '~/assets/images/og-usb-stick-rescue-mac.png'
---

I had to get video off an 8 GB USB stick that a CCTV recorder had exported to. I plugged
it into my MacBook through an adapter, and macOS said the disk was not readable. Once I got
past that, every copy froze after a few hundred megabytes.

This post covers what failed, the shell script that worked, and how I got the files out of
the disk image afterwards. Tools: GNU ddrescue 1.30 and ffmpeg 9.1 from Homebrew, on
macOS 15.7.

## Why macOS said the stick was not readable

A disk starts with a partition table, a small list of the partitions on it. Each entry has
a type code that says which file system to expect. This stick's table said FAT32.

```
$ diskutil list external
/dev/disk4 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *8.1 GB     disk4
   1:                 DOS_FAT_32                         8.1 GB     disk4s1
```

macOS believed the label. A read-only mount failed. The read-only check ran the FAT checker,
`fsck_msdos`, and it gave up.

```
$ diskutil mount readOnly disk4s1
Volume on disk4s1 failed to mount
$ diskutil verifyVolume disk4s1
Performing fsck_msdos -n /dev/rdisk4s1
** /dev/rdisk4s1
Invalid sector size: 0
File system check exit code is 201
```

The first bytes of the partition show the real file system.

```
00000000: eb76 9045 5846 4154 2020 2000 0000 0000  .v.EXFAT   .....
```

That is an exFAT boot sector. exFAT keeps the space where FAT stores its settings, but it
fills that space with zeros. FAT keeps the sector size in bytes 11 and 12, so `fsck_msdos`
read a sector size of 0 and stopped.

A read-only exFAT mount worked.

```sh
sudo mkdir -p /Volumes/stick
sudo mount -t exfat -o rdonly /dev/disk4s1 /Volumes/stick
```

If macOS offers to Initialize a disk like this, click Ignore. Initialize erases it.

## Every copy froze

Before I knew it was exFAT, I tried a raw copy with dd. A raw copy reads the partition byte
by byte and ignores the file system.

```sh
sudo dd if=/dev/rdisk4s1 of=~/rescue/flashdrive.img bs=1m status=progress
```

The last line dd printed was `460324864 bytes (460 MB, 439 MiB) transferred 19.043s, 24 MB/s`.
Then nothing. The image file stayed at 471,859,200 bytes.

With the exFAT mount, Finder started copying the 25 files, 7.13 GB in total. It hung partway
through a 452 MB file. I cancelled it and tried `cp` on one file at a time. That run failed
on every file with the same error.

```
cp: .../file.mp4: fcopyfile failed: Device not configured
```

The stick had dropped off the USB bus. `diskutil list external` no longer showed it, though
`/Volumes/stick` still looked mounted. I replugged it and ran `cp` again. It copied 467 MB of
a 929 MB file and then stalled at 0 MB/s. `ps` showed the process in state `U`, which the
macOS man page calls "uninterruptible wait". Ctrl-C does nothing to a process in that state.

dd and cp both stopped after about 450 to 470 MB of reading at full speed. My guess is heat,
or a cheap controller that can't keep up a long read. I didn't test which.

## ddrescue and the map file

GNU ddrescue copies a failing disk into an image file, like dd. It also writes a map file.
The map file is a small text file that lists which byte ranges have been copied and which
have not. If the copy stops for any reason, you run the same command again, and ddrescue
reads only the ranges that are still missing.

```sh
brew install ddrescue
sudo ddrescue -n --max-read-rate=4M /dev/rdisk4s1 stick.img stick.map
```

`-n` skips the scraping phase, where ddrescue goes back over bad areas one sector at a time.
`--max-read-rate=4M` caps reads at 4 MB/s, about a sixth of the speed dd ran at before it
froze. `/dev/rdisk4s1` is the raw device. The `r` makes reads go straight to the stick
without passing through the macOS disk cache.

## The script

The stick could freeze or drop off at any time, so I wrapped ddrescue in a loop. It does
four things.

1. It waits for an 8.1 GB external FAT or exFAT disk, checking every 3 seconds.
2. It runs ddrescue in the background with the rate cap and the map file.
3. Every 2 minutes it reads the map with `ddrescuelog` and prints how much has been copied.
   If that number hasn't changed, it prints NO PROGRESS, which means unplug and replug.
4. When ddrescue exits with an error, it waits for the stick to disappear, then goes back
   to step 1. Because of the map file, the next run reads only what is still missing.

My paths are replaced below, and the progress loop is split over several lines.

```bash
#!/bin/bash
# Waits for the stick, images it with ddrescue at a capped read rate,
# and resumes from the map file after every replug until the copy is done.
# Run the whole script as root: sudo nohup bash stick_rescue.sh > rescue.out 2>&1 &
DIR=/Users/you/rescue
IMG="$DIR/stick.img"; MAP="$DIR/stick.map"; LOG="$DIR/ddrescue.log"; RC="$DIR/ddrescue.rc"
DDR=/opt/homebrew/bin/ddrescue; DDRLOG=/opt/homebrew/bin/ddrescuelog

while true; do
  # "8.1 GB" is how diskutil lists this stick. Change it for yours.
  DEV=$(diskutil list external 2>/dev/null | awk '/DOS_FAT_32|Windows_FAT_32|ExFAT/ && /8\.1 GB/ {print $NF; exit}')
  if [ -z "$DEV" ]; then sleep 3; continue; fi
  echo "$(date +%H:%M:%S) stick found as $DEV, imaging"
  diskutil unmount force /dev/$DEV >/dev/null 2>&1

  ( $DDR -n --max-read-rate=4M /dev/r$DEV "$IMG" "$MAP" > "$LOG" 2>&1; echo $? > "$RC" ) &
  pid=$!; last=""
  while kill -0 $pid 2>/dev/null; do
    sleep 120
    cur=$($DDRLOG -t "$MAP" 2>/dev/null | awk '/rescued/{print $2,$3; exit}')
    if [ "$cur" = "$last" ]; then
      echo "$(date +%H:%M:%S) NO PROGRESS for 2 min at $cur: stick may be frozen, unplug and replug"
    else
      echo "$(date +%H:%M:%S) rescued $cur"
    fi
    last=$cur
  done

  rc=$(cat "$RC")
  chown "$SUDO_USER" "$IMG" "$MAP" 2>/dev/null
  pct=$($DDRLOG -t "$MAP" 2>/dev/null | awk '/rescued/ {print; exit}')
  echo "$(date +%H:%M:%S) ddrescue exited $rc; $pct"
  if [ $rc -eq 0 ] && $DDRLOG -D "$MAP" >/dev/null 2>&1; then echo "DONE all rescued"; exit 0; fi
  if [ $rc -eq 0 ]; then echo "PASS DONE (some unreadable areas left)"; exit 0; fi
  echo "stick dropped or froze: unplug and replug it"
  while diskutil list external 2>/dev/null | grep -q '8\.1 GB'; do sleep 3; done
done
```

## The numbers

The script found the stick at 11:20:25 and printed a line every 2 minutes.

| Time     | Rescued  |
|----------|----------|
| 11:22:25 | 334 MB   |
| 11:24:25 | 781 MB   |
| 11:26:25 | 1006 MB  |
| 11:28:25 | 1185 MB  |
| 11:30:25 | 1622 MB  |
| 11:32:25 | 2070 MB  |
| 11:34:25 | 2517 MB  |
| 11:36:25 | 2964 MB  |
| 11:38:25 | 3408 MB  |
| 11:40:25 | 3854 MB  |
| 11:41:51 | 4246 MB, stopped and restarted |
| 11:43:58 | 4687 MB  |
| 11:45:58 | 5130 MB  |
| 11:47:58 | 5566 MB  |
| 11:49:58 | 6009 MB  |
| 11:51:58 | 6453 MB  |
| 11:53:58 | 6896 MB  |
| 11:55:58 | 7118 MB  |

The first 2 minutes copied 334 MB, about 2.8 MB/s. Most steps added about 440 MB, or
3.7 MB/s, close to the cap. One step, 11:26 to 11:28, added only 179 MB, about 1.5 MB/s,
and then the speed came back. The copy passed the 450 MB point in its first 4 minutes and
never froze there.

At 4246 MB I stopped ddrescue on purpose. I wanted the script running under `nohup`, so it
would keep going if the terminal that started it closed. The restarted script found the
stick at 11:41:58, and ddrescue carried on from 4246 MB using the map file. The second run's
status screen reported an average of 3683 kB/s over 13 minutes 19 seconds, with 0 read
errors and 0 bad areas.

## How the run ended

At 11:57:58 the script printed NO PROGRESS at 7118 MB. ddrescue's status screen said
7189 MB and "time since last successful read: 0s", so at first I treated it as a false
alarm. The map file runs behind the real position, because ddrescue saves it less often
than it reads.

Two minutes later the script printed NO PROGRESS again. This time I checked the size of the
image file. It had stopped at 7,190,216,704 bytes. The status screen's run time was stuck at
13m 19s. The screen had stopped updating because ddrescue was stuck in a read. The
stick had frozen again, this time about 7.19 GB in.

The whole stick is 8,053,063,680 bytes, so ddrescue had about 89% of it. The 25 files added
up to 7.13 GB. I opened the partial image before replugging anything.

## Getting the files out of the image

The image is a copy of the partition, so it starts with the exFAT boot sector and has no
partition table. `hdiutil` can attach a raw file like that as a disk without mounting it. Then a read-only
exFAT mount opens it.

```sh
hdiutil attach -readonly -nomount -imagekey diskimage-class=CRawDiskImage stick.img
# prints /dev/disk5
sudo mkdir -p /Volumes/img
sudo mount -t exfat -o rdonly /dev/disk5 /Volumes/img
```

All 25 files were there at their full sizes. Full sizes don't prove the data is there,
though. Any range ddrescue never read is left as zeros in the image. A file that crossed
into an unread range would have blocks of zeros where the video should be. So I copied the
files out and counted the 1 MB blocks in each file that were all zeros. I skipped one file
that was a copy of another, which left 24.

```python
import os
for f in sorted(os.listdir('.')):
    fh = open(f, 'rb'); zero = n = 0
    while b := fh.read(1 << 20):
        n += 1
        if not b.strip(b'\0'): zero += 1
    print(f"{zero}/{n} zero blocks  {f}")
```

All 24 files had 0 zero blocks. The largest file had 1015 blocks. None of the file data sat in
the part of the stick that ddrescue never reached. I stopped ddrescue, detached the image and
ejected the stick. From the script finding the stick to having every file checked took about
40 minutes.

## The .mp4 files were not MP4

The files ended in `.mp4`, but they start with the bytes `IMKH`.

```
00000000: 494d 4b48 0201 0000 0200 0500 1071 0110  IMKH.........q..
```

IMKH is the header Hikvision recorders put at the start of their exports. After it comes an
MPEG program stream, the same container DVDs use, with HEVC video inside. ffprobe reads the
file as it is.

```
$ ffprobe -v error -show_entries stream=codec_name,width,height:format=format_name file.mp4
[STREAM]
codec_name=hevc
width=1920
height=1080
[/STREAM]
[STREAM]
codec_name=pcm_mulaw
[/STREAM]
[FORMAT]
format_name=mpeg
[/FORMAT]
```

The program stream is why the half-copied file still played. A normal MP4 keeps its index in one block,
often at the end of the file, and a cut-off MP4 may not open at all. A program stream has no
index. It is a run of small packets, so a player can start anywhere. The 467 MB that `cp`
got before the freeze opened in ffprobe, and ffmpeg decoded its first frame. When I cut the
last 30 MB off that partial file and decoded it, ffmpeg printed errors like `PPS id out of range: 0` and
`Could not find ref with POC 6`. HEVC needs some setup data and a full keyframe before it
can decode. A cut in the middle lands between keyframes, so ffmpeg skipped ahead until it
found the next one, then decoded normally.

## What I'd do first next time

- Image the stick first. Each Finder or cp attempt was another full-speed read that ended in
  a freeze, and after one of them the stick dropped off the USB bus. Start with ddrescue and a map
  file.
- Cap the read rate from the start. 4 MB/s took 35 minutes for 7.19 GB. dd at 24 MB/s
  froze at 450 MB.
- Give ddrescue the size of the device. On macOS it couldn't read the size of
  `/dev/rdisk4s1`. The map file lists the untried range as `0x7FFFFFFE536CFFFF` bytes.
  `ddrescuelog` shows that as 9223 PB. The status screen said "pct rescued: 0.00%" and
  "remaining time: n/a" for the whole run. `diskutil info` prints the partition size in
  bytes. Next time I'd pass that number with `--size`.
- Watch the image file's size too. At the end the map was about 70 MB behind ddrescue, and
  the status screen froze along with the stick. The image size was the only number that
  showed the stall correctly.
- Look inside a partial image before chasing 100%. The last 11% of this stick held none of
  the files, and I only found that out by mounting what I had.
