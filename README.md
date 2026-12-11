# Shiloh Saints Basketball — Team Hub

Mobile-first team hub for Shiloh 4th Grade Basketball (Class of 2035):
roster, coaching staff, schedule, practice plans, team stats, per-game box
scores and play-by-play. Sister site to the football hub, same architecture.

`index.html` is the whole app — no build step, no dependencies. Open it in a
browser and it runs. Live at
https://joe-ray-sites.github.io/shiloh-basketball-class-of-2035/

## Layout

```
index.html            the entire site (markup, styles, data, logic)
resize-photos.py      batch-resizes photos for the web
make-icons.py         favicon + home-screen icons from the logo
assets/
  sc-logo.png         team mark (drop it here, then run make-icons.py)
  players/            player photos, named by JERSEY NUMBER (23.jpg, 1.png …)
  coaches/            coach photos, named by their id in COACHES (1.jpg …)
  icons/              generated — don't edit by hand
  _originals/         full-res originals (git-ignored)
```

## Adding photos

Name each file after the player's jersey number and drop it in
`assets/players/`. Both `.jpg` and `.png` work — the page tries `.jpg`, then
`.png`, then falls back to an initials monogram. Then shrink them for the web:

```bash
python3 resize-photos.py          # add --dry-run to preview
```

Originals are moved to `assets/_originals/` untouched. The script also applies
the EXIF rotation flag and strips EXIF metadata (phone photos can carry GPS).

## Logo and icons

Drop the logo at `assets/sc-logo.png` and run:

```bash
python3 make-icons.py
```

It writes the favicon and every home-screen icon onto a white plate (iOS
composites transparent icons onto black). Until the logo exists the script
draws the "SC" monogram instead. If the logo's shape differs from the football
mark, update `--logo-ratio` in the `:root` block of `index.html`.

## Schedule

The Schedule tab merges two lists in `index.html` by date, grouped by month:

- **`PRACTICE_DAYS`** holds practices, shown as white cards with black text.
  Each one is `{ date, time, loc, plan }`, where `loc` is a key in `GYMS`
  and `plan` is the id of a season plan in `PRACTICES`. Tapping the card opens
  that plan, and the plan shows its date(s) and sorts by them on the Practice
  tab. Add `optional:true` for an optional practice, or
  `{ date, off:true, note }` to call out a day with no practice (add
  `until:"2026-12-31"` for a stretch, like Christmas break: one card in the
  list, every day shaded on the calendar).
- **`GAMES`** holds games, shown as dark cards with white text. `home` comes
  from the (H)/(A) on the league card and sets the jersey line (home white,
  away blue); `home:null` shows "Jersey color TBD" until it's known. It is empty
  until the game schedule is out, and the tab says games are coming soon.

The first event on or after today gets the "Next Up" badge. Past days drop
off the list, so it always starts with what's next; a "Show past days" button
at the bottom brings them back.

A month calendar sits at the top of the tab (`calendarView`). Its rows size
themselves to keep it within about a third of the screen, arrows step through
the months that have events, and tapping a day scrolls to it in the list
(opening the past days first if needed). `GYM_SHORT` holds the short gym
names it shows.

## Entering a game

Everything derives from the `GAMES` array in `index.html` — player season
totals, the Team Stats page, leaders and each box score all roll up from it.
Give a game `final:true`, the score and a `stats` block and the rest updates
itself. Player lines are keyed by **jersey number**, never by name:

```js
stats:{
  players:{ 23:{ pts:8, fgm:4, fga:9, tpm:0, tpa:1, ftm:0, fta:2,
                 oreb:1, dreb:2, ast:2, stl:3, blk:0, to:2, fouls:1 }, … },
  team:{ quarters:{ us:[8,9,6,8], them:[6,4,8,5] },   // optional
         opp:{ fgm:10, fga:30, … } },                  // optional
  quarters:[ { n:1, plays:[ { t:"#23 layup", pts:2 },
                            { t:"Opponent jumper", pts:2, opp:true },
                            { t:"#5 steal", stl:true } ] }, … ],
}
```

The shape is documented in full above `GAMES` in `index.html`. Final scores
are authoritative as entered — nothing on the page re-derives them. On load
the page audits each played game and warns in the browser console if a
dictated team total disagrees with the player lines.

Open the page with `?demo=1` to see a made-up box score while the season
hasn't started; the live site never shows it.

## Practice plans

Menu → Practice lists the season plans in the `PRACTICES` array in
`index.html`, one per practice day. Each plan matches its slot (Thursdays 60
minutes, Mondays and the Tuesday session 90) and follows the coaching pages:
start side by side, shooting and Vegas Close Outs every practice, a Pack Line
piece, the Read & React layer of the day, a fun game, and live play to finish. Each block is `{ min, drill, note? }` and `drill` is a key into
`DRILLS`, the library of drills and games (name, category, source, video link,
description). Add a drill to `DRILLS` once and reference it from any plan; the
Drill Library tab renders everything in `DRILLS` grouped by category. Set a
practice's `date` ("2026-11-10") once the schedule is known and the list sorts
by date.

Sources: Breakthrough Basketball youth drills, USA Basketball's foundational
skills and drills, the Jr. NBA drill videos, Basketball For Coaches' written
guides to the classic games, the Read & React teaching videos, Coach's
Clipboard's Pack Line drills, Pack Line clinic videos, Race & Space, and
drills from our own coaching pages (these link to the page instead of out).

When the season plans are rewritten, bump `PLAN_REV` in `index.html`. Each
device then turns any edits a coach made to the old plans into "(my edit)"
plans under Mine, so the new season plans show as written and nothing is
lost.

Every plan, season or coach-made, can be edited, duplicated, shared and
deleted from its page, and the list can be filtered (All / Mine / Season
plans) and reordered. All of that is per device, in localStorage:
coach-made plans in `shiloh-bb.practices`, edits to season plans in
`shiloh-bb.planEdits` (with a "Reset to original" button), deleted season
plans in `shiloh-bb.planHidden` (a "Restore" link brings them back), the
list order in `shiloh-bb.planOrder`, and an unsaved draft in
`shiloh-bb.practiceDraft`. "Share link" packs the whole plan into a
`?plan=` URL that opens on any phone with a "Save to my practices" button.

### Getting a coach's plan into the season plans

A coach-made (or edited) plan has a "Send to the season plans" button. It
produces a block of text the coach can share, copy or email: a readable
summary, the share link, and a paste-ready entry for the `PRACTICES` array.
To publish it, paste that text into Claude with "add this as a season plan"
(or drop the entry into `PRACTICES` by hand with the next id), then commit
and push. Set `ADMIN.email` in `index.html` to enable the Email button.

## Basketball Philosophy

Menu → Basketball Philosophy renders the coach's write-up from the
`PHILOSOPHY_MD` string in `index.html` (headings, paragraphs, lists, bold and
italic are supported). The line `*[Graphs go here]*` is where the three shot
charts are inserted; their data lives in `SHOT_PCT` / `SHOT_PPS` next to it.

## Coaching pages

Menu also holds Defensive Levels, Pack Line Defense and Transition Defense,
and the Offense tab is Read & React Offense, in `DEF_LEVELS_MD`, `PACK_LINE_MD`, `DEF_TRANSITION_MD`
and `READ_REACT_MD` (same markdown mini-format; indent
two spaces to nest a bullet, `[text](url)` for links, `[text](#packline)`
to link to another page in the app). The Read & React
layers table comes from `RR_GROUPS`; every R&R teaching video is also a
drill in the library (keys starting with `rr`).

## Plays

The Plays tab (bottom nav) lists offense and defense play calls from the
`PLAYS` array in `index.html` (name, offense/defense, tag, summary, steps,
coaching points, related drills). Each play has a looping animated GIF and a
still clipboard diagram in `assets/plays/<id>.gif` / `<id>.png`, drawn by:

```bash
python3 make-plays.py            # every play
python3 make-plays.py pass-and-cut
```

On a play's page the GIF isn't shown as a plain `<img>` (that can't pause):
`AnimPlayer` in `index.html` decodes the same file and draws it on a canvas.
Tap the court to pause or play, ⟲ starts over, the bar scrubs (dragging it
pauses on that moment), and 1×/½× slows it down. If decoding ever fails, the
ordinary looping GIF stays. Nothing changes in `make-plays.py`.

`make-plays.py` holds the choreography: start spots for 1-5 (feet on a half
court, basket at the top), who has the ball, and timed passes, cuts,
dribbles and shots, plus the captions shown under the court. A long play can
clear its arrows between phases (`clear`) and draw its still diagram from a
later phase (`diagram_from`), or stop its arrows after the first phase
(`diagram_until`). Plays can share their phases: the offense
layers build on each other, so Layer 3 reuses the Pass and Cut events
(`PASS_AND_CUT`) and Layers 1–3 reuses those plus the dribble at
(`DRIBBLE_AT`). Play names follow Rick Torbett's official layer numbers
(1 Pass & Cut, 2 Laker cut, 3 Dribble At, 4 Circle Movement, 5 Post slides,
7 Pin & Skip, 13 Post pass & X cut, 18 Press break).
Each "Alternate" play reuses its layer's phases and changes
only the finish. A defender can be sent to help, or to sink into the lane,
and then recover late (`"guard"`), which is how the kick-out and skip plays
show why the shooter is open. A play can run several short possessions
back to back in one GIF (`"parts"`, used where a layer has two reads), and
the press break plays full court against man pressure (`"press"`,
`"depth": 60`). Offense is circled
numbers; the defense (squares with an X) is placed automatically by Pack Line
rules, or set `"defense": False`. To add a play, add its choreography there
and its words to `PLAYS` with the same id, then run the script.

Filters: All, Offense, Transition (Race & Space; `side:"transition"`),
Defense, BLOB (baseline out of bounds; a play with `side:"blob"`) and SLOB
(sideline out of bounds; `side:"slob"`). Transition plays draw the full
court (`"depth": 94`, attacking `"hoop": (25, 88.75)`), and their defenders
start where they were and run back at a set speed after a short delay
(`"chase"`), so the GIF shows our runners beating them down the floor.

Defense plays flip the drawing (`"us_on_defense"`): we're the numbered
circles and the offense is the squares. With `"pack": True` our five are
placed by the Pack Line page's rules, by how many passes away each man is,
and each defender wears a tag for his job right now (On Ball, 1 Away,
2 Away, Cutter, Help). `"show_pack"` draws the pack line. A zone or trap
can be scripted instead (`"zone"` start spots plus `"dmove"` events), as in
the Half-Court Trap Breaker. Our own Half-Court Trap also uses `"roles"`
(fixed job tags like Chaser and Wing, with `"tag"` events for TRAP) and a
`"steal"` event that sends the ball to one of our defenders. A play can also
play slower (`"slow": 1.15` is 15% slower than normal) and freeze for a
moment after every catch (`"hold_after_pass": 1.0`, in seconds). BLOB plays
show the out-of-bounds strip behind the baseline (`"oob"` in make-plays.py),
SLOB plays show it down the left sideline (`"oob_side"`) and show more of the
floor (`"depth"`, up to half court). Both draw screens as a line ending in a
T, let a screened or sealed defender trail behind (`"beat"`), and play the
defense tighter (`"sag"`, and `"reach"` to keep each defender within a few
feet of his man). A play can credit where it came from with
`source:{ label, url }`.

The bottom bar is Schedule, Plays, Offense (the Read & React page) and Menu.
The Menu is grouped by `MENU_GROUPS`: Learn (Basketball Philosophy, Pack Line
Defense, Defensive Levels, Transition Defense, Practice), Team (Players,
Coaches, Team Stats) and League (the two league pages). Each entry in
`MENU_PAGES` names its `group`.

## League pages

Menu → League Directors Meeting and League Rules are the AAO NWA League's
Fall 2026–27 directors meeting deck and league rules, transcribed word for
word into `LEAGUE_MEETING_MD` and `LEAGUE_RULES_MD`. The meeting's weekend
list and season schedule graphic are tables built from `LEAGUE_WEEKENDS` and
`LEAGUE_GRAPHIC`. The source PDFs are not committed. Past Seasons is off the
Menu until there is a past season; add it back to `MENU_PAGES` then.

## Back and forward

Every page change (tab, play, practice plan, box score…) is a real browser
history entry, written by `navSync()` at the end of `render()`. Safari's own
edge swipe and Android's back gesture therefore walk through the hub, a
reload stays on the page you were on, and back returns you to where you'd
scrolled. The home-screen app on iPhone has no browser swipe, so there the
hub runs its own: drag from the left edge to go back, from the right edge to
go forward. Segmented tabs (Plans/Drills, box score Stats/Plays) don't stack
entries.

## Access code

The landing screen asks for a 4-digit code. It is a deterrent, not security —
the code sits in `index.html` and asset files can be fetched directly. Don't
put anything sensitive behind it.
