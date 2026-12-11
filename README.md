# Messages for FlightEye – Matt's Planet Edition

Every FlightEye checks the file **motd.txt** in this repository when it starts up and then every 3 hours. Any message in it appears:

- first in the yellow row on the start-up screen, and
- every few minutes in the scrolling weather line at the bottom of the flights screen (unless it says `show=splash`; the weather line only runs when weather is switched on).

## Changing the message (GitHub phone app)

1. Open this repository and tap **motd.txt**.
2. Tap the **pencil** (Edit).
3. Write your message (see below), then tap **Commit changes** (or the tick) and confirm.

Devices pick it up within about 3 hours, or straight away when they are restarted.

## Writing a message

```
message=Happy New Year from Matt's Planet!
from=2027-01-01
until=2027-01-07
runs=all
show=both
```

- **message=** the text. Up to about 120 characters. Use plain letters, numbers and punctuation: emoji and accented letters are left out because the screen fonts don't have them.
- **from=** (optional) the first day to show it, written year-month-day.
- **until=** (optional) the last day to show it. After that day it disappears by itself.
- **runs=** (optional) `all`, or the production run numbers it is for, such as `1` or `1,2`. Leave it out to send it to everyone.
- **show=** (optional) `both` shows it on the start-up screen and in the weather line (the default); `splash` shows it on the start-up screen only.

You can line up several messages: start each one with its own `message=` line. Up to 12 can be listed and the first **5** that are in date are shown, in turn: on the start-up screen one after another, and in the weather line the next one every few minutes. (Messages waiting for their `from=` date don't count towards the 5.)

Lines starting with `#` are notes and are ignored.

To stop showing messages, delete the message lines (or put `#` in front of them).

## Good to know

- Leave the **update** folder alone: it is the backup copy of the FlightEye software that the devices' recovery app uses.

- Changes go to every device straight away, so check the spelling before you commit.
- A device that is offline keeps showing the last messages it received.
