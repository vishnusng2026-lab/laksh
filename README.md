# Laksh

**Reminders that call you.** A reminder you can swipe away is not a reminder. Laksh rings at the time you set with a full-screen incoming-call screen, plays a voice note you recorded or reads the task aloud, then waits for you to mark it done or snooze five minutes. Miss the call and it rings again.

This is the web prototype: React, TypeScript, Vite and Tailwind. The Android build is [here](https://github.com/vishnusng2026-lab/laksh-android).

**Live demo:** https://vishnusng2026-lab.github.io/laksh/

![The call screen](docs/call-screen.png)

## Why a call

The notification shade is where intentions go to die. A ringing phone is the one interruption people still answer, so the reminder borrows the interface everyone already responds to: a call you can answer or decline.

## What it does

- Schedule a reminder for a time, with a caller name, so the screen reads like a person ringing you
- Record a voice note as the message, or let the phone read it aloud
- Full-screen call screen: answer, snooze five minutes, or mark it done
- Decline or miss it and it rings again
- Dark and light, everything stored in the browser

## Run it

```
npm install
npm run dev
```

Then open http://localhost:3000.

```
npm run build
```

## How it works

- `src/App.tsx`: the shell, the reminder list, and the one-second ticker that decides when a call is due
- `src/components/CallScreen.tsx`: the call screen itself
- `src/components/ScheduleForm.tsx`: creating a reminder, including the voice note
- `src/lib/reminders.ts`: storage and due-time maths, in `localStorage`
- `src/lib/ringtone.ts`: the ring, synthesised with the Web Audio API, so there are no audio files
- `src/lib/voiceStore.ts`: voice notes, kept on the device

## What the web version cannot do

A tab has to be open for a reminder to ring. Browsers will not let a page wake you from a closed tab, and no amount of scheduling changes that. It is the reason the Android build exists: that one sets a real system alarm with `setAlarmClock`, so it rings through Doze, battery savers and a reboot.

The call screen is drawn by the app, not the phone's dialer. Android does not let a normal app take over the real one.
