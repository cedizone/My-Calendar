# My Calendar

**A simple month calendar**

## What it is

An early Android prototype, written in Kotlin, that shows a scrolling month calendar with a marker on days that have events.

## The problem it solves

A list of dates is hard to read. A month view shows at a glance which days are busy and which are free.

## How it works

1. The calendar loads the six months before and after today.
2. For each day, the app fills in the number and shows a marker if there is an event.
3. Days from other months are gray, so that the current month stands out.
4. The events are sample data for now: every fifth day has one.

## What you need

- **Language:** Kotlin
- **Tools:** Android Studio with Android SDK 33
- **Library:** the open source Calendar library by Kizito Nwose
- **Phone:** Android 7.0 or newer, or an emulator

## Build it yourself

1. Clone the repository and open it in Android Studio.
2. Use one version of the calendar library. The code was written for version 1, and the build file asks for version 2.
3. Replace the sample rule in `hasEventOnDate` with a real list of events.
4. Store the events on the phone with Room.
5. Add a screen that opens when a day is tapped.

## Current status

An unfinished class prototype. The library versions need to be matched before it builds.

---

More of my work: [ebenezermensah.com](https://ebenezermensah.com/projects/)
