# CalendarPi

Turn a Raspberry Pi 5 and a spare display into a wall calendar. Tap a date to see the day's plans. Add dinner, then open it from the calendar to see the recipe and cook one step at a time.

**Get CalendarPi.zip from Releases** · [Built for Tuesday on YouTube](https://www.youtube.com/@BuiltForTuesday)

![The default calendar with an empty schedule](CalendarPi_First_Start.png)

## Set up your Pi

Use Raspberry Pi OS (64-bit) with the desktop, labwc, Chromium, Python 3 and nano. A keyboard helps during setup. Use an air mouse on a normal monitor or connect a compatible touchscreen and its touch data cable. Writing a new OS erases the card, so use a spare if your Pi already runs another project.

1. Choose **CalendarPi.zip** under **Assets** in the release. The automatic source archives contain the project page.
2. Extract the ZIP into Downloads on your Pi. Look for the lowercase folder `calendarpi`.
3. Open `calendarpi/START_HERE.md` for the illustrated build's commands, example settings and troubleshooting. Open Terminal and run these commands one line at a time as your normal user.

```bash
cd ~/Downloads/calendarpi
ls
bash install.sh
```

Check that you see `install.sh` in the file list before running it. Keep the edit code that appears in Terminal private. Follow the guide to customize the header, refresh interval and event colors. Then run `bash ~/calendarpi/start.sh`. See `KIOSK.md` for startup, backups and recovery.

## Try it at dinner

![The three starter dishes in the recipe box](CalendarPi_Recipes_Full.png)

A new calendar starts with an empty schedule and three recipes. Unlock editing and pick a day. In **Recipes**, open **Lemon Basil Pasta**, select **Plan meal**, choose a time and save. Tap dinner on the calendar to see ingredients and start cooking.

Two phones can use the same calendar over home Wi-Fi. If another screen already changed an event, load the latest version before applying your change. Lock editing when you finish.

## Keep your household private

This app stores data on your Pi. Anyone who can reach port 8765 can read the schedule and recipes. The edit code protects changes. Traffic uses unencrypted HTTP, so keep the Pi on a trusted private network. Never forward this port to the internet.

Share only the original download. Keep your installed files, edit code, backups, photos and network addresses private. Avoid posting screenshots with personal details.

## Release 1.0.0

The application and installer were checked in a Linux test environment. This release has not been tested on a physical Pi 5. Display, touch and air mouse behavior may vary.

The SHA-256 digest of CalendarPi.zip is `4334b9820da97688e524a5a8ce4c19cd653511086ef14f5a4142cb84f972e51b`.
