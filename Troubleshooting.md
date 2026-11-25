## I forgot the PIN

From a computer on the same network:

```sh
adb connect <tv-ip>:5555
adb shell pm clear cc.nunez.couchcurfew
```

This erases the PIN and also the limits, the schedule and the history. Open the app, create a new PIN and run **Setup**
again.

## To change the PIN

Settings → **Parent and setup** → **Change PIN**. It asks for the new PIN twice.

## An app stays paused after uninstalling Couch Curfew

Turn kids mode off before uninstalling. If you already removed it, resume the app from a computer:

```sh
adb shell pm unsuspend <package>
```

For example `com.google.android.youtube.tv` for YouTube.

## The dashboard says "Usage is recorded once setup is done"

Open the gear and run **Setup**. If it fails, check that **Network debugging** is still on in the TV's developer
options, and accept the "Allow USB debugging" dialog with **Always allow** checked.

## Limits stopped working after the TV restarted

Some TVs (TCL among them) stop background apps. Run **Setup** again: it asks the TV to let Couch Curfew start by
itself. If the TV has its own list of apps allowed to start automatically, make sure Couch Curfew is on it.

## A limit didn't count

Check, in this order:

1. **Kids mode** was on at that time (the dashboard shows On or Off next to the name).
2. The app has a limit for that day of the week (weekends can be different).
3. That kind of limit is on: **App limits** and **Time frames** each have a switch in [Limits](Limits).
4. A [time frame](Time-frames) only counts on its days and between its hours.

## What Couch Curfew can't block

It is a speed bump for young kids, not a lock for a determined teenager. It can't stop:

- **HDMI devices** such as a console or a streaming stick. They don't go through the TV's apps.
- **A factory reset**, or turning off network debugging before kids mode is on.
- **The first seconds after the TV boots**, before the app's service starts.
- **A glimpse of Settings**: it is sent home as it opens, instead of being paused.

## Language

The app follows the TV's language: English, Spanish, Portuguese (Brazil), French, German, Italian, Russian, Chinese
(Simplified), Hindi, Arabic and Bengali. Corrections are welcome as
[pull requests](https://github.com/juanra/couch-curfew/pulls).

## Something else

Open an [issue](https://github.com/juanra/couch-curfew/issues) with the TV's model, its Android version and what you
see on screen.
