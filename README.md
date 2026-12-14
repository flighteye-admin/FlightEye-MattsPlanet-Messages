# Messages for FlightEye – Matt's Planet Edition

Every FlightEye reads the file **motd.txt** in this repository when it starts up and then every 3 hours.

## Changing the messages: use the Google Sheet

Messages are written in the **FlightEye messages** Google Sheet (shared by Gene). Don't edit motd.txt here: the sheet
rewrites it whenever something changes, so edits made directly in this file are overwritten.

In the sheet, each row is one message:

| Column | What to put |
|---|---|
| **Show** | Tick to use the row. Untick to stop showing it (the row is kept for later). |
| **Message** | The text, up to 120 letters. Plain letters, numbers and punctuation: emoji and accented letters are left out because the screen fonts don't have them. |
| **From** / **Until** | Optional first and last day to show it. After the Until day it disappears by itself. |
| **Runs** | `all` (normal), or production run numbers such as `1` or `1,2` for one batch of devices only. |
| **Where** | *Start-up and weather line*, or *Start-up screen only*. |
| **Status** | Filled in for you: Showing today, Waiting, Finished, or a warning such as too long. |

Up to 12 rows can be filled in; the first **5** that are showing today appear on the devices.

Within about 10 minutes of a change the sheet publishes it here. Devices pick it up within 3 hours, or straight away
when they are restarted.

## Where messages appear

- In the yellow row on the start-up screen, one after another.
- In yellow at the start of each loop of the weather line along the bottom of the flights screen: the messages once,
  then the weather twice, then the messages again (only for *Start-up and weather line* messages, and only when the
  owner has the weather line switched on).

A device that is offline keeps showing the last messages it received.

## Good to know

- Leave the **update** folder alone: it is the backup copy of the FlightEye software that the devices' recovery app
  uses. The devices only install software that carries FlightEye's signature.
- The sheet saves to this repository with a GitHub key kept in the sheet's script settings (not in any cell). It can
  be cancelled at any time on GitHub (flighteye-admin > Settings > Developer settings > Fine-grained tokens) and a new
  one saved with the sheet's FlightEye menu > Save GitHub key.
- If the sheet is ever unavailable, motd.txt can still be edited here by hand, but the next change in the sheet will
  replace it. Each message is a block like this (lines starting with # are ignored):

```
message=Happy New Year from Matt's Planet!
from=2027-01-01
until=2027-01-07
runs=all
show=both
```

  `show=splash` means start-up screen only.
