# M3 — Cloud: transcripts and summaries — Design Spec

**Date:** 2026-12-12
**Status:** Draft for the user's review. Nothing is built until it is approved. Choices marked *(my call)* were made
without asking; they are listed together in section 12.
**Parent spec:** `docs/superpowers/specs/2026-10-14-espeak32-voice-recorder-design.md` (sections 2, 6.2, 6.3, 8, 9, 10).
**Builds on:** the M2 phone app (`app/`; `docs/superpowers/specs/2026-10-15-m2-ble-sync-design.md`, section 6).

## 0. Brief

**Asked for (parent spec, section 8):** "M3 — Cloud: transcription and summary pipeline, recordings UI, settings,
offline queue." It is the parent's success criterion 3: the app produces a transcript and a summary of a note through
OpenRouter.

**Why:** a voice note is useful once it can be read. Today the app syncs notes and can play them or save a WAV, so
finding what a note says means listening to it. After M3, a note dictated on the device is on the phone as text, under
a title, a few seconds after the sync, with nothing to tap.

**What changed since the parent spec.** The parent says OpenRouter has no Whisper-style endpoint, so transcription has
to go through a chat model that accepts audio. That is no longer true: since May 2026 OpenRouter has
`POST /api/v1/audio/transcriptions`, which takes base64 audio in JSON and returns `{text, usage}` (checked in its
documentation on 2026-12-12). This design uses it and keeps the chat-model way as a second route (section 3).

**Assumed (not stated):**
- Notes are short (seconds to a few minutes), one speaker, mostly in French.
- One person, one phone, one device.
- The app stays a static page. There is no server of ours, and no account other than the OpenRouter key.
- Nothing here needs the board. The builder has no OpenRouter key, so everything is built and tested against a pretend
  OpenRouter; the live check is the user's (section 9).

## 1. Goals, non-goals, anti-goals

**Goals**
1. After a sync, each new note gets a transcript, a title and (when it is long enough) a summary, with no action from
   the user, as soon as the phone has a connection.
2. The notes screen becomes the place to read notes: a list with titles, and a screen per note with playback,
   summary, transcript, copy, share, save WAV, redo and delete.
3. A settings screen: API key, models, language, vocabulary, summary prompt, and a button that tests the connection.
4. Without a connection nothing is lost and nothing needs redoing by hand: work waits and resumes by itself.
5. A PC command, `espeak32 transcribe`, to try models on real notes (the parent's "OpenRouter audio smoke test").

**Non-goals (not in M3)**
- Work while the app is closed. Processing runs while the app is open, like sync (parent: foreground only in v1).
- Smaller uploads (Opus or MP3). Notes are sent as WAV: about 1.9 MB per minute of note.
- Speaker labels, timestamps, text appearing word by word, editing the text, search, tags, export to other apps beyond
  Copy and Share, cost totals, signing in to OpenRouter from the app (the key is pasted), a French interface (the
  interface stays in English, as now).
- Any change to the firmware, the BLE protocol or the file format.

**Anti-goals (these would make M3 a failure even if it works)**
- A note is lost, hidden or blocked because of the cloud step. Sync, playback and Save WAV must work with no key and
  no connection exactly as in M2.
- A transcript that silently lacks a piece. If one part of a long note failed, the note shows as unfinished.
- The API key leaving the phone for anywhere but OpenRouter: never in the repository, a log, an error message, a URL
  or shared text.
- Text that was not said: a summary that adds, or a "transcript" of silence (section 4.3).
- Use for consultations. The parent spec excludes clinical encounters, and the in-app warning stays.

## 2. What you see

Three screens, moved between with the phone's back button (hash routes) *(my call)*.

**Notes** (the M2 screen, with the list changed):

```
ESPeak32                                      Settings
[ Connect & sync ]  [x] Delete from device after sync
Synced 2 new note(s).
==============------

Notes
  Courses pour samedi
  12 Dec 08:14 · 0:42
  Pain, œufs, café. Passer à la pharmacie avant 19 h.
  ----------------------------------------------------
  11 Dec 19:02 · 2:10
  Transcribing…
  ----------------------------------------------------
  11 Dec 12:30 · 0:05
  Waiting for a connection
  ----------------------------------------------------
  unknown time · note 7 · 1:03
  Failed: OpenRouter rejected the key        [ Retry ]
```

A note without a title yet shows its date as its first line, and one whose summary has not arrived shows the start
of its transcript. With no key set, one line above the list says so and
links to Settings; the notes themselves show no error.

**One note** (tap a note):

```
< Notes
Courses pour samedi
12 Dec 2026 08:14 · 0:42
[> ------------------------------ 0:00 / 0:42 ]

Summary
Pain, œufs, café. Passer à la pharmacie avant 19 h.

Transcript
Alors pour samedi il faut que je prenne du pain, des œufs…

[ Copy ] [ Share ] [ Save WAV ]
[ Redo summary ] [ Redo all ] [ Delete ]
```

**Settings:** see 4.7.

## 3. Approaches

**How the transcript is made**

| | Way | For | Against |
|---|---|---|---|
| A | The transcription endpoint (`/audio/transcriptions`), then a text model for title and summary | Made for this: returns what was said and nothing else; takes a `language`; priced per second or per token of audio; many models to choose from | Whether a browser page may call this endpoint is not documented (section 10, risk 1) |
| B | A chat model that accepts audio (`input_audio` on `/chat/completions`), then a text model. This is the parent spec's plan and what `ecrivez` does with Gemini | Known to work with the user's key from Python; follows instructions (vocabulary, speakers) | It is a chat model: it can tidy, shorten or answer the note instead of transcribing it, and needs a prompt to hold it to the words |
| C | One call to an audio chat model that returns transcript, title and summary together | Half the requests | A failure loses everything; the summary cannot be redone without sending the audio again; it does not fit notes sent in parts |

**Chosen: A, with B built in as a second route behind the same function** *(my call)*. A is the better fit for
dictated notes. B is kept because the one thing that could stop A (the browser being refused) cannot be checked from a
build machine without a key, and with both in the app a setting settles it on the phone instead of a rebuild. C is
dropped.

**Not through OpenRouter at all** (Whisper on a computer of the user's own): the parent spec fixed OpenRouter for the
cloud step. Not built. The base address is a setting (4.7), so it is not ruled out later.

**Where the work runs:** in the open page *(my call)*. A service worker with background sync was considered and
dropped: the browser decides when it runs and for how long, an upload of several megabytes could be cut, and it
would be a second copy of the logic. A server is excluded by design.

**The queue:** read from the notes themselves *(my call)*. Each note records whether its transcript and its summary
are to do, done or failed; "the queue" is every note with something to do. The parent spec names a separate job store;
that would be a second list to keep in step with the first.

## 4. Design

### 4.1 Modules (`app/src/`)

- `audio/` (new): cut a decoded note into parts, find silence, wrap a part as WAV, base64. No network, no storage.
- `ai/` (new): the OpenRouter client (transcribe one part by either route, title-and-summary, key check, the mapping
  of failures in section 5) and the runner (4.5). The client takes `fetch` as a parameter so tests need no network.
- `store/db.ts`: database version 2 (4.2).
- `ui/`: the three screens. No framework and no new runtime dependency *(my call; the app has none today)*.
- `format/`, `ble/`: unchanged.

### 4.2 Storage

IndexedDB version 2 adds one store, `texts`, keyed like `notes`. The upgrade keeps every existing note. The audio
record in `notes` is never rewritten when text or state changes (it can be megabytes, and its strict write is what the
two-phase delete relies on).

A `texts` record holds, for the transcript and for the summary separately: a state (`todo`, `done`, `failed`), the
result (transcript text; title and summary text), the last error message, the model used, and for the transcript the
text of each part already finished. A note with no record is `todo` for both, so notes synced before M3 are
transcribed once a key is set. "Working" is not stored: an app closed in mid-request finds the note `todo` again.

Deleting a note on the phone removes its audio and text but leaves a small marker under the same key with the note's
size, so the next sync does not fetch it again from a device that still holds it (`syncOnce` skips a note it already
has at that size, and still deletes it from the device when "delete after sync" is on). Deleted notes are not listed.

Settings go in the existing `settings` store (4.7).

### 4.3 Preparing the audio

- Decode with the existing `decodeE32`. A note that decodes with a warning (not finalized, truncated) is still sent;
  the warning is shown on the note's screen.
- **No speech, no request.** A note shorter than 1 s, or whose loudest 100 ms stays under a fixed level, is marked
  "No speech" without calling OpenRouter (stored as a finished, empty transcript with that reason), with a
  "Transcribe anyway" button *(my call)*. Whisper-type models invent
  sentences on silence, and a pocket button gets pressed by accident. Starting level: RMS 600 (from
  `docs/measurements.md`: ambient 208 to 391, close speech 1301); it is a constant the builder may tune.
- **Parts.** A note of up to 3 minutes is one request. A longer one is cut into parts of at most 3 minutes, each cut
  placed at the quietest 0.3 s within the last 15 s before the limit, so that words are not cut *(my call; OpenRouter
  gives the provider 60 s per request and caps uploads at 25 MB)*.
- Each part is sent as 16 kHz mono 16-bit WAV, base64 (about 7.7 MB of text for 3 minutes).

### 4.4 Talking to OpenRouter

Base address `https://openrouter.ai/api/v1`; header `Authorization: Bearer <key>`; JSON bodies; each request is
abandoned after 90 s. Both calls carry `provider: {"data_collection": "deny"}` while the privacy setting is on.

**Transcript, route "transcriptions" (default).** `POST /audio/transcriptions` with
`{model, input_audio: {data, format: "wav"}, language, temperature: 0}` and, when a vocabulary is set, `prompt` and
`keyterms` (OpenRouter passes whichever the provider supports). The answer's `text` is the part's transcript.

**Transcript, route "chat".** `POST /chat/completions` with one user message made of a fixed instruction and the
audio as an `input_audio` part (`format: "wav"`), `temperature: 0`. The instruction: transcribe word for word in the
recording's own language (naming the language setting when there is one), add nothing, do not summarise, do not answer
what is said, reply exactly `[inaudible]` if nothing can be heard; the vocabulary, when set, is appended. For parts
after the first, the end of the previous part's text is given as context, not to be repeated (as `ecrivez` does).
`[inaudible]` alone counts as an empty part.

The parts' texts are joined with a space. A transcript with no words is stored as done and shown as "(nothing
audible)"; it gets no summary.

**Title and summary.** One `POST /chat/completions` to the summary model: the prompt from settings as the system
message, the transcript as the user message. The reply's first non-empty line is the title (markers such as `#`,
quotes or "Title:" removed, at most 80 characters); the rest, if any, is the summary. A transcript of fewer than 12
words is its own title and gets no request *(my call)*.

Default prompt *(my call; editable in settings)*:

```
You are given the transcript of a personal voice note. Reply in the language of the note.
Line 1: a title of at most 8 words, no quotes, no final period.
Then a blank line.
Then, only if the note is longer than about 60 words: the gist in 1 to 4 short lines, keeping every
concrete item (names, dates, numbers, things to do). Otherwise write nothing after the title.
Add nothing that was not said. Do not address the speaker.
```

**Key check.** `GET /key` returns the key's label and what is left of its limit.

### 4.5 The runner

One loop per page, one request at a time, notes in the order they were recorded, transcript before summary.

- **Starts on:** app opening, each note stored by a sync, the phone coming back online, settings saved, and Retry,
  Redo or Transcribe on a note.
- **Does nothing** without a key. With "Process new notes automatically" off, it only handles notes the user asked
  for (one "Transcribe" button does both steps).
- **Resumes:** parts already transcribed are not sent again after a restart. If the cuts would fall differently
  (changed constants), the note starts over.
- **Two tabs:** only one processes at a time (Web Locks, where the browser has it).
- **Failures** follow section 5. A failure that may pass leaves the note `todo` with the reason shown, and is retried
  after a growing delay while the app stays open and at the next start. A failure that needs the user marks the step
  `failed` with a message and a Retry button. Saving settings that changed the key, a model, the route or the privacy
  switch puts `failed` steps back to `todo`.
- **Redo all** runs both steps again with the current settings; **Redo summary** runs only the second. The old text
  stays on screen until the new one has arrived.

### 4.6 Sharing

Copy and Share give the same text: title, summary, transcript. Share uses the phone's share sheet
(`navigator.share`); where it is missing, the button copies.

### 4.7 Settings

| Setting | Default | Notes |
|---|---|---|
| OpenRouter API key | none | Hidden field with show and remove. Stored in the app's IndexedDB only |
| Process new notes automatically | on | |
| Language | `fr` | ISO 639-1 code; empty means auto-detect *(my call)* |
| Vocabulary | empty | Names and terms to spell right, separated by commas or lines |
| Transcription model | `openai/whisper-large-v3-turbo` | For the "transcriptions" route *(my call: the model `ecrivez` runs locally)* |
| Summary model | `anthropic/claude-haiku-5.5` | *(my call)* |
| Summary prompt | 4.4 | With "Reset to default" |
| Only providers that do not keep data | on | Sends `data_collection: "deny"` *(my call, as in `repartee`)* |
| Advanced: transcription route | `transcriptions` | or `chat` |
| Advanced: audio chat model | `google/gemini-4-hydrogen` | For the "chat" route (the `ecrivez` default) |
| Advanced: API address | `https://openrouter.ai/api/v1` | |
| Delete from device after sync | on | Exists today on the notes screen |

The transcription and summary defaults were listed by OpenRouter on 2026-12-11 and 12. The audio chat model is the
one `ecrivez` uses and was not checked again. Which transcription model is best on the user's own notes is for the
live check (section 9).

**Test** button: runs four small requests and shows each result as OK, as the HTTP status with OpenRouter's message,
or as "no answer (blocked by the browser, or no connection)": the key (`GET /key`, showing its label and remaining
limit), the transcriptions route and the chat route (one second of silence each, with the configured models), and the
summary model (a one-word exchange). This is how the open question of section 10, risk 1, gets answered on the phone.

The screen says, next to the key: make a key for this app only, with a small credit limit. The reason is in section
10, risk 6.

The line under the app's title becomes: "With a key set, each note's audio and text are sent to OpenRouter's model
providers. Never dictate identifiable patient information."

### 4.8 PC tool

`espeak32 transcribe FILE` (an `.e32` or a `.wav`), with `--model`, `--language`, `--route transcriptions|chat`,
`--summary` (also print title and summary) and `--json` (the raw answer with its `usage`). The key comes from
`OPENROUTER_API_KEY`; without it the command stops with one line. Standard library only (`urllib`), same cutting rule
as the app. It serves to compare models on real notes and, not being a browser, works whatever section 10's risk 1
turns out to be.

## 5. Failures

| What happens | Seen as | Outcome |
|---|---|---|
| No connection | `navigator.onLine` false, or the request gets no answer | `todo`, "Waiting for a connection"; resumes when online |
| No answer three times in a row while the phone says it is online | request throws, no status | still `todo` and still retried, at the slow pace, with the hint "The browser could not reach OpenRouter. If this goes on, run Settings → Test; the other route may work" |
| Busy, slow or broken provider | 408, 429, 500, 502, 503, 504, 524, 529 | retried after 2 s, 8 s and 30 s, then `todo` with the reason, tried again later |
| Key refused | 401 | `failed`: "OpenRouter rejected the key" |
| No credit, or the key's limit is spent | 402 | `failed`: "No credit left on this key" |
| Model unknown, or no provider under the privacy setting | 404 | `failed`, OpenRouter's message plus "check the model name, or the privacy switch" |
| Refused request | 400, 403, 413 | `failed` with OpenRouter's message |
| An error inside a 200 answer (`{"error": …}`) | body | treated by its `code` as above |
| Empty text | body | transcript done, "(nothing audible)", no summary |
| Summary fails, transcript done | any of the above | the transcript is shown; only the summary step waits or fails |
| One part of several fails | any of the above | the note stays unfinished; finished parts are kept and not sent again |

The key is never part of a message. Messages from OpenRouter are shown as text, never as HTML.

## 6. Tests (no board, no key, no network)

- **Unit (Vitest):** cutting and silence (`audio/`) on generated signals; the client against a pretend `fetch` (both
  routes' request bodies, every row of section 5, the 90 s limit); title-and-summary parsing; the runner on
  `fake-indexeddb` with a pretend client and clock (offline then online, restart after part 2 of 3, a failure that
  passes, a failure that needs the user, settings change, automatic off, redo keeping the old text); the database
  upgrade from version 1 with notes in it; the deletion marker against `syncOnce`.
- **In Chromium (Playwright):** the existing fake Bluetooth device plus a pretend OpenRouter (`page.route`). Sync two
  notes and see titles and transcripts; go offline before the sync, see "Waiting for a connection", go online, see the
  text; a 401, then a corrected key and Retry; the note screen (play, copy, delete, and the deleted note not coming
  back at the next sync); the Test button with one route blocked. The committed test notes are enough against a pretend
  OpenRouter: a one-second tone, loud enough to pass the silence rule, and an empty note, which exercises it.
- **Python (pytest):** `espeak32 transcribe` against a pretend opener: both routes, parts, a missing key.
- The M2 tests keep passing. Their selectors (`#sync`, `#status`, `#notes li`, `#delete-after-sync`, `.play`,
  `#player`) either stay or are changed in the same commit as the tests.
- CI needs no change: the `app` and Python jobs already run these suites. Nothing in CI calls OpenRouter.

## 7. Documents to update when it is built

`README.md` (status, the phone app section, the privacy paragraph), `docs/HANDOFF.md`, `docs/DECISIONS.md` (one entry
with the calls of section 12 as approved or changed), a new `docs/bringup-m3.md` (the live check of section 9 as a
checklist), the parent spec's line on the missing Whisper-style endpoint, and the app version (0.3.0).

## 8. Left to the builder

File and function names; the wording of interface texts (plain English); the CSS; delay lengths; the part length
within 2 to 5 minutes; tuning the silence level; how base64 is produced (not one character at a time); whether
"Delete from device after sync" stays on the notes screen or moves to Settings; when deletion markers are cleaned up;
whether a low reasoning effort is requested for the summary (it must not break models that have none).

## 9. Needed from the user

1. **Approval of this document**, or changes to the calls in section 12.
2. **An OpenRouter key for this app**, with a small limit, typed into the app's Settings on the phone and set as
   `OPENROUTER_API_KEY` on the PC. It is never given to a build session or put in the repository.
3. **Where the app lives for daily use.** Over USB (`adb reverse`) it only works plugged into the PC. GitHub Pages
   (the manual "pages" workflow) or a domain of the user's own makes it usable anywhere; this was left as the user's
   call in M2.
4. **The live check, about 10 minutes, once built:** Settings → Test; record a 60 s note, sync, read the transcript
   and summary (the parent's acceptance test); and `espeak32 transcribe` on three real notes with two or three models
   to settle the default.

## 10. Risks

1. **Browser access is not documented** for `/audio/transcriptions` or `/key`. Pages calling `/chat/completions` with
   a user's key is a documented use (OpenRouter's sign-in guide). If the transcriptions endpoint refuses a browser,
   the chat route is one setting away, and the Test button shows which works. A refused call and a lost connection
   look the same to a page, hence the hint after three unanswered requests in section 5.
2. **Invented text on silence** (4.3).
3. **Model names and prices change.** They are settings; a 404 says so in words.
4. **Mobile data:** about 2.6 MB sent per minute of note. Accepted for short notes; switching "automatically" off is
   the control. Opus upload would cut it roughly tenfold and is left for later.
5. **The privacy switch can leave a model with no provider** (404). The message names the switch.
6. **Storage is shared by address, not by app.** On GitHub Pages every project of the account is served from
   `matias-ceau.github.io`, so the Power Kettle pages and any future page there can read this app's storage: the key
   and the notes. Both apps are the user's own code, so this is a reason for a limited key, not a blocker. A domain of
   its own for the app would remove it.
7. **Audio and text leave the phone** to OpenRouter and the model's provider. This is the parent spec's choice; the
   warnings in the README and in the app stay.

## 11. Out of scope, for later

Opus upload; processing with the app closed (the Capacitor wrapper of M5); signing in to OpenRouter instead of pasting
a key; cost shown per note; search; export to a notes folder; the checks that need the board (HANDOFF items 2 to
5), which M3 neither needs nor changes.

## 12. Calls made without asking

1. The transcription endpoint by default, with the chat-model route built in as a setting (section 3).
2. Work runs in the open page; the queue is read from the notes, with no separate job store (section 3).
3. A note of fewer than 12 words is its own title and has no summary; longer notes get a title of at most 8 words and
   a summary of 1 to 4 lines only above about 60 words (4.4).
4. Silent or under-one-second notes are not sent ("No speech", with a button to send anyway) (4.3).
5. Notes of more than 3 minutes go in parts, cut at a quiet moment (4.3).
6. Defaults: French; `openai/whisper-large-v3-turbo`; `anthropic/claude-haiku-5.5`; only providers that do not keep
   data (4.7).
7. Notes already on the phone are transcribed too, once a key is set (4.2).
8. New: deleting a note on the phone, Redo summary and Redo all, a Test button, and `espeak32 transcribe` on the PC.
9. Three screens with the back button; the interface stays in English; no framework and no new runtime dependency.
