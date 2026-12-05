# Meghna AI - GitHub APK Ready

## What is new in 4.7: the assistant answers to its name every way
- **"Hey Meghna", "OK Meghna", "Okay Meghna", "Hi Meghna" and just "Meghna"** all wake it, with or without a command after them ("Meghna open YouTube", "ok Meghna what is the time"). Commas and full stops are ignored ("Hey, Meghna!").
- **Mis-heard or split names still work:** "megna", "meghana", "maghna", "meghnaa", "me gna", "hey ri ya" (for Riya) and similar. The bare name without "hey" is matched more strictly so ordinary sentences and other names ("Meghnadh", "hey maya") do not wake it.
- **Say the name first, the command next:** after a lone "Hey Meghna" the next sentence within 15 seconds is accepted without saying the name again (before, Wake mode ignored it).
- **Fixed:** the built-in spelling fixes ("mena", "maina" ...) were also turning words into your name when you had renamed the assistant (for example to Jarvis). They now apply only to the name Meghna.
- Works for any name you set in Settings (checked with Meghna, Riya and Jarvis: 46 wake-word checks pass). Microphone behaviour still needs a real phone, and Wake mode still works only while the app is open on screen.

## What is new in 4.6: bug check and fixes
Checked: the app code (no undefined names), the native Android files (no compile problems found by reading), the build script and the voice commands.
- **Fixed: "call <number>"** said "No contact found". It now dials the number directly (spoken digits are joined first: "call nine eight four eight ...").
- **Fixed: "whatsapp vinod kumar hello"** used only the first word of the name, so the message became "kumar hello". It now tries the longest name first (up to 3 words) and also accepts a typed or spoken number.
- **Fixed: "pay five hundred to rahul at oksbi"** was not understood. Spoken amounts and "name at upi" now work (known UPI handles only: okaxis, oksbi, okhdfcbank, okicici, ybl, ibl, axl, paytm, upi, sbi, hdfcbank, icici, apl).
- **Fixed: timers and reminders with spoken numbers** ("timer for five minutes", "remind me to ... at 5 30 pm") did not match.
- **Fixed: calculator** now understands "two hundred and fifty plus ten" and "three point five plus one point five".
- **Fixed: a silenced call showed twice** in Missed calls (once from the phone's call log, once as "(silenced)"). It is now shown once.
- Tested without a phone: 41 checks of the word-catching logic, the calculator, pay, timer, reminder and WhatsApp parsing pass, and the file builds as valid JSX. Microphone, calling and screening need a real phone.

## What is new in 4.5: catching the words correctly
- **Best of several hearings:** Android returns up to 5 possible hearings of every sentence. The app used to take only the first one. It now picks the most likely one: the one that really starts with "hey <name>" in Wake mode, that is a known command, that names a real contact (a closer name match scores more) or a real app.
- **Sounds-alike matching:** contact names and the wake name are matched by sound as well as spelling (Vinoth = Vinod, "rama krishna" = Ramakrishna, Sreenivas = Srinivas, "hey me gna" = "hey Meghna"). v/w, ph/f, c/k, t/d and doubled letters are treated as the same.
- **App names:** "open you tube", "open whatsup", "open insta gram", "open gallary" are repaired to YouTube, WhatsApp, Instagram, Gallery. Everyday words such as "open the door" are left alone.
- **Spoken numbers:** "call nine eight four eight zero one two three four five" and "98480 double five 3 2 1" become digits before dialling. Short number words like "one plus two" are not changed.
- **Fewer lost words:** listening restarts after 120 ms instead of 250 ms, so the first words of the next sentence are clipped less; it only slows down while nothing is heard. Dictation still uses the recogniser's first (best) hearing.
- Written without a phone: the 41 checks of the new logic pass in a test run and the file builds as valid JSX, but microphone behaviour on the phone is not tested. Android's recogniser, the Google app and the room noise still decide most of the accuracy.

## What is new in 4.4
- **Real 3D background (three.js):** flowing nebula shader, a 1,400-particle spiral galaxy, a glowing core (Sphere / Torus Knot / Icosahedron, chosen in Settings) with a breathing fresnel-rim surface, three gyroscope rings and twelve drifting gold and cyan crystals. The camera drifts with your finger or the phone's tilt. The scene reacts to the assistant: Idle = calm indigo, Listening = cyan and rose with big breathing, Thinking = violet and gold with fast spin, Speaking = emerald and sky with pulsing waves. It pauses when the app is hidden, is capped near 45 fps, honours "reduce motion", frees all memory on exit and falls back to an animated CSS aurora when WebGL is missing.
- **UI animations:** messages fade up, tabs slide in, shimmering title, mic ripple while listening, press feedback on every button.
- **New voice commands that need no internet:** "what time is it", "what is the date", "calculate 25 times 4", "15 percent of 800", "square root of 144", "twenty five plus ten", "take a note ...", "note down ...", "open youtube / whatsapp / instagram / spotify / maps ...", "go to tools / settings / phone", "go back".
- **Wake word:** "hey" must be said, the name may be mis-spelled or split ("hey megna", "hay meghana", "hey me gna"). Words that only look similar are rejected ("hey maya").
- **Crash guard:** an error inside a screen shows a Try again button instead of a black page.
- Fixed: "note down ..." saved the word "down" in the note.

1. Extract this ZIP and upload **all files and folders** (including the hidden `.github/workflows/build-apk.yml`) to the root of a GitHub repository (`main` or `master` branch).
2. Open **Actions -> Build Meghna AI All-15 APK** and download **`Meghna-AI-All15-APK`** (`app-debug.apk`) from **Artifacts**.
3. After installing, open Tools -> Reminders and tap **Allow Alerts** so reminders can notify you.

Voice: the mic, Wake switch and Dictate use Android's native speech recognizer (needs the Google app or another speech service, and the mic permission). Listening works only while the app is open on screen. Android may beep each time listening restarts.

Known limits: Module 15 toggles are display-only; call handling, Accessibility automation and background wake are not implemented.

Calling (Android only): open Settings -> Calling and tap **Grant call permissions**. This enables device-contact name matching, direct calling, caller announcements, Answer/Reject/End by button or voice, and missed-call history from the phone's call log. Call screening also needs **Enable screening role**.
