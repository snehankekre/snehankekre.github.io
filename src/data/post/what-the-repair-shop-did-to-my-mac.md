---
title: The repair shop asked for an admin account on my Mac, so I checked what they did with it
publishDate: 2026-12-12
excerpt: "A shop in Bali replaced my MacBook Pro's cracked screen and asked me to create an administrator account for diagnostics. I wrote a check that runs at the counter in 34 seconds. The account had been used for a diagnostics app and a display firmware flasher, and nothing in my account had been touched. The scripts are at github.com/snehankekre/repair-audit."
image: '~/assets/images/og-what-the-repair-shop-did-to-my-mac.png'
draft: false
---

On the night of 9 December the screen on my MacBook Pro cracked. It is a 16-inch M3 Max,
model A2991, and it is the laptop I work on, so I needed it back within a day or two. I
messaged a repair shop near me in Kerobokan, Yoda Service, at 23:41. In the morning they
replied that they had an original panel in stock. The bill came to IDR 13,950,000 for the
display alone. They are not an Apple-authorised shop.

![The MacBook Pro on the shop's bench before the repair. The display is cracked on the right-hand side and vertical lines of colour run down the panel.](/posts/what-the-repair-shop-did-to-my-mac/cracked.jpg)

At the counter they asked me to create a second account on the Mac, with administrator
rights, "for diagnostics and display calibration". I made one called `test` and handed the
laptop over at about 10:30.

I found that request suspicious. An admin account can install software
that starts at boot, read every other account's files with `sudo`, and turn on remote
access. Display calibration on a replacement panel needs Apple's tools, which third-party
shops do not have, so "calibration" was the part of the explanation I believed least. I
wanted to know what the account had been used for before I paid, while I was still standing
at the counter and could still ask.

## Why the check does not read the log

Most of what I wanted is in the unified log: logins, `sudo` commands, privacy permission
grants, disks mounted. The way to read it is `log show`, and how long that takes depends on the
predicate. I timed both kinds over the 25 hours the shop had the Mac:

| Query | Time | Lines |
|---|---|---|
| `log show --predicate 'process == "sudo"'` | 2.5&nbsp;s | 5 |
| the same query against a `log collect` archive | 1.3&nbsp;s | 5 |
| one broad sweep with `--info`: loginwindow, sudo, sshd, TCC, diskarbitrationd, installd, sharingd, kernel, and `eventMessage CONTAINS "LaunchServices: Launching"` | 214&nbsp;s | 959,973 |

The narrow query is fast because I already knew to ask about `sudo`. At the counter I did not
know what to ask, and the broad sweep that answers "what happened?" takes three and a half
minutes.

So the check I ran at pickup never parses the log. Every check reads a small file or a SQLite
database directly, and all of them run in parallel: the account records, `last`, the shop
account's shell and Safari history, the quarantine database that records every download, the
installer receipts, the launch agent and daemon folders, `profiles`, and file timestamps in my
home folder. Several of those databases are Core Data stores, which count seconds from
1 January 2001, so every query adds 978307200 to get Unix time:

```sh
sqlite3 -readonly /Users/test/Library/Safari/History.db \
  "select datetime(visit_time+978307200,'unixepoch','localtime'), url
   from history_visits v join history_items i on i.id = v.history_item"
```

In its first second the script also starts

```sh
log collect --start "2026-12-10 09:00:00" --output system_logs.logarchive
```

in the background. That copies the raw log into the output folder without parsing it, 792 MB on
the day, so the narrow questions can be asked of the archive afterwards, even once macOS has
rotated the original.

The check finished in 34 seconds.

## What the account had done

The account had existed since the morning and had been logged in from 17:53 on the 10th
until I logged in at the counter the next day. It was an admin, as asked.

![Terminal output. dscl lists two accounts, snehan with UID 501 and test with UID 502. The admin group contains root, snehan and test. last shows test logged in on the console from Thu 10 Dec 17:53 until 10:26 the next morning, after a reboot at 17:53 and a shutdown at 17:44.](/posts/what-the-repair-shop-did-to-my-mac/term-accounts.png)

Its home folder held the files macOS creates for any new account. Its shell history was eleven lines long, and it answered the
question better than anything else in the output.

![Terminal output of the test account's zsh history. A script at /Volumes/CMMV/TCON_Flasher/tcon_flasher_av.sh is run several times with --fuse and then --fuse --vendor LG, a binary tcon_av is run with query and diag, and ioreg is queried twice for the display's Panel_ID.](/posts/what-the-repair-shop-did-to-my-mac/term-shell.png)

`tcon_flasher_av.sh --fuse --vendor LG`, run from a USB volume called `CMMV`, followed by two
`ioreg` queries for `Panel_ID`. TCON is the timing controller on the display panel. As far as
I can tell from the names, they were programming the controller on the replacement LG panel
so the Mac would accept it, and then checking which panel ID the Mac reported. That is display
work, and it needs a shell on the machine. It also explains "calibration" better than
calibration does.

Did the flasher get root? The log archive answered that afterwards in about a second. The
`test` account invoked `sudo` five times between 17:00 and 17:11, and every line looks like this:

```
sudo[1178]: test : a password is required ; TTY=ttys000 ; PWD=/Users/test ; USER=root ; COMMAND=/usr/bin/true
```

That is a non-interactive check for passwordless sudo, the kind a script runs before deciding how
to proceed, and it failed each time. No other `sudo` command appears in the window, so whatever
the flasher did, it did as an ordinary user. The disk mounts tell the rest: an external volume
appeared at 10:49, three minutes after the internal volumes settled, which fits a USB stick
carrying `/Volumes/CMMV`.

One thing in the account record did not add up at first. Its file under
`/var/db/dslocal/nodes/Default/users/` was born at 17:33, but the account's home folder had
existed since 10:40, minutes after I handed the Mac over. The record file must have been
rewritten that afternoon, so its birth time was the last write and not the account's creation.
The released script reads the `creationTime` field in `accountPolicyData` instead, and falls back
to the home folder's birth time.

The other thing the account had done was install software. One launch daemon was new since
drop-off.

![Terminal output. find lists one new file, /Library/LaunchDaemons/com.yodaservice.checkmymacpro.fanhelper.plist, created 10 Dec at 10:55 and owned by root. codesign on the matching privileged helper shows the identifier com.yodaservice.checkmymacpro.fanhelper, a signing timestamp of 25 Nov 2026 and TeamIdentifier SJY8K8N9FS. profiles reports no configuration profiles installed, and Remote Login is off.](/posts/what-the-repair-shop-did-to-my-mac/term-helper.png)

`com.yodaservice.checkmymacpro.fanhelper` is a privileged helper for CheckMyMac Pro, a
diagnostics app, signed with the shop's developer ID and installed at 10:55. Eight minutes
later, at 11:03, the shop produced its before-service report, and the report runs two-minute
CPU and GPU stress tests at maximum fan speed. A helper that drives the fans needs root, and
installing a helper needs an admin account. That was the "diagnostics".

There were no configuration profiles, so no MDM. Remote Login was off and screen sharing was
not loaded. `/etc/hosts` and `/etc/sudoers` were unchanged. And in my account, nothing:
none of the files under `.ssh`, my Keychains, Documents, Desktop or my browser profiles had
been changed or read between drop-off and pickup. The most recent read time on any of them
was 09:46 on the 10th, which was me, pushing my work to GitHub before I left home.

## The shop's reports

The shop sends two PDF reports from the CheckMyMac app, one before the repair and one after.
I read them the morning of pickup, and they gave me two questions the invoice did not answer.

<img src="/posts/what-the-repair-shop-did-to-my-mac/report-before.png" alt="CheckMyMac before-service report for order C3954, 10 Dec 11:03, serial number blacked out. 32 OK and 2 defects: the display is marked cracked and the left speaker is marked Crackling. The SD card reader shows a 3.97 GB MS-DOS FAT32 card. Battery at 391 cycles, Normal, 92% capacity." style="display:block;margin:0 auto;width:480px;max-width:100%" />

The left speaker was "Crackling" before the repair and "OK" after, but the invoice listed only
the LCD. And at 11:03 there had been a 3.97 GB FAT32 card in my SD slot, which was empty when
I got the Mac back.

I asked both on WhatsApp while I was standing at the counter. The speaker "was producing
slightly distorted sound due to dirt buildup", and they had cleaned it. Their photos from the
bench show what that looked like.

![Close-up of the MacBook Pro's left speaker inside the open chassis, with dust and grey fluff caught around the edge of the speaker grille.](/posts/what-the-repair-shop-did-to-my-mac/speaker.jpg)

The SD card was their card reader tester, and they sent two photos of it.

## Hardware

The last question was whether the parts that came back were the parts that went in. I
compared the serial, model, chip, memory, SSD model and Bluetooth chip against the values
the machine had reported before the repair, and they all matched. The battery is the useful
one: it had 391 cycles and 92% capacity before and 391 cycles and 92% after. A new battery
starts near zero.

![The MacBook Pro open on the shop's bench with the bottom case removed, showing the fans, logic board and battery cells.](/posts/what-the-repair-shop-did-to-my-mac/opened.jpg)

## How it ended

The account had been used for the two things a display repair needs: flashing the new
panel's controller and running a diagnostics app with a fan helper. My files were untouched.
I paid, and afterwards removed the helper and the `test` account.

![The MacBook Pro after the repair, open on the shop's bench with the new display showing the desktop.](/posts/what-the-repair-shop-did-to-my-mac/after.jpg)

What I would do differently is take a baseline before drop-off instead of relying on the
shop's before-report for the hardware values. That is now the first of the three scripts.

## The scripts

[github.com/snehankekre/repair-audit](https://github.com/snehankekre/repair-audit) has three
shell scripts with no dependencies beyond macOS:

- `baseline.sh` records the hardware fingerprint and the lists of accounts, launch daemons,
  helpers and profiles the morning you drop the Mac off.
- `check.sh --since "<drop-off time>"` is the counter check. It compares against the baseline,
  writes one file per check with the exact command on its first line, and prints a summary.
- `proof.sh` prints raw evidence, command by command, for when you need to show the staff.

Things it cannot do: a login or a file timestamp proves access and says nothing about copying.
APFS updates access times lazily, so read times are a floor. The unified log keeps most
entries for days, so the check has to run at pickup. And a shop with root that wanted to hide
its tracks could.

The repo also has `known-tools.tsv`, a list of the helpers and daemons repair shops install.
It has one line so far, CheckMyMac's fan helper. When check.sh finds something new in the
launch daemon folders it prints `KNOWN` with a description and a removal command if the
identifier is on the list, and `LOOK` if it is not. Every line someone adds turns somebody
else's `LOOK` into a `KNOWN`.
