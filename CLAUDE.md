# CLAUDE.md

Context for working on this repo. Read before editing `index.html`.

## What this is

A personal daily habit checklist, built for the owner. It installs to an iPhone home
screen and a Mac dock, checkmarks reset at 2:00am, and the day rolls into a 14-day log
with a streak counter. A standing scratch pad sits under the list. Three more tabs hold
standing lists that never reset: a weekly meal-prep grid, a master grocery list, and
Workouts (fitness tests, training sessions, an exercise library). With
a Routines server connected, a one-line "Tell it" box on each tab takes dictation ("Monday
dinner salmon and rice", "add eggs", "note I ran into Sam") and applies it in place.
Optional Supabase sync keeps devices on the same list, and a service worker keeps it
opening with no network.

Live at https://colemunro09.github.io/routines/ — GitHub Pages serves `main` at the repo
root. **Pushing to `main` deploys.** Redeploy takes about a minute.

## Hard constraints

- **One file.** `index.html` is the entire app: markup, CSS, and JS inline. No build step,
  no bundler, no framework, no npm, no dependencies. Do not introduce any. The whole point
  is that it can be opened, edited, and re-hosted anywhere with no toolchain. Two companion
  files sit beside it, and both are optional in the sense that the app runs without either:
  - `icon.png` (180x180, the CM mark on black) — iOS ignores `rel="icon"` and data URIs
    when adding to the home screen, so the touch icon has to be a real file. Missing, the
    home screen just falls back to a screenshot.
  - `sw.js` — the offline shell, ~45 lines, no dependencies. It is registered only from a
    secure origin that isn't `file:`, so a local copy or an Artifact preview skips it and
    behaves exactly as the app did before it existed.
  - `functions/api/key.js` — a Cloudflare Pages Function, used only when the app is hosted
    on Cloudflare Pages behind Access (see README, "Hosting behind a sign-in"). It checks
    the Access token and answers `POST /api/key` with `{url, key}` from the project's
    variables. `autoConnect()` in the app calls it once at startup when the device has no
    server config; anywhere else the call 404s or 503s and the app carries on as before.
    POST on purpose: the service worker caches same-origin GETs.
- **No `<!doctype>`, `<html>`, `<head>`, or `<body>` tags** — the file opens with `<title>`
  and the font `<link>`. It renders fine as a standalone page and stays publishable as a
  Claude Artifact. Meta tags for iOS standalone mode are injected by JS at startup.
- **The only external request is Google Fonts.** Anything else breaks the Artifact preview
  and adds a failure mode on a phone with bad signal. The two exceptions are both optional
  and silent until the person configures them on that device: Supabase sync and the
  Routines Console (the Tell it box).
- ES5-flavored JS (`var`, `function`, no optional chaining). Not a hard requirement, but the
  file is consistent — match it.

## Personal data stays out of this repo

The repo is public. The habit list committed in `DEFAULT` is a **generic starter set**, not
the owner's actual routine — that lives only in Supabase, loaded at runtime. If you edit
`DEFAULT`, keep it generic. Never commit the owner's real habits, their Supabase project
URL, anon key, or secret key. None of those are in the repo today; keep it that way.

## File layout

`index.html` reads top to bottom in this order:

1. `<title>` and the Google Fonts link
2. `<style>` — CSS custom properties in `:root`, then components
3. Static markup — sticky header, `#stats`, `#meals`, `#groceries`, `#train`, `#quoteHost`,
   `#sections`, `#dayNote`, `#tellToday`, `#editTools`, `#log`, the FAB, the bottom tab bar
4. `<script>` — one IIFE, in this order: meta injection, storage helpers, `DEFAULT`,
   `LESSONS`, the list constants and `shapeLists`, state load and migration, sync config
   and transport, date helpers, icons, render functions, the meals/groceries/workouts UI,
   the Tell it box, `render()`, event wiring

The two quote slots are picked each civil day from `LESSONS` plus `quote` and
`midQuote` on the document. Edit mode still edits those two personal lines; it
does not edit the standing questions.

## Data model

```js
{
  v: 3,
  quote: "…",        // your line; joins the daily rotation at the top of the list
  midQuote: "…",     // your line; joins the daily rotation between the first and second section
  scratch: "…",      // standing dump pad — not tied to a day, not cleared at midnight;
                     // every line is a "• " bullet: typed lines gain one (bulletize),
                     // a paste of 2+ lines lands one per line (bulletLines), Tell it notes too
  sections: [ { id, icon: "sun"|"moon", title, items: [ { id, label } ] } ],
  log: {
    "2026-08-23": {
      d: { itemId: 1, … },   // what was ticked
      n: 7,                  // how many habits the list held that day
      note: "…"              // leftover per-day notes, still shown in stats if present
    }
  },
  groceries: {
    items: [ { id, name, qty, group, store, note, need: true, got: false } ],   // qty: how many, as text ("6")
    deleted: [ id ],         // left over from the old Notion sync; harmless, no longer written
    mtime: …                 // its own clock - see "Sync design"
  },
  meals: {
    slots: ["Breakfast","Lunch","Dinner"],
    options: { main|side|fruit|drink: [ { name, type } ] },   // dropdown contents, grouped by type
    plan: { "0|Breakfast": { main, side, fruit, drink, done, note } },  // 0 = Monday
    mtime: …
  },
  train: {
    tests: [ { id, name, group, unit, min, target, better: "higher"|"lower"|"pass", note } ],
    results: [ { id, test: testId, date: "2026-10-01", v: "12:30", note } ],
    sessions: [ { id, title, group, note,
                  items: [ { id, name, dose, cue, alt, part, test } ] } ],  // test = a test's name
    library: [ { id, name, dose, cue, carry, group, star } ],
    runs: [ { id, date: "2026-10-27", dist, time, speed, incline, note } ],   // all as typed
    days: { "2026-10-27": { sessionId: { itemId: 1 | { sets: [ { w, r } ] } } } },   // session ticks, by civil day
    mtime: …
  },
  mtime: 1755993600000                        // last local edit, drives sync merge
}
```

`groceries`, `meals` and `train` are standing lists: nothing in them touches `log` or the
streaks. Groceries is **one list**, every item you buy grouped by food group, ticked
when you need it - the owner asked for the old List/Shop split to go. "Copy N needed"
puts the ticked items on the clipboard by store (`neededText`); `store` may list several
shops comma-separated and the copy files an item under the first with the rest as
"also …", and a `qty` shows as "× 6". `shapeLists` moves a note that is only a number into `qty`
once (the field came later). "Clear ticks" unticks everything. `got` is a leftover from the Shop view, kept
in the data so older copies merge cleanly but no longer set. New week clears `done`
and `note` in the meal plan and keeps the choices.

In `train`, `min` and `target` are stored bare ("12:00", not "≤ 12:00"); `better` gives the
direction and the ≥/≤ is added on display. Best and Status are never stored - they are
worked out from `results` every render (`testBest`, `testStatus`), so deleting a result
fixes them. `testNum()` reads "12:30"/"1:15:00" as seconds and Pass/Fail as 1/0. Session
ticks file under the civil day (`trainKey()`), and the week strip only reaches back to
Monday and never past today. A tick is `1`, or `{sets:[{w,r}]}` once the weight and reps
behind it are logged (the Sets button on a move; `setsFromDose` prefills "3 × 8" as three
rows of 8, and last time's numbers are the placeholders). The same editor's Plan field edits
the move's `dose` itself, for every day, and reshapes the rows while nothing is logged. Every reader only asks whether
the tick is truthy, so the two shapes mix freely in one day. Runs are their own log,
`train.runs`, one entry per run with distance, time, speed and incline kept as typed
(treadmills show whatever units they like); any day can carry one, with or without a
session, and `trainedOn` counts it as a training day. A session move with `test` gets a Log button that opens
that test's editor. The four-item `TRAIN_SEED` is generic and only fills an empty
document; a `#i=` link carrying workouts replaces it.

`shapeLists()` fills in any of the lists when missing (meal options start from a generic
`MEAL_SEED`). Run it on **local** state only - load, after a merge, after a restore. Never
on a remote copy before `mergeDocs`, or its empty defaults would look like real data.

Item order lives in the arrays themselves. Dragging a row moves the element in the DOM as
the finger travels and rebuilds every section's `items` from that DOM order on drop, so a
row dragged between sections just changes which array it lands in — which is why an edit
row looks its item up (`sectionOf`) instead of closing over the section it was rendered in.

`log` keys are **local** dates (`keyOf()`), never UTC — a checkmark belongs to the day the
person experienced, not the day in Greenwich. The civil day runs until 2:00am
(`RESET_HOUR`), so 12:40am Saturday still files as Friday. `today()` and `nowDay()` are
the source of that; don't walk a streak or the 14-day log from `new Date()` or the
0–2am window will look like a new empty day.

**`n` is the point of v3 and must not be dropped.** Score a past day against today's list
and the past changes every time the list does: add a habit this morning and a 6/6 Tuesday
silently becomes 6/7, breaking a streak nobody broke. So:

- **Today** is still moving. It scores against the list as it stands, `touchToday()` keeps
  `n` current, and ticks belonging to a habit deleted mid-day go with it.
- **A day that is over** scores against `n`, and its numerator is every tick it holds —
  including ticks for habits since deleted, because the day was whole at the time. Stale
  ids in `d` are now load-bearing, not just harmless.
- A day with no record at all is 0 either way, so the missing `n` never matters.

`migrate()` runs on load, on any doc pulled from Supabase, and on anything restored from a
backup, so a v2 document can arrive from any of those doors and only get shaped once. It
freezes `n` for old days at the list length it finds — the best guess left — and the result
is written straight back to local storage so each device stamps it once, early.

`save()` stamps `mtime` and schedules a push. `saveLocal()` writes without stamping — use
it when applying a *remote* change, or you'll ping-pong.

## Sync design

**Through the Routines server (the normal setup).** A device connected to the server
(`routines.ask`) syncs through it: `serverCfg()` stands in for `cfg`, and `rpc()` sends
`/api/doc` `{op:"get"}` / `{op:"put", d}` with the server key. The server holds the
Supabase URL, anon key and the row's secret key and calls the same two functions below,
so devices never hold Supabase details. Through the server an empty row means no device
has saved yet (a wrong key is refused with 401, not an empty row), so the first device
pushes. Its setup link is `#c=` and carries the server address only; the new device types
the server key once. A device that has just connected (`cfg.join`) adopts the server's copy whole instead of
merging: a fresh app's starter list is newer the moment anything on it is ticked, and a
merge would let it overwrite the real one. Connecting deletes any direct-mode config (`routines.cfg`) from the device,
so a switched device holds no Supabase details at all. Everything after this paragraph
describes the older direct mode,
which a device uses only while it isn't connected to a server.


Supabase Postgres, reached over PostgREST RPC. Two functions, `routines_get(k)` and
`routines_put(k, d)`, both `security definer`. RLS is on for the `routines` table with **no
policies**, so the `anon` key cannot touch the table directly — the functions are the only
door, and each needs the exact secret key. This is what prevents someone with the anon key
from listing every row. The SQL is run once per Supabase project and lives **only in the
README** — the app's sync panel used to carry a copy and no longer does, so there are two
copies to keep in step: the README and what is actually deployed in the database.

Config (`{url, anon, key}`) lives in `localStorage` under `routines.cfg`, never in the
repo. A **setup link** base64s `{url, anon}` — **never `key`** — into the URL hash; on load
the app saves that as a *pending* config under `routines.pending`, strips the hash, and asks
for the secret key before sync turns on. Base64 is not encryption, so anything put in that
hash is public the moment the link is; don't put the key back in it.

Links made before this change did carry the key, and `readHash()` still honours them so
existing devices keep working. That's a compatibility ramp, not a design goal.

**The key field is never prefilled.** `secret()` is called from one place only — the
**Generate a new key** button, shown while there is no config. The panel used to mint a key
automatically for any device with no config and nothing pending, which meant a second device
set up by hand rather than by setup link silently got a key of its own: a second row, a
starter list pushed into it, and a cheerful "Synced". Don't reintroduce a prefill: an
unconfigured device cannot know whether it is the first one, so it must assume it isn't.

An empty row is only ever expected on the device that minted the key, so `cfg.mint` is set
when the key came from that button and cleared after the first successful push. `pull()`
reads it: finding nothing under the key on any *other* device is reported as "No list on
that key" and **nothing is sent**. That push was the second half of the original bug — it
turned a mistyped key into a real second row and then said "Synced". A later local edit will
still create the row via `schedulePush()`; that's deliberate, so a device whose row was
deleted can recover instead of being stuck.

The button itself is hidden when `pending` is set. A device that arrived on a setup link has
positive evidence that another device already holds the key, so offering to mint one there
would contradict the hint right above it. A device with no config *and* no pending setup is
the only place a key can be born.

Merge is last-write-wins on the document by `mtime`, **except** `log`, which merges at the
day level (`Object.assign({}, older.log, newer.log)`). That way a morning checked off on a
phone isn't erased by a laptop that's been open since yesterday. Don't "simplify" this into
a whole-document overwrite.

`groceries`, `meals` and `train` also merge on their own (`LIST_KEYS`), each by its own `mtime`, never the
document's. A habit ticked offline on one device would otherwise roll back a grocery list
edited on another, and an older build that has never seen these fields would erase them
on its next push. Every edit to either list goes through `listStamp()`, which bumps that
list's `mtime` and then saves. "Undo a list change" restores habits only and carries the
current lists across.

Pull happens on load, on focus, and on visibility change. Push is debounced ~1.2s after a
change.

## Loading the owner's lists

There is no paste box - the owner asked for it to go. Two ways in, both landing on the
same functions (`importGroceries`, `importHabits`, `importWorkouts`, and the meals handling
in `applyAsk`):
matching rows update by name, new ones are added, and nothing is deleted unless a grocery
entry says `remove:true`.

- **The Tell it block** - see the next section.
- **A one-time link.** `#i=` carries base64 JSON in the Tell it block shape
  (`groceries`, `meals` with `slots`/`options`/`plan`, `habits`, `workouts`, `notes`). `loadLink()`
  applies it once on load, drops the hash so a reload can't apply it twice, and says what
  landed. With a link the meal `options` **replace** the starter set (`applyAsk(data,true)`),
  because the link carries the owner's whole list; a spoken change only ever adds. Claude
  builds the link from the owner's two Google Sheets ("Grocery List" and "Meal
  Preperation" in Drive), and the workouts from "Fitness" (its Dashboard, Workouts,
  Mobility and Exercise Library tabs), and hands it over in chat - the data is never in
  the repo. Like the habits in `DEFAULT`, `MEAL_SEED` and `TRAIN_SEED` stay generic - the
  owner's fitness tests, targets and results are personal and never go in this file.
- **`workouts`** holds `tests`, `results` as `{test, date, result, note}`, `sessions`
  (`{title, group, note, items:[{name, dose, cue, alt, part, test}]}`), `library`,
  `done` (`{session, date, moves?}`, ticking a session's moves on a day - all of them when
  `moves` is left out; a move is a name or `{name, sets:[{weight, reps}]}`) and `runs`
  (`{date, dist, time, speed, incline, note}`, matched by day and fields so a repeat
  doesn't double). Tests and library entries match by name, sessions by title,
  results by test + date + value; a matched session takes the block's moves in order,
  keeping ids by move name so the day's ticks survive. With a link, each kind the link
  carries **replaces** what is here (the starter set included), reusing ids by name so
  results stay attached; a spoken change only adds.

## Tell it

There is no AI tab. **The owner asked for that explicitly: the AI lives inside the tabs,
not in a section of its own.** Each of Today, Meals, Groceries and Workouts carries a one-line
"Tell it" box (`tellBox`), shown only while a server is connected and not in edit mode.
It talks to the **Routines Console**, a separate repo (`routines-console`) that
runs on Vercel or any Node host (Railway: `npm start`). It runs an AI with no tools -
Claude when the server has a Claude key, otherwise OpenAI - and the app labels replies
with whichever answered (`askWho`). The app never calls an AI itself, so no AI key is in
this file.

- `HOME_SERVER` is the owner's server address, built in on purpose: an address is not a
  secret, since every request needs the key, so the connect form asks only for the key
  ("Use a different server" reveals the address field). Never build the key in - the page
  is public, and anything in it is readable by anyone.
- Config is `{url, key}` under `routines.ask`, typed once per device. Like the sync secret
  it is never in the document and never in a setup link. It is also the device's sync
  connection - see "Sync design". A `#c=` link leaves the address in `routines.askPending`
  and the chip says Connect.
- **Face ID / Touch ID sign-in** is a passkey standing in for typing the key. A device
  that already has the key turns it on (Edit list → Routines server, which is also where a
  device connects and where "Change server" reopens the form); iCloud Keychain carries
  the passkey to the owner's other Apple devices, and "Sign in with Face ID" on the connect
  form gets the key from the server (`/api/passkey`, op `login`) and then connects exactly
  as if it had been typed (`connectWith`). The server keeps only public keys, in a second
  Supabase row (`<row key>:passkeys`). Registering and "Turn off on all devices" need the
  key; signing in needs only the passkey. `routines.passkey` is this device's memory that
  it's on, nothing more, so the panel also offers "Set up again". Passkeys are bound to the
  site, so it works only on the real https origin (`canPasskey()`), never off the disk or
  in an Artifact preview. Safari wants the prompt close to the tap, so the challenge is
  fetched on the first tap and kept (`pkOpts`): if Safari refuses because the fetch was
  slow, the next tap opens the prompt at once.
- The last few turns stay in memory only (`askLog`, 12 turns, always starting with a
  user turn or the server rejects it) so a follow-up like "make that Tuesday" works.
  Nothing is persisted; the old `routines.askLog` key is deleted on load. The last reply
  (`askLast`) shows under the box on whichever tab is open until Clear or the next send.
- Each message carries `askContext()`: today's list with ticks, streaks, two weeks of
  scores, the groceries needed by store, this week's meal plan, this week's workout
  sessions, and every fitness test with its best and status, computed with the same
  functions the tabs use. It opens with `askRules()`, which tells the model how to change
  the app: when the person says what they want (a meal plan, a shopping list, a test
  result, a session done, a note from the day), the reply carries one fenced ```` ```routines ```` block in the import shape plus
  `notes`. `takeAskBlock()` strips it from the shown reply and `applyAsk()` applies it -
  the import functions, except that meal options **merge** (a spoken change must never
  wipe the owner's lists) and a plan entry can `clear` a meal. `notes` append to
  `scratch` with the day's date. What changed shows as chips on the reply (`did`). A plain
  question gets no block, and a block that doesn't parse leaves the reply as it came. The
  server needs nothing new for this. Dictation is the mic button in the box (`micToggle`),
  the browser's own speech recognition: words fill the box as heard and send when the
  person stops or taps it again. Where the browser has none, the button isn't drawn and
  the keyboard mic still works.
- There is no Notion sync any more. **The owner asked for everything Notion to go**
  (November 2026): the grocery list lives only in the document, the console has no Notion
  tools, and its `/api/groceries` route is gone. Older documents may still carry `t`, `s`
  and `deleted` on groceries; they are ignored. Don't bring the sync back unasked.
- The console allows `https://colemunro09.github.io` and the Cloudflare Pages address as
  origins (`ALLOWED_ORIGINS`).
- The service worker ignores cross-origin requests and anything that isn't GET, so console
  traffic, which carries the key, never lands in the offline cache.

## Design system

All color is CSS custom properties on `:root`. **Never write a literal color in a
component rule.** Themes are defined three times, and all three must stay in sync:

1. `:root` — complete light palette
2. `@media (prefers-color-scheme: dark)` scoped to `:root:not([data-theme="light"])`
3. `:root[data-theme="dark"]`

Number 3 exists because the Artifact viewer stamps `data-theme`; a browser only ever uses
1 and 2. A color defined only inside a media query renders one theme's text on the other
theme's background — the classic bug here.

Type: **Bricolage Grotesque** for the wordmark only, **IBM Plex Sans** for UI, **IBM Plex
Mono** for dates, counts, section eyebrows, and anything tabular. Accent is a deep
crimson (`#A31F34` light, `#FF3B4E` dark) — the single accent, used for checks, progress,
the streak, and the mid-list quote. Keep it to one, and read it from `:root` rather than
from this file, which has been wrong about it before.

Meals, Groceries and Workouts are built from Today's own parts - `.sec` cards, `.row` lines,
`.box` ticks - so the tabs read as one app; only the week strip, meal tiles, and the
workouts' best-and-status column (`.tval`), part headings (`.tpart`) and result history
(`.thist`) are new. A meal
pick is a styled tile with a native `<select>` laid invisibly over it, so a phone opens its
own picker. The stats view already owns `.tile`/`.tiles`; the meal tiles are `.mtile`.

Habit rows are ≥54px tall (`.row` carries `min-height:54px`); the stacked `.btn` controls
are 47px, which still clears the 44pt platform minimum. Grocery rows are 54px, tabs 56px,
and every list control is at least 44px. Meal selects and inputs are 16px so iOS doesn't
zoom on focus. `prefers-reduced-motion` kills all
transitions — don't add animation that ignores it.

## Decisions already settled — don't relitigate

- **Hosting is GitHub Pages, not Supabase Storage.** Supabase has no static-site Git
  integration; its GitHub integration is for database migrations. Pages auto-deploys on push.
- **The repo is public** because Pages on a private repo needs a paid GitHub plan, and the
  source contains nothing sensitive. The owner can instead host on Cloudflare Pages behind
  Access, which also builds a private repo; the app supports both at once.
- **Local storage plus a JSON document** rather than a normalized schema. One user, tiny
  data, and it keeps the app fully functional with sync turned off.
- **No login.** A long secret key is the whole auth model. This was a deliberate call by
  the owner. It no longer travels in the URL, though — it's typed once per device.

## Known gaps

- No notifications, no widget. Both would require a native app.
- **No haptics on iOS.** `toggle()` calls `navigator.vibrate`, which Android and desktop
  honour and iOS Safari does not implement at all. There is no web API for it; the only
  known workaround is making the real tap target an `<input type="checkbox" switch>`, which
  is Safari-only, undocumented behaviour, and would mean rebuilding `checkRow` and its CSS.
  Not worth it unless it's asked for.
- Streak counts only 100% days. Partial days show in the bar chart but don't extend a streak.
- Every habit is every day. There is no per-habit schedule, and this is deliberate — the
  owner's list really is daily. Don't add one unasked.
- Day notes used to be a one-line field on today; that is now a standing scratch pad on
  the document (`scratch`), not `log[day].note`. Older per-day notes still render read-only
  in the stats day detail. Editing one in place would need the detail to stop being an
  `innerHTML` blob.

## Verifying a change

There are no tests. Before pushing, at minimum:

```bash
node --check <(sed -n '/^<script>/,/^<\/script>/p' index.html | sed '1d;$d')
```

Then open the file, and check: a row toggles and the header count follows; edit mode
renames, and dragging a row by its grip handle reorders it — within a section and across
into the other one — and the change survives a reload; both themes are legible (flip the OS
appearance); the layout holds at 375px wide.

Opening `index.html` off the disk won't exercise the service worker — it needs an origin:

```bash
python3 -m http.server 8765
```

Two things about that worker will trip you up. It serves the cached copy first and fetches
the new one behind it, so **an edit shows up on the second reload, not the first** — reload
twice before believing a change didn't land. And to test offline properly, stop the server
and reload; DevTools' offline checkbox is fine too. If you need a clean slate, unregister
the worker and delete the `routines-v1` cache.

Worth re-checking after anything that touches the log: add a habit and confirm the days
behind it keep their percentages and the streak survives.
