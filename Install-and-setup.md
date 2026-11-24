You need an Android TV or Google TV (Android 8.0 or newer) and, only for the install, a computer on the same network
with [adb](https://developer.android.com/tools/releases/platform-tools).

## 1. Install the app

1. On the TV, open **Settings → System → About** and press OK seven times on **Android TV OS build** to unlock the
   developer options. Then turn on **Developer options → Network debugging** (on some TVs it is called USB debugging
   or ADB debugging). If you set up the TV with Free My TV or a similar tool, this is already on.
2. Download `CouchCurfew.apk` from the [latest release](https://github.com/juanra/couch-curfew/releases/latest).
3. From the computer:
   ```sh
   adb connect <tv-ip>:5555
   adb install -r CouchCurfew.apk
   ```
   The TV asks to allow the computer the first time: accept.

Updating is the same `adb install -r` with the new APK. Limits, PIN and history are kept.

## 2. Create the parent PIN

Open **Couch Curfew** from the TV's apps. It opens on the dashboard, which is empty the first day.

Pick the gear at the top right (**Limits and settings**). The first time, it asks you to create a PIN of 4 to 8 digits
and to type it again. Type it with the remote on the keypad and pick **OK**.

![Creating the parent PIN on the on-screen keypad](images/pin-create.png)

From then on, the gear asks for that PIN. After five wrong tries it makes you wait a minute, and longer each time.

## 3. Run Setup

The first row of the settings says **Setup needed**. Press OK on it. The TV shows a dialog asking to allow USB
debugging for Couch Curfew: check **Always allow** and accept. The row moves to the bottom of the list as
**Setup: ready**; press it again whenever you need to repeat the setup.

Setup is what lets the app pause other apps and see which app is in front. Until it is done nothing is recorded and no
limit works. On TCL and other TVs that kill background apps, it also lets Couch Curfew start by itself after a reboot.

## 4. Choose the rules

All of this lives on one screen:

![The settings: kids mode, schedule, daily guideline, mornings and the apps](images/settings.png)

- **Kids mode** and **Schedule**: see [Kids mode and the schedule](Kids-mode-and-the-schedule).
- **Daily guideline**: pick the youngest child's age to color the dashboard. See [The dashboard](Dashboard).
- **Mornings**: optional. See [Mornings](Mornings).
- **Apps on this TV**: a limit for each app. See [App limits](App-limits).
- **Change PIN** and **Setup** are at the bottom of the list.

A quick start that works for most homes: give YouTube and the streaming apps a limit, then turn **Kids mode** on.
