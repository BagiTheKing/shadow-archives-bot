# The Archive Paradox — Shorts handbook

The one page a new session reads to run this channel. Keep it current; it is
cheaper than any chat history. (Written 9 Nov 2026 from the session that built
the format.)

## What the channel is

YouTube channel "The Archive Paradox" (repo BagiTheKing/shadow-archives-bot).
**Shorts only** (owner, 5 Nov): no long videos unless a huge event. Each Short
starts from **this week's biggest world news** and shows the **moment in
history that explains it** — same country, neighbour or same actors, a settled
event before 2010. Never a loose theme.

Results so far (views at ~2-3 days):

| Short | Views | Stayed to watch |
|---|---|---|
| Israel warns Iran / Dimona 1960 | 1,938 | 70% |
| Tankers burn in Hormuz / Tanker War 1987 | 1,100 | 66% |
| Paraguay bank collapse / Argentina 2001 | 140 | 63% |
| French student protests / May 1968 | 224 | 69% |
| Russia–Ukraine talks / Budapest Memorandum 1994 | posted 9 Nov | |

Lesson: retention is fine on all of them; **views follow the size of the news
story**. Pick the week's biggest world story first (Iran, Israel,
Russia–Ukraine, US, China, Korea…), then its history. Niche national stories
die at ~150 views.

## The owner

- Wants **very short messages**. No essays. One-line captions.
- Hates waste: never burn the free Gemini quota on test runs (it once went in
  9 test runs of an unfinished pipeline). Test the piece you changed, locally.
- Hates sloppy pictures (wrong person, wrong era, cropped-off faces) and
  filler narration. Plain, confident, well-written English.
- Voice: Kokoro `am_onyx` (the owner compared 11 voices and kept it).
- Delete political chain-message spam comments; keep real disagreement.

## The format (tools/paradox_short.py)

A folder `owner_media/<story>/` holds:

- `short.json` — the Short. Example: `owner_media/budapest-1994/short.json`.
  - `then_year`, `music` ("Beyond the Lows"), `now_tag` ("NOW" — never label a
    photo with a year it was not taken), `now_focus`/`then_focus` [x, y]
    (fractions of the picture: where the face is)
  - `images`: key → `{url, credit, focus}`; footage: `{video: <Commons
    transcode url>, start: s, duration, x, url, credit}`
  - `lines`: `[{show:"opening", say}, {show:"opening", say}, {show:<image
    key>, tag:"DEC 2001", say, also:<second image key>}, …, {show:"now", tag,
    say}, {show:"end", say:<question>}]`. Line 1 = this week's news; line 2 =
    the turn to the past ("But in 1994…" / "Ukraine has been promised security
    before."); 5-7 picture lines; a now line; a question for the comments.
    ~120-140 words → 45-55 s. `also` cuts to a second picture halfway (a new
    shot every ~2.5 s). The first picture alone is capped at 2.5 s.
  - `end`: `{title: 1-4 word question, sub: "BUDAPEST, 1994", pointer: "TELL
    US IN THE COMMENTS", arrow: "right"}`
- `sources.json` — `now` / `then` pictures `{url, credit}` (downloaded on the
  runner).
- `short_meta.json` — `{title (ends " #shorts", < 95 chars), description
  (news + history + picture credits + hashtags), tags, comment (the
  question)}`.

## The tools (GitHub Actions; this machine cannot reach Commons/Wikipedia)

| Workflow | Inputs | Gives (on branch `preview-media`) |
|---|---|---|
| Media Catalog `media_catalog.yml` | categories, queries (`\|`-separated) | `catalog.json` (V1.. videos, P1.. photos: url, play, year, licence, artist) + numbered contact sheets `photos_N.jpg` (5×8 tiles 360×249) |
| Media Probe `media_probe.yml` | mode=footage, queries=<video url> | `clip_0.jpg`: a frame every 8 s with timestamps |
| Paradox Short `paradox_short.yml` | owner_media=owner_media/<story> | `short.mp4` |
| Upload Short `upload_short.yml` | meta_file=owner_media/<story>/short_meta.json, file=short.mp4 | public Short + first comment (link in the job log) |
| Hold Scheduled Uploads `hold_scheduled.yml` | hold=false | latest 50 uploads with views (stats) |
| Daily Paradox Short `daily_paradox.yml` | — | the Gemini-only builder (tools/daily_paradox.py). Off: it chose weak parallels and wrong pictures |

Look at a contact-sheet tile: tile n of sheet s is at x=(k%5)*360,
y=(k//5)*249 with k=(n-1)%40, s=(n-1)//40+1. Crop the 10-20 candidates into
one image and look at that, not whole sheets (cheaper).

Check a render: `ffmpeg -i short.mp4 -vf "fps=1,scale=180:-1,tile=10x6"
-frames:v 1 frames.jpg` and look: right person in frame (also in the
split-screen top half), no text off screen, picture order matches the words.

Workflows run on `main`: commit owner_media and code to `main` (and to your
session branch), then dispatch.

## Repeats (owner, 9 Nov)

Never repost a Short. The Paraguay/Argentina Short (140 views, 63% stayed,
99% Shorts feed, 0 subscribers) shows YouTube holds back a Short people like
if it is not fresh. A library entry is reused only after 30 days
(`COOLDOWN_DAYS`) and with a different today half. At 5 Shorts a week that
needs ~65 entries to run daily without gaps: the library must keep growing.

## YouTube auto-dub (owner, 10 Nov)

A Short can play in another language for the owner: YouTube auto-dubs for
viewers whose language differs. The file itself is English (Kokoro am_onyx,
checked by tools/check_short.py's language gate in the daily job). Not a bug:
do not re-render or delete because of it.

## Picture rules learned the hard way

- The parallel must share country/actors with the news ("Paraguay bank
  collapse → 2008 US crisis" was wrong; "→ Argentina 2001" right).
- NOW = a recent, serious photo of the person at the centre of the news
  (never the historical event's photo; a 1968 crowd was once labelled NOW).
- Every past picture from the right event and era (a 2004 Sorbonne photo for
  1968, a 1919 Seattle strike for France, Japan's PM on a Bush line — all
  caught). No drills, re-enactments, museum displays.
- Set `focus` so the named person is in the crop (Nixon filled a de Gaulle
  line until focus moved to 0.86).
- Footage beats stills when it is the real moment (De la Rúa's state-of-siege
  address; Clinton in Kyiv, 12 Jan 1994).

## Option 3 — built 9 Nov 2026

Fully automatic daily Shorts, cheap: Claude builds the history once, the free
Gemini writes only today's half.

**Library** `library/<slug>/entry.json` (first 5 = converted owner_media):
`event`, `then_year`, `actors` (words that appear in headlines; whole-word,
case-insensitive; keep them specific, a generic word matches every story),
`then` (opening picture), `now_people` (Wikipedia article titles whose lead
photo can be NOW, with `focus`), `images` + `lines` (the picture lines, same
format as short.json: show/tag/say/also; footage allowed), `facts` (one
sentence summary the today half may draw numbers from), `examples` (a good
line1/line2/now/question, for style), `end_ideas` (`{title, sub}`),
`then_focus`, `music`. `python -m unittest tests.test_library_short` validates
every entry (images referenced exist, credits present, >= 4 picture lines).
New entries: pictures by eye from Media Catalog sheets, facts checked, as for
a hand-made Short. History lines say nothing about this week.

**Daily job** `daily_library.yml` (08:47 UTC Mon-Fri; inputs post=true|false):
`tools/daily_library.py` takes headlines (`daily_paradox.headlines()`), code
matches actors to entries (`src/library_short.py`, entries posted in the last
30 days are skipped), Gemini writes line1/line2/now/question/title/etc. (it
may answer fit=false) and code checks it (`today_problems`: starts "This
week,"/"Today,", names and numbers must be in the headline, word counts, title
format), NOW = lead photo of the named person, must be recent and of that
person. Then Paradox Short render, `tools/check_short.py` (size, 35-65 s,
sound, black frames), `upload_short.py` (public), `library/log.json` result
(posted / skipped + reason / not_posted) committed to main. No match = no
post. Cost: usually 1 Gemini call a day.

**Weekly review** (scheduled task "Weekly library review", Sundays 14:07 UTC,
fresh session): read `library/log.json`, the week's stats (Hold Scheduled
Uploads) and the Shorts themselves (frames); fix bad entries/code; add 3-5
entries for actors big in the news now (WebSearch for what is big; Media
Catalog for pictures); run the tests; commit to main; update Current state.
Library target ~40 entries.

## Running this from a session

- Start cheap: read this file, not old chats. Use Monitor/background waits for
  workflow runs instead of polling in the conversation.
- When your context gets long, write what you learned here (and current state
  below), start a fresh session with create_session (cheapest capable model,
  same repo) and a prompt pointing to this handbook, move the scheduled tasks
  to it (create new ones bound to it, delete yours), tell the owner the new
  session's name in one line, then stop.

## Owner's switches (21 Nov)

Run workflow **Set Shorts Mode** (GitHub app/site, Actions tab) to flip
`library/control.json`: `daily_job` (the Gemini Short) and `claude_backup` (the
Claude session that makes a Short by hand when the daily job posted nothing).
The backup task reads this file first and does nothing when it is off (a few
cents of credits per day). The daily job runs at 08:47, 12:47 and 16:47 UTC
(GitHub drops or delays crons) and skips if a Short is already logged today;
with no actor match it lets the model judge the 6 loosest pairs. To post
without any Claude session: run **Daily Library Short** by hand (post=true).
The backup task is tied to the main session, which only runs it while awake:
if it was idle the days are simply missed (17, 18, 20 Nov).

## Current state

- 26 Nov 2026: owner set the cooldown to 30 days (was 90). The history half may
  be reused after 30 days, always with a different today half.

- 23 Nov 2026: THE LIBRARY IS EXHAUSTED: 14 entries, 13 posted in the last 2
  weeks and on cooldown; only the entries never posted can be used. The
  daily job ran twice by hand today and posted nothing (no fit); none of its
  three crons fired. Backup posted https://youtube.com/shorts/vwUlxZnq3a8
  (Iran/blockade, Cuba 1962). TOP PRIORITY for the weekly session: add 10+
  entries on the biggest recurring stories (Iran: 1953 coup, Osirak 1981,
  Iran-Iraq war; Russia/Ukraine: Georgia 2008, Berlin 1948-49, Czechoslovakia
  1968, Afghanistan 1979; Israel/Lebanon 1982, Suez 1956; Korea; Taiwan 1958;
  Venezuela/Cuba Bay of Pigs 1961; Gulf War 1991). Owner switches:
  Set Shorts Mode workflow (library/control.json).

- 16 Nov 2026: the daily cron did NOT run today (no run since 13 Nov: GitHub
  drops/delays schedules on this repo). Backup posted
  https://youtube.com/shorts/qp0vcjeVyUg (Trump/Xi/Putin summit, Yalta 1945
  entry added; library 13). Consider an extra trigger for the daily job (a
  scheduled Claude task that dispatches daily_library.yml at 08:47 UTC) if the
  cron keeps missing.

- 13 Nov 2026: auto job skipped again (0 matches; 12 entries, most on
  cooldown); backup posted https://youtube.com/shorts/gtPAjggRwHo (Finland /
  Winter War, entry winter-war-1939 added; library now 12). The auto job has
  posted only 1 Short (10 Nov); keep the backup on. The auto matcher is
  strict (whole-word actors, headline words): when it skips, check
  `skip.json` headlines against entries and widen `actors`. The 30-day
  cooldown plus 12 entries means almost every day needs a new entry: the
  weekly session and the backup must each add one per run.

- 12 Nov 2026: auto job ran (17:07 UTC) but 0 headline matches (library
  too small / on cooldown); hand-made backup posted
  https://youtube.com/shorts/IkosAxtSBw0 (Gaza / Oslo 1993; entry
  oslo-accords-1993 added; library now 11). Lessons: check every NOW photo's
  date and tone (an undated "2025" Commons portrait was ~30 years old; a
  mocking effigy picture sat over an assassination line, caught in frames).
  Never use TIFFs. Library still needs ~30 more entries; add Yalta 1945,
  Osirak 1981, Georgia 2008, Korea, Suez 1956, Berlin 1961, Gulf War 1991.

- 11 Nov 2026: the library is the bottleneck: 10 entries, 8 of them posted in
  the last week and on the 30-day cooldown, so the auto job found no fresh
  match and posted nothing (also its cron run died on a hung apt mirror;
  install step fixed). Hand-made backup posted
  https://youtube.com/shorts/cSifEBt0vQU (Russia/NATO pacts, Molotov-Ribbentrop
  entry, added to the library). PRIORITY: add entries every day (aim 40+):
  Media Catalog -> tools/library_add.py -> tools/library_preview.py. Needed
  next: Yalta 1945, Iran/Iraq (Osirak 1981), Ukraine/Georgia 2008, Korea,
  Israel/Lebanon 1982, Gulf War 1991, Suez 1956, Berlin 1961.

- 10 Nov 2026 (evening): FIRST AUTONOMOUS POST of the daily library job:
  https://youtube.com/shorts/KHIpV87s-Bw (Iran hostage entry + Trump NOW photo,
  frames reviewed, good). The cron fired ~16:37 UTC, not 08:47 (GitHub delays
  schedules by hours), so 10 Nov got two Shorts (hand-made one first). The
  hand-made backup task now runs 18:41 UTC and does nothing if the log shows a
  post today. Switch it off after 2-3 good autonomous posts (1 so far).
  Library: 9 entries; Yalta 1945 catalog was started for Russia/Europe
  security headlines (needs re-run: the daily run overwrote preview-media).

- 10 Nov 2026: library has 9 entries (5 converted + cuban-missile-crisis-1962,
  iran-hostage-crisis-1979, panama-invasion-1989, nixon-in-china-1972; all four
  new ones previewed by render, pictures OK). The 08:47 schedule did NOT fire on
  its first day (GitHub often skips a new workflow's first cron): the hand-made
  task posted https://youtube.com/shorts/OVEbZe9CY6Q (Trump/Xi/Putin, Nixon
  1972). If the schedule misses again, dispatch daily_library.yml by hand.
  Tools: tools/library_add.py (catalog -> entry), tools/library_preview.py
  (render an entry). Renderer drops pictures over 40 MB: no TIFFs.

- 9 Nov 2026 (evening): Option 3 built and tested end to end (run 1, post=false:
  Paraguay/Argentina Short rendered fine, frames OK). Daily Library Short is
  scheduled (08:47 UTC Mon-Fri) and posts by itself. The 5 library entries are
  all on the 30-day cooldown (hand-posted 5-9 Nov, seeded in library/log.json),
  so it will skip until new entries exist: NEXT = add ~5 entries for actors big
  now (Iran/Hormuz variants, US, China, Korea, Gaza...). The hand-made 09:41
  task is the backup; switch it off after the daily job posts 2-3 good Shorts.
- Channel (9 Nov): 56 subscribers, 30-day Shorts views 18.6K: monetisation
  (1,000 subs + 3M/10M Shorts views) is far off; do not promise dates.

- 9 Nov 2026: Budapest 1994 Short posted (https://youtube.com/shorts/oclXehb1ujM).
- Daily hand-made Shorts were run by a scheduled task in the original session
  (trigger "Daily Short (hand-made)"); it is being retired as this handbook's
  session takes over.
- Long-form schedules (weekly_timely, weekly_longform, daily_publish,
  topic_scout) are commented out. Keep them off.

- 30 Nov: GitHub is reached only with `gh api` (MCP retired). Backup posted Putin new submarine / Kursk 2000 (new entry kursk-submarine-2000): https://youtube.com/shorts/k-tfh2IsjAg. Auto job has posted 2 so far (10, 19 Nov); keep backup on.
- 1 Dec: Backup posted Kyiv daytime strike / London Blitz 1940 (new entry london-blitz-1940): https://youtube.com/shorts/ui2yj1ftTX4. Note: library_add ids are photo-only numbers (sheet numbers), not catalog list positions.
- 2 Dec: Backup posted UN successor deadlock / Boutros-Ghali veto 1996 (new entry un-secretary-general-1996): https://youtube.com/shorts/QT2wRDlALEw.
- 3 Dec: Backup posted Kim Jong Un state visit to China / China enters Korean War 1950 (new entry china-korean-war-1950): https://youtube.com/shorts/wDLZjsmL2sQ. NOW photo is Kim, Beijing Sept 2025 (no 2026 usable one).
- 4 Dec: Backup posted Hormuz closed / Suez Canal closure 1956 (new entry suez-canal-closure-1956): https://youtube.com/shorts/RhZj1zVnDLM. NOW photo: official White House photo of Trump (stern look; no friendlier 2026 one in the catalog). Lesson: an aggregator 'Russian nuclear centre blast' item was a 2019 story: always check the date.
- 7 Dec: Backup posted IRGC five-tankers claim / Tanker War 1987 (reused entry tanker-war, off cooldown): https://youtube.com/shorts/mhi7n1AubNc. Claim is Iran's (US says lanes mine-free): described as 'said'. First NOW photo (smiling Pezeshkian) was replaced by a serious one: check the NOW photo's expression against the story's tone.
- 8 Dec: Backup posted Houthi drone strike on Riyadh's Al Faisaliah Tower / Scud attacks 1991 (new entry scud-attacks-1991): https://youtube.com/shorts/5mH7mkktiFw. NOW picture is the tower (no person). Tip: Commons photos can carry a caption box inside the image: set a focus to crop it away.
- 14 Dec: Backup posted EU 22nd Russia sanctions package / League of Nations expels USSR over Finland 1939 (reused entry winter-war-1939, off cooldown): https://youtube.com/shorts/UFaBI9ZGos4. NOW: Putin Feb 2026 (Kremlin.ru). Package agreed by EU ambassadors 11 Dec; formal adoption due 14 Dec (said 'agreed'). Scheduled task re-created bound to this session (trig_01VyBe1uZQMafYPuLcmW32UJ), Mon-Fri 18:41 UTC.
- 15 Dec: Backup posted Trump says Putin agreed to holiday ceasefires (announced 11 Dec; 24-26 Dec window unconfirmed) / Brest-Litovsk armistice 15 Dec 1917 (new entry brest-litovsk-1917): https://youtube.com/shorts/bmT35siKQ-s. NOW: Putin Feb 2026. Lesson: aggregator 'Russia-Ukraine swapped 1,000 POWs Tuesday' was unverifiable (older swaps), skipped.
- 17 Dec: Backup posted Trump hosts Xi at G20 Miami (truce expires 10 Jan) / Nixon in China 1972 (reused entry, off cooldown): https://youtube.com/shorts/lsB4bQmMrD8. NOW: Xi Jan 2026 (Finnish Government). Lesson: Brandt/Ostpolitik 1970 Commons catalog had no Moscow/Warsaw pictures (only Bonn/Erfurt), so that idea was dropped; check catalog coverage before choosing a new entry. Unverified Just Security headlines (Hormuz mines, Golan, Duterte) skipped.
- 18 Dec: Backup posted Philippine Senate convicts VP Sara Duterte (17 Dec) / Estrada ouster 2001 (new entry philippines-estrada-2001; footage = Arroyo oath V25 at EDSA, start 24/72/96): https://youtube.com/shorts/amdmPMgkLCY. NOW: Duterte at Senate 2026 (serious, public domain). Lesson: Commons has no EDSA II/Estrada-trial photos (3 catalogs tried); entry uses Estrada portraits + Arroyo oath footage. Turkey S-400 (Trump claim 1 Dec, unconfirmed) and Japan white paper (Aug) skipped as stale/unverified.
- 21 Dec: Backup posted France 70,000 police for nationwide protests (19 Dec, Reuters 17 Dec) / May 1968 (reused entry france-1968, off cooldown): https://youtube.com/shorts/D9js1hTRsjI. NOW: Macron 2026 (European Council). Aggregator claim 'protests turned violent' was unverified, not used. Off-cooldown entries left: israel-nuclear, argentina-2001, panama-invasion-1989; most others free from ~23 Dec on.
- 24 Dec: Backup posted Russia-Ukraine US-brokered Christmas ceasefire (began 24 Dec, both sides accuse violations) / Christmas Truce 1914 (new entry christmas-truce-1914; parallel by theme, not same actors; Western Front): https://youtube.com/shorts/MhKTC0oNv4Y. NOW: Trump 2026 White House photo (stern). Lesson: a Just Security timeline item (Venezuela blockade/CIA dock strike) was from Dec 2025, not 2026: always check the year. Just Security Early Edition is on hiatus 23 Dec - 4 Jan: use Reuters/Al Jazeera/NPR searches instead.
- 28 Dec: Backup posted US precision strike on Havana (Trump, 28 Dec; Cuba cut ties; 'Phase 1 is not the end') / Bay of Pigs 1961 (new entry bay-of-pigs-1961): https://youtube.com/shorts/w7W7yltxdTc. NOW: Trump 2026 White House photo (stern). Daily job posted nothing on 26-28 Dec (weekend + 28th skipped). Entries off cooldown on 29 Dec+: panama-invasion-1989, baltic-occupation-1940, gulf-war-1990, spanish-civil-war-1936.
