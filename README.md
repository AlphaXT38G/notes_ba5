# Notes BA5

LaTeX notes for the BA5 IN semester at EPFL.

**Read online: https://alphaxt38g.github.io/notes_ba5/**

## Build

```bash
pip install -r requirements.txt  # once: the notes engine
notes-engine                    # compile everything -> dist/ + dist/index.html
notes-engine compsec nummet     # only some subjects
notes-engine --index-only       # regenerate dist/index.html without compiling
python -m http.server 8765 --directory dist   # preview at http://localhost:8765/
```

`dist/` is generated, never edit it by hand. The build and the index page are the
[notes engine](https://github.com/AlphaXT38G/notes-engine), shared with the other semesters. This
repository pins its version (`requirements.txt` and `.github/workflows/pages.yml`); the title,
subtitle and other settings of the site are in `site.json`.

**Contributing** (humans and AI agents alike): read [`AGENTS.md`](AGENTS.md) first. It
explains this repository's layout and the LaTeX conventions; how the page is built, how to add a
screen to it and the code conventions are in the engine's `AGENTS.md`.

## Adding / editing a subject

Subjects, their display names and exams live in [`subjects.json`](subjects.json). Start `"exam"` with the
date, in English (`"18 January 2027, 15:15 (2 hours)"`): the page puts the next exam first, and moves a course
down once its exam has passed.
Put `course.tex` / `cheatsheet.tex` in `<id>/` and rebuild; the page updates itself.

Every standalone `.tex` in `<id>/` and its subfolders (those with a `\documentclass`) is
compiled, and PDFs without a matching `.tex` (e.g. `cheatsheets/*.pdf`) are copied
as is. A course can be split into one file per lecture: `course.tex` then `\input`s
chapters with no `\documentclass` (compsec's `week/01.tex`, `02.tex`, ...; swent's
`weeks/week1a.tex`, ...). For some subjects the build also turns each week into its own PDF
(`week/NN.pdf`, from a generated `_weekNN.tex`, git-ignored); compsec opts out
(`"week_pdfs": false`), since those PDFs would repeat the course notes. compsec also has
`course2.tex` ("Course notes, explained"): the same course with simple explanations, an exam
recap per chapter and a tree of the access control models. elec's course notes
(`course.tex`) are the whole electronics course explained in French from the commented
slides, with the slides' diagrams, "goat" explanations, a recap per lecture and a final exam
recap. comecma (Comportement mécanique des matériaux) is written the same way, in French, from
the slides of each chapter, with weekly notes in `comecma/week/` that end with a recap for the
exam.

On the page, the course notes come first, then two collapsible sections: weekly notes (PDFs named `weekNN` in a `notes/` folder, or the per-week PDFs above, with a semester progress bar) and every other
PDF, grouped by folder. Dates come from the last commit touching each document,
and documents changed in the last 4 days get a "New" badge (the site is rebuilt
every day, so the badges expire even without a push).

Optional keys per subject in `subjects.json`:

- `"weeks"`: length of the progress bar (default 14)
- `"week_pdfs"`: `false` to not build one PDF per week from the chapters of `course.tex` (default true)
- `"color"`: accent colour of the subject card (default: taken from a palette)

The page also has a search field, a light/dark toggle and a flame mode 🔥. It works
on phones too, including older Android browsers.
The search looks at the names of the subjects and documents, and **inside the documents**:
type `MAC` and every document that talks about MAC shows up, with how many times and
extracts of its best pages (click one to open the PDF at that page). Accents do not matter,
a word with a capital matches that case only (`MAC` is the acronym, `mac` also finds
"machine"), and `"quoted words"` are searched as one phrase.
A **Names / Previews** switch shows every document as a small thumbnail of its
first page instead (for course notes, the first page after the table of contents); a
document alone in its list, like the course notes, takes the whole row with its pages,
size and date beside it.
The thumbnails and the text of the documents are made by `pdftoppm` and `pdftotext`
(poppler); without them, the build still works and the page shows names only and
searches the names only.

In the bottom left corner, a vintage cassette deck 📼 plays music while you read, with
VU meters, a tape counter and real keys (▶❚❚, ◀◀ / ▶▶ wind 30 s). Its station key
goes through the bands: lofi mixes, the music of the screens (jazz
bar, late night, metal show, epic finale, Christmas, Halloween, sakura) and Radio Impuls and Hit Radio Maroc live. ⏏, or the
next tape leaning behind the deck, puts in the next tape of the band. It never starts
by itself, and only shows during the day.
YouTube ads stay silent: only the music is heard, and a tape you come back to plays on
where it was, without a new ad.

From **21:30 to 01:00** the page turns into a jazz bar 🎷 (neon title, smoke,
floating notes) and plays background jazz, one track after the other: noir jazz ("Just One
More Drink", "Whispers & Jazz") and electro swing. The music of the screens comes from the
[notes-musics](https://github.com/AlphaXT38G/notes-musics) repository. It starts by
itself; browsers only allow sound after a click, so until the page has had one it
plays muted and the sound comes on at the first click or key press. The turntable in
the bottom left corner plays / pauses it, and so does the space bar, on every screen
(anywhere but in the search field). The other records wait in their sleeves, fanned out
behind the turntable: click one to put it on.

Jazz plays until 00:45, then the bar closes until 01:00 (darker light, the neon goes
out letter by letter, then the bartender, a Gigachad, comes over the whole screen, life-size
behind his bar, under a swinging lamp: he taps the desk bell for last call, tells you the bar is closing and
shows a chalkboard counting down to 01:00; "Good night" sends him away). At **01:00:00** a metal
song takes over for 1 min 51 s 🤘: chrome title, red light pulsing on the beat,
headbanging cards and an equalizer, plus effects drawn on a canvas: branching
lightning with sparks, physics-driven metal chains hanging in the margins, a curtain
of fire and chrome skulls / Flying V guitars / horns thrown across the page. A
guitar amp replaces the turntable and plays a cover of the Master of Puppets solo
three times in a row (it shows which play is on); the show ends with the third. Each change of style is animated (a warm fade into the
jazz bar, a slam into the metal show, a slow hush into the calm night, a soft fade
back to the day) in browsers that support view transitions.

After the show, from **01:01:51 to 05:30**, the night goes quiet 🌙: a calm blue
night with the moon as it really is tonight (its phase computed from the true new
moons), twinkling stars, a shooting star now and then, fireflies, mist drifting
over dark hills, and the sounds of a forest at night ("Mystical Forest"), a
little quieter than the other music. From 04:45 the dawn rises from the
horizon, the forest quietens and the first birds sing. A firefly jar in the bottom
left corner pauses / resumes the sounds. The epic finale and Christmas nights come
before it.

10 seconds before a metal show ends, a **"More epicness ?"** medallion rises, forged in
blue fire (a turning ring of runes, light rays, sparks). Click it and it counts down; in
the last seconds of the show the room goes dark, a huge rune circle and pillars of light
rise, the medallion implodes and bursts in a white flash and a shock wave right as the
song ends, with a whoosh and a boom. Instead of going back to the day, the page turns into
an epic fantasy finale ⚔️:
a blue and violet night with an aurora, realistic blue fire, embers, floating arcane
lights and a rune circle. In the bottom left corner, a little pixel art painting, ray-traced
live: a knight playing the lute, his back against a mossy boulder, by a campfire whose
light and shadows play on his armour. He plays Two Steps From Hell, then Dragonborn
(Skyrim), its title lettered in pixels in a corner of the painting. Click him to pause (he
dozes off); the next song waits on an old parchment leaning behind the painting: click it (or
the fire) to change the song, and watch the fire burst into the new song's
colours (blue and arcane, or red under a starry night, with a dragon crossing the moon). It lasts
until you type `kamelot` (see below), which brings back the usual look for the time of day
(day, the calm night after the show, or the jazz bar at night), or another of the codes below.

From **December 1 to January 3** Christmas replaces the day, the jazz bar and the
calm night: a
Christmas day from 06:00 to 18:00 and a Christmas night from 18:00 to 06:00. A
garland across the top (lit at night), falling snow,
big snowy mountains, a decorated tree with gifts, a snowman companion beside the
courses, a countdown to Christmas in the subtitle, and Christmas music on a
Christmas turntable: Jingle Bell Rock or Lofi Girl's Christmas mix from YouTube (the
other record waits in its sleeve behind the turntable: click it to swap them), or
paused. At night the moon rises, chalets light up on the mountains, the tree lights
play changing patterns and Santa's sleigh crosses the sky now and then. Look closely
at the ornaments of the tree, under it, and along the garland. And play with the
snowman: his hat, his carrot nose, tickle him, warm him up, play his buttons (and spam
the lowest one, if you want a bad time)... but not too much, he throws snowballs. The
metal show at 01:00 and the easter eggs still happen.

From **October 25 to November 1** Halloween takes over, day and night alike, darker at
night: Dracula's gothic castle on its crag behind the courses (spires, gargoyles, flying
buttresses, its windows lit at night, a vampire passing behind the great one), a
graveyard with a dead tree, drifting mist, falling leaves and bats; by day an
orange haze and a giant pale moon risen behind the hills, at night the same giant moon, full, warm and golden, under a purple sky full of stars, with shooting stars and some lightning, and a
werewolf walking the far hill now and then to howl at the moon, and a witch on her broom
crossing the sky with a trail of magic. The scene has depth: its planes slide as the pointer moves
and the page scrolls. The wind blows in gusts (the tree bends, the leaves fly across), banners
ripple on the towers, smoke rises from a chimney, crows circle the keep and, at night, a light
walks from window to window. On the hills, a scarecrow with a pumpkin head, a swinging lantern, an
open grave, a crypt glowing green, will-o'-wisps, and a hand that rises from the earth now and then. Four candles burn on the
search bar and the Previews button, their wax running over them, and really melt (their height is
remembered from one visit to the next): blow them out and light them again. Carve and light
the whole pile of pumpkins in the corner, hunt the bats, poke the big spider in its web (not too often: it spits, and some of its webs stay on your screen until you cut them with a swipe),
watch the ghosts wandering (a lady in white, a monk with his lantern, a shrouded one), wake the
gargoyles of the castle, watch its windows (someone appears in them, and leads elsewhere),
find the firefly jar...
and beware: something may jump at you, rarely (or right away, if you type `candy`). The music (Lofi Girl's Halloween mixes, a spooky
lofi radio and an autumn village ambience) plays on a pumpkin cocotte that simmers while it
plays; the other tracks wait beside it as potions in flasks: pour one into the pot to cook the
next music (shaken, poured, the empty flask thrown in after it, and the smoke that rises takes a
spooky shape).

Add `?screen=evening`, `?screen=closing`, `?screen=metal`, `?screen=epic`, `?screen=calm`,
`?screen=christmas`, `?screen=christmas-night`, `?screen=halloween` or
`?screen=halloween-night` (or `1` / `0`) to the URL to force a screen (or the day) at any
time.

It hides nine easter eggs: a surprise banner that shows up on some visits,
something that happens when you type the Konami code (↑↑↓↓←→←→BA), the metal
takeover at any time of day if you click the flame button 20 times within a minute,
Christmas at any time of the year if you type `yeti` (outside the Christmas
period, type it again on a Christmas screen to leave; in the jazz bar, it brings
Christmas back), Halloween at any time of the year if you type `boo` (type it again to
leave), and the jazz bar at any time
if you type `armstrong` (type it again in the bar to go back to the screen of the
moment: the day, the calm night, the bar at bar time, Christmas in December or Halloween
at the end of October), and the
calm night at any time if you type `peace` (type it again to leave), and the epic finale
at any time if you type `kamelot` (type it again to leave). And if it all gets
too much, type `normal`: the plain page comes back, whatever is on (type it again to
let the clock decide). Every code works on every screen, the shows included (typed during
one, it ends it), and can be typed anywhere on the page or, on a phone, in the search
field followed by Enter (or the keyboard's 🔍 key).
