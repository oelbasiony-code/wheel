# Wheel: Omar's custom Fire TV home screen

A replacement launcher for a **Fire TV Stick 4K Plus** on a **Roku TV**: a dot-matrix app wheel
(left), clock / date / weather panel (right), animated brontosaurus, seasonal themes, idle mode.
Goal: it should feel like Omar's own JARVIS-style home screen, ads and Amazon bloat gone.

## Layout

- `wheel-launcher/` is the Android project (Java only, no Kotlin, no AndroidX).
  minSdk 22, targetSdk 34, AGP 8.7.3, Gradle 8.10.2.
- `.github/workflows/build.yml` builds on every push to `main` and publishes `wheel.apk`
  to the `latest` release: https://github.com/oelbasiony-code/wheel/releases/download/latest/wheel.apk
- `wheel-launcher/app/wheel.keystore` signs the app. Never change or remove it, or updates
  won't install over the existing app.

Key files (`wheel-launcher/app/src/main/java/com/omar/wheel/`):
- `Config.java`: everything personal (name, location, pinned apps and their dot icons,
  console HDMI inputs, train stop).
- `WheelView.java`: the wheel and the right panel; redraws once a second.
- `AmbientView.java`: transparent overlay at ~25 fps for everything animated (dino, weather
  icon, seasonal effects, the rotating info line, idle mode).
- `DotFont.java` (5x7 font), `Doodles.java` (dino, weather icons), `Season.java` (holidays).
- `Agenda.java`: Google Calendar via the private iCal link. The link is NOT in the repo (the
  repo is public). It's saved in the app's private storage (SharedPreferences), set with
  `./adb shell "am start -n com.omar.wheel/.MainActivity --es calendar_url 'LINK'"`
  (several links: separate with spaces). Fire OS 8 denies adb any access to
  /sdcard/Android/data/com.omar.wheel, so files there can't be used. Without a link the card
  says CAL NO LINK YET. The link is secret: Omar runs that command himself; never ask him for it.
- `TrainDoodle.java`: the dot-matrix commuter rail train along the bottom, with a smoke trail.
  Sound (res/raw/choo.wav, synthesized: a mellow sliding D6 steam whistle, "woo wooooo" as the train comes in and again as it leaves, distant; no chuffs (Omar's call)): first and last pass of the
  hour and test passes (Config.TRAIN_SOUND / TRAIN_SOUND_VOLUME).
- `News.java`: NYT headlines from the public RSS feed (no key) for the bottom ticker.
- `Words.java`: built-in word of the day (just the word, no definition).
- `Messages.java`: messages to the TV over ntfy.sh (no account). Wheel keeps a connection open
  to a private topic (random name, works like a password, NOT in the repo), set with
  `./adb shell "am start -n com.omar.wheel/.MainActivity --es message_topic 'TOPIC'"` and saved
  in SharedPreferences. The listener runs inside HomeWatcher so it works during shows.
  Anything posted to https://ntfy.sh/TOPIC shows up. It is NOT connected to iMessage or iPhone
  notifications directly (Apple blocks reading them); texts and mail are fed in as below.
- Email: BU Gmail and personal Gmail both FORWARD to ntfy's email address for the topic
  (ntfy-TOPIC@ntfy.sh, NOT in the repo): subject = title, body = message (shows as MAIL).
  ntfy drops the sender, so mail shows the subject, not who sent it (Omar's OK with that).
  `scripts/gmail-to-tv.gs` (Apps Script: "Sender: Subject" every minute) exists but is NOT set
  up; if it ever is, turn forwarding off or every email shows twice. Messages.tidy() keeps the
  first lines and drops the sign-off/signature. The iPhone Email trigger never fired, so email
  doesn't use the phone.
- Texts: iPhone Shortcuts Message automations (chosen senders, plus one with "contains a space"),
  Find Contacts by Sender → Get Name, POST to the topic with header Title = [Name]|[Sender] : [Message].
- `MessageOverlay.java`: the message icon (top-right, 10 s): chat bubble + teal dot = text, envelope + orange dot = mail,
  like a phone's notification icon. Over apps HomeWatcher shows it and catches ☰ while it shows
  (accessibility key filtering, only ☰ and Back-while-open): ☰ opens the whole message in the
  corner, ☰/Back closes it, closes itself after 30 s. No preview text beside the icon (Omar: no clutter). On Wheel, AmbientView draws the same icon (no ☰ hint): ☰ opens it big in
  the middle; ☰, Back or any button closes. Play/Pause opens the newest any time. Texts show on
  the card as MSG, emails as MAIL, for 10 minutes or until opened; then MSG says NO NEW MESSAGES and MAIL says NO NEW
  MAIL (both always on the card). Play/Pause still opens the newest for 2 hours. An email = anything with a body (phone texts send only a title).
  Do Not Disturb (tile in the all-apps list): no icon over shows; it shows when you're back on Wheel.
  An empty body arrives from ntfy as "triggered"; Wheel then shows just the title. The same text twice within 30 s shows once (two phone automations: chosen senders + "contains a space").
  Key filtering in HomeWatcher was flaky in an earlier try (Back leaked into apps); it's back
  for ☰ only, and Back only while the corner card is open.
- `Commands.java`: phone commands on the same topic, starting with "!" (never shown):
  !home (strip on, TV on to the Fire Stick via Roku PowerOn + InputHDMI4, WELCOME HOME briefing that stays until a button),
  !away (strip off; TV off only if it's just showing Wheel), !wake (any time: TV on, no boot,
  briefing even if already shown, GOOD ___ by the time), !ps5 / !xbox (TV on, input, strip color). Try one:
  `--es command home`. The same command twice within 30 s runs once (the phone sometimes doubles). Each is a one-action iPhone Shortcut/automation (Get Contents of URL, POST,
  body = the command).
- Inbox: hold ☰ on Wheel: a top row (MESSAGES, MAIL, CLEAR ALL) over the list; a dot after a tab's name = unread there. Each tab holds everything from the past 7 days, up to 200 (Messages.history; the list scrolls). In the list up/down move, up from the first reaches the top row; on the top row left/right move (landing on a tab opens it), down/OK goes into the list, CLEAR ALL (only left leaves it) empties both tabs. OK opens, hold OK deletes, Back or Home closes; unread items have a colored dot; the chosen row scrolls sideways
  when it's too long; opened messages shrink to fit all of it. No on-screen hints (Omar's call).
  Try it: `--ez inbox_demo true`.
- `Train.java`: MBTA v3 API (no key), Andover `place-WR-0228`, `CR-Haverhill`, direction 1 = to Boston.
- `Weather.java`: Open-Meteo (no key); MET Norway backup when it doesn't answer; last good reading saved and shown at start.
- `RokuTv.java`: PLAYSTATION / XBOX tiles switch the TV input over Roku ECP (port 8060).
  PS5 = InputHDMI1, Xbox = InputHDMI2. TV must have Control by mobile apps = Enabled.
  After a while off, the TV drops off Wi-Fi and ignores ECP; RokuTv.powerOn sends Wake-on-LAN
  (MACs learned from device-info, Config.ROKU_TV_MACS fallback) and retries PowerOn every second for ~40 s. From deep sleep the TV takes ~25 s to light up
  (Fast TV start is ON since Nov 16, so the TV should stay reachable and wake in seconds).
  With Fast TV start the TV puts the STICK to sleep too (CEC) when it turns off, so phone commands
  wake the stick first (Commands.wakeStick, a wake lock with ACQUIRE_CAUSES_WAKEUP).
- `HomeWatcher.java`: accessibility service + logcat watcher that sends the Home button to Wheel.
  Also knows when the TV turns on/off, for Govee and Startup: the stick does NOT sleep when the
  Roku TV turns off, so it polls the TV's power-mode over ECP every 2 s (RokuTv.screenOn).
  The startup sequence waits until the TV shows the Fire Stick (query/active-app =
  Config.FIRE_TV_APP_ID, tvinput.hdmi4) plus 1.2 s for the picture, so Omar actually sees it. When the TV turns off, Wheel goes black
  (Startup.tvOff) until the boot starts, so there's no glimpse of the wheel first.
- `Govee.java`: the H615C strip. LAN API first (finds the strip by multicast scan, or
  `--es govee_ip 'IP'`); Govee cloud key as fallback (`--es govee_key 'KEY'`, secret, not in
  repo). Lights on/off with the TV only when the tile LIGHTS FOLLOW TV (all-apps list) is ON; off by default; opening an app
  from Wheel turns it that app's own color (Govee.colorFor, by package or wheel name: Netflix red,
  YouTube pink, Peacock orange, Tubi and Pluto TV yellow, Hulu mint, Xbox pure green, Disney+ teal, Prime sky, PS deep blue,
  HBO violet, Apple TV cool white). QUIET LIGHTS (Config.QUIET_LIGHTS, built Dec 18, now OFF: Omar keeps the original colors, the hiss is faint enough): the strip's power supply
  hisses at any partial channel or dimming, so every color is snapped to a pure one at 100% (Govee.quiet): Netflix red,
  Peacock blue, YouTube and HBO magenta, Tubi yellow, Hulu and Xbox green, Disney+ and Prime cyan, PS blue, Apple TV
  white; the home light is white at 100% (Config.QUIET_HOME_RGB). Tested: red, green, blue alone are silent; white has a
  faint hiss (Omar OK with it); yellow and magenta hiss more. The strip runs green-heavy: yellow = FF9A00, orange = FF3C00. Cloud allows ~10 commands/min: every app color and home light is sent (not only changes: Omar may set the strip by hand in the Govee app, which Wheel cannot see), stale requests dropped; a refused command is logged ("govee control ... refused") and the cached device id is cleared, back on Wheel it goes to the home light: candlelight 2200K at 60%, candlelight 2000K at 35% from 9 pm to 5 am (Config.HOME_LIGHT_*, NIGHT_*); it shifts by itself at 9 pm while you sit on Wheel.
  Needs "LAN Control" on in the Govee Home app (on as of Dec 18; strip at 192.168.86.32). LAN is preferred even with a
  cloud key, and re-scanned every 10 min. Dec 18: the cloud key's account listed NO lights ("data":[]), so cloud-only
  control silently did nothing; LAN fixed it.
- `Startup.java`: boot sequence when the TV comes on (dots fly into WELCOME BACK, OMAR, hold,
  fly back out the way they came, black fades to the wheel; no news line, Omar's call) and the daily briefing (first TV-on at 5 am or later, once a day; greeting matches the panel: weather, first event, MSG = unread texts/emails since the TV last turned off, or the last 12 h if that's unknown (Messages.tvOff; read = popped up while the TV was on, or opened), labels WEATHER / MSG/MAIL / CAL ("1 MESSAGE, 1 MAIL" or NO NEW MAIL/MESSAGES) in the card's colors (no train); was: weather, first
  event, next train, typed out). The briefing stays until a button; any button skips. Try it: `--ez boot_demo true` (add
  `--ez briefing true`), or `--ez briefing_demo true`.

## Omar's setup (his Mac)

- adb is at `~/Desktop/platform-tools/adb` (run as `./adb` from that folder).
- Fire Stick IP: `192.168.86.52` (port 5555). Connect: `./adb connect 192.168.86.52`.
- Never `am force-stop com.omar.wheel`: Android then turns off the HomeWatcher accessibility service, so Home goes to
  the Fire TV home (fix: `settings put secure enabled_accessibility_services com.omar.wheel/com.omar.wheel.HomeWatcher`
  and `settings put secure accessibility_enabled 1`). To reopen Wheel use `am start` only.
- If adb says "No route to host" or "unauthorized": `./adb kill-server`, connect again,
  and accept the prompt on the TV.

## Ship a change (do the whole loop, Omar doesn't want manual steps)

1. Edit, commit, push to `main`.
2. Wait for the Actions run for that commit to finish successfully (`gh run watch`, or poll
   `https://api.github.com/repos/oelbasiony-code/wheel/actions/runs?per_page=1`).
   Downloading before it finishes gets the OLD apk.
3. `gh release download latest -R oelbasiony-code/wheel -p wheel.apk --clobber` (right after the
   run, the plain download URL can still hand out the PREVIOUS apk from a cache: on Dec 1 that
   installed the wrong build; check the size matches `gh release view latest --json assets`)
4. `./adb connect 192.168.86.52 && ./adb install -r wheel.apk`
5. Reopen Wheel: `./adb shell am start -n com.omar.wheel/.MainActivity`

Try-it-now hooks (for screenshots): add `--ez train_demo true` (a train pass) or
`--ez idle_demo true` (idle mode) to the `am start` line in step 5.

GitHub: `gh` is at `/opt/homebrew/bin/gh` and signed in (it also handles `git push`).

`install -r` keeps the Home takeover and permissions; the setup script never needs re-running
for an update. Take a screenshot to check work: `./adb exec-out screencap -p > screen.png`.

## Style rules

- Everything on screen is dots: DotFont text, sprite grids, no system fonts or widgets.
- Calm and restrained over busy. Animate only things that mean something.
- Colorblind-friendly contrast (Omar asked for it on the weather icons).
- Keep the stick fast: only `AmbientView` animates; `WheelView` redraws once a second.
- Comments in plain language, like the existing code.

## Done so far

Wheel + pinned apps (YouTube TV, Apple TV, Disney+, Netflix, Hulu, Prime Video, Peacock,
HBO Max, PlayStation, Xbox), Home button takeover, weather with animated icons and real moon
phase, idle mode, holidays (Halloween, Thanksgiving, Christmas, Ramadan, Eid, birthday Apr 30),
PS5/Xbox input switching, Google Calendar, MBTA trains, and a rotating info line above the
greeting, now a Smart Stack card (faint dotted rounded box, messages slide up, position dots
on the right, long text scrolls sideways). It rotates Calendar (tomorrow's first event when
today is empty) and WORD OF DAY (just the word). 10 minutes before a timed event the card
shows only "LAUNDRY IN 7 MIN" (pulsing), then "LAUNDRY NOW" for 5 minutes, with a rain warning when relevant. No train on the
card (Omar's call: the train animation covers it).
Commuter rail train: rolls along the bottom with "NEXT TRAIN TO BOSTON 4:58 AM" (small,
centered over it), every 5 minutes in the hour before the next train.
NYT headlines: one at a time on the card ("NYT", a different headline each time around),
refreshed every 15 minutes (News.java, fetched in `AmbientView`). Not a bottom ticker anymore
and not in idle mode (Omar's call). The bottom belongs to the train. Never put the train at
the top.

## Status (Nov 16)

All of Omar's picks are built and on the TV: messages (texts via iPhone Shortcut with contact
names; BU + personal Gmail forwarding to ntfy's email address), the envelope icon + MSG/MAIL
cards, a calm sleep screen (dino, time, date, weather only, centered block with left-aligned lines; no news or card), Govee (cloud API key; app colors at 100%, home light candlelight 2200K by day / 2000K dimmer
9 pm-5 am, LIGHTS FOLLOW TV tile, TV on/off from the Roku's power-mode), the startup
sequence, the daily briefing (first TV-on at 5 am or later), the calendar
countdown on the card, WORD OF DAY, centered idle mode (lines left-aligned), NYT on the card, phone commands
(!home / !away / !wake / !ps5 / !xbox, all tested), the inbox (hold ☰), the train's smoke and
whistle, no glimpse of the wheel when the TV turns on.

Ideas Omar liked but hasn't picked yet: departure warning ("LEAVE IN 8 MIN" + amber strip),
sleep timer for TV + strip, more phone quick actions through the topic ("movie mode"),
weekly recap in Sunday's briefing, MBTA delay alerts on the card, status screen (hold OK).
(Focus when gaming isn't needed: on the PS5/Xbox input the TV can't show the Fire Stick anyway.)

Not wanted: sunrise/sunset, prayer times, days-until countdowns, sports scores. (The
10-minute calendar countdown on the card IS wanted.) Reminders: later.
