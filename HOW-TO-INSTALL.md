# Getting Nous onto your iPad

Nous is a workbench for reading the Scriptures closely in their own languages —
Greek and Hebrew — laying them out as flow diagrams and marking them up with a
Pencil.

There is no App Store build — that needs Xcode, a paid developer account and a
native rewrite. What you can have today is an **installable web app**: a real
icon on your Home Screen, full screen with no Safari chrome, working offline,
with your books and diagrams stored on the device.

Pick one of the three routes below. **Route 1 is the one to use.**

---

## Route 1 — Netlify Drop (recommended, ~2 minutes, no account)

Gives you a permanent URL, proper storage, and offline support.

1. On your Mac, go to **https://app.netlify.com/drop**
2. Drag the whole **`nous-app` folder** onto the page. Don't unzip anything
   into it or drag the files individually — drag the folder itself.
3. Wait a few seconds. You get a URL like
   `https://cheerful-marzipan-7f3a91.netlify.app`
4. On your iPad, open that URL in **Safari**.
5. Tap the **Share** button (square with an arrow), scroll down, tap
   **Add to Home Screen**, then **Add**.
6. Launch it from the Home Screen icon. It now runs full screen and works with
   no internet.

**A blurred top row on iPadOS 26.** iPadOS 26 lays a soft blur over the top of
every Home Screen web app, reaching below the status bar, unless the app's top
bar is pinned in place. From 2026-12-02a the Nous top bar is pinned, and the
row should be sharp again. If it is still blurred after the update has loaded
(force-quit it and open it again first), iPadOS may be holding on to settings
from the day it was installed, and the cure is to delete the Home Screen icon
and add it again. **Before you do that, make sure your work is safe:** a Home
Screen app keeps its own storage, and deleting the icon deletes it. Sync first
(the dot beside ⋯ is green when everything is up), or use ⋯ → Save a copy as a
file — then reinstall, and sync or open the copy to bring it back.

The free tier is fine for this and the site stays up. Anyone with the URL can
reach it, so don't treat it as private. If you want it private, make a free
Netlify account and the same drop page will let you password-protect it.

**Then load the Scriptures once.** On the welcome page, tap **Install the New
Testament** and **Install the Old Testament**. Nous fetches them itself — the
SBL Greek New Testament with MorphGNT parsing, and the Westminster Leningrad
Codex with Open Scriptures morphology — and keeps them on the device from then
on. The Old Testament is roughly four times the size and takes a few minutes.

If you would rather do it by hand, tap **⋯ → Files** and drop in MorphGNT
`.txt` files, the SBLGNT repository `.zip`, or OSIS `.xml` files from
`openscriptures/morphhb`.

---

## Route 2 — GitHub Pages (permanent, needs a free GitHub account)

Better if you want to keep editing it or keep it long-term.

1. Create a new repository on GitHub, e.g. `greekexegesis`.
2. Upload the contents of `nous-app` (the files, not the folder) to the root.
3. **Settings → Pages → Source: Deploy from a branch → main → / (root)** → Save.
4. After a minute the site is at `https://<your-username>.github.io/<repo>/`
5. Open on iPad in Safari → Share → **Add to Home Screen**.

---

## Route 3 — No hosting at all (quickest, but limited)

1. AirDrop `index.html` from your Mac to your iPad.
2. Open it from **Files**. It works and you can diagram straight away.

The catch: files opened this way have no proper web origin, so **Safari may
refuse to store anything**. Your work might not survive closing the tab, and
"Add to Home Screen" is generally unavailable. Fine for a look, not for real
work. If you go this way, use **⋯ → Save a copy as a file…** often.

---

## Starting again on something

Under **⋯** there is one way to clear your work, at three scopes: **this
passage**, **this book**, or **every book**. It removes the lines, ink,
colours, symbols, arrows, section breaks, notes and your own English — never
the text itself.

Nothing it removes is actually thrown away. A copy goes into a bin that keeps
ten days of them: **What I have removed…** lists them with what each one held,
and **Bring it back** puts it where it was. A restore only ever adds, so
anything you have done since is kept. The bin syncs like everything else, so a
slip on the iPad can be undone on the Mac.

This replaced four separate buttons — reset the line structure, clear the ink,
remove the section breaks, forget everything — each of which destroyed a
different slice of the work with no way back.

## Keeping your work safe

The app stores everything on the device in IndexedDB. That is durable for an
installed Home Screen app, but it is still one device with no backup.

### If the two devices fall out of step

The dot beside **Sync** in the header tells the truth about it. Green means
everything on this device is also on the other one. **Red means it is not** —
either a push was refused or the repository answered with an out-of-date copy —
and the line under **⋯ → Sync** says which book and why. Nous keeps trying on
its own; leaving the app open for a few seconds is usually all it needs.

It used to say "Everything matches" in both of those cases, which is how a
morning's work could sit on one device looking as though it were on both.

- **⋯ → Save a copy as a file…** exports a single `nous-workspace.json`
  containing every book and every diagram.
- Dropping that file back onto the app restores everything.
- Put it in iCloud Drive and you can move between iPad and Mac.

Do this before anything you'd hate to lose.

---

## Updating to a newer version

Route 1: drag the new folder onto Netlify Drop again — it replaces the site.
Route 2: replace the files in the repo.

The service worker caches the app, so after an update **force-quit the Home
Screen app and reopen it** (swipe up from the bottom and flick it away). Your
saved books and diagrams are untouched by updates.

---

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The entire app — all the code, in one file |
| `icons.json` | The symbol library: 4,180 drawings, fetched only if you open it |
| `manifest.webmanifest` | Makes it installable, sets name and icon |
| `sw.js` | Service worker; caches the app so it runs offline |
| `icon-*.png` | Home Screen icons |

`icons.json` has to sit beside `index.html`. Upload the whole folder and it
will.

---

## If you later want a real App Store app

The technical spec covers this. Short version: a
native iPadOS rewrite in SwiftUI + PencilKit, roughly 3–4 months part-time,
needing a Mac with Xcode and a $99/year Apple Developer account. The reason to
do it is ink quality — PencilKit's ~9ms latency, tilt and pressure against
Safari's ~40–80ms. Everything else you already have here.

## Showing somebody how to use it

The first time Nous is opened on a device it offers a short tour: it dims the
page and points at each control in turn with a sentence about what it is for.
It appears once and never again, and it can be skipped at any point.

Both parts can be run again whenever you like, from **⋯**:

- **Show me around** — the tour of the controls.
- **Walk me through a passage** — a worked example. It takes 2 Corinthians
  4:7-12 and diagrams it in front of you: breaking it into propositions,
  highlighting the conjunctions, underlining the finite verbs, naming the
  movements and writing the big idea, saying why at each step. It runs on a
  scratch copy of the passage, so your own work on 2 Corinthians is never
  opened and never altered, and the copy is thrown away at the end.

The worked example needs the Greek New Testament installed. The **Key** button
in the header remains the full reference for every feature.

## The symbols

A hundred and two sit on the rail. Behind **＋ Library**, at the foot of it, are the
other four thousand: scroll or search, tap one to put it on your rail, tap it
again to take it off. Anything you pick is copied onto the rail and syncs with
the rest of your work, so it does not depend on the library afterwards.

One group behaves differently on purpose: **Above the word** — two little
arrows, a small **of**, and a small **to/for**. These are set small and solid in
the gap *above* the word instead of lying over it, the way you would pencil a
note over a line of text: an arrow back to what a word governs, **of** over a
genitive, **to/for** over a dative.

Hold any symbol down for a small menu — **pin to the top**, or **hide**. The
pinned strip is yours to arrange: tap **arrange** and drag them into whatever
order you want. That order syncs too.

**The library is a separate five-megabyte file**, `icons.json`, because it is
wanted perhaps once a month and there is no sense carrying it on every launch.
It is fetched the first time you open the sheet and then kept for good — so
open it once while you have a connection, and it works offline from then on.
A new version of the app does not throw it away.

The pictorial symbols come from [game-icons.net](https://game-icons.net), by
Lorc, Delapouite, Skoll, Caro Asercion, Viscious Speed, sbed and thirty others,
used under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The credit
is in the app under **Key → Symbols**, which is what that licence asks for;
leave it there.

The structural ones — contrast, repetition, therefore, prohibition and so on —
were drawn for Nous.

## Writing your own English

Tap a **verse number** in the margin. The whole verse is laid out above a
field; say it in your own words and it appears out to the right of the page,
level with that verse. **Enter** takes you to the next verse, so you can work
straight down the passage. Dictation and Scribble both work, as they do in a
note.

Read down the right-hand side and you have the passage in your own English —
which is the point of writing one. A verse number you have translated is
underlined; tapping your English opens it again to reword.

**Select a phrase and write about it.** Drag across a run of words inside one
verse and the inspector shows the phrase with somewhere to write a note about
it. There is no parsing — a phrase has no lemma and no morphology — so that is
put away. Every word under the note is marked, not just the first.

This is only offered for a run that really is contiguous and inside one verse.
A lemma lit up across the passage, or a box dragged over words from three
different lines, has no phrase to be a note about, and filing one against a span
you never chose would be worse than not offering it.

The note is anchored to the two words at its ends, so re-splitting the lines
under it leaves it exactly where it was. It syncs, merges, goes in the bin,
turns up in the sermon outline and appears in the Sermon Builder as a card — the
same as a note on a word or a verse.

**Tapping a verse number offers two things.** *Your English* for the verse, and
a *Note* about it — two tabs, because neither is obviously the one you meant.
Each keeps its own text, and a small dot on a tab says it already has something
on it. On the page a verse number is underlined when it has English and carries
a dot when it has a note, so one with both says so.

In the translation, Enter moves on to the next verse: the moment a translation
takes paragraphs it has stopped being a translation and started being a
manuscript. A note is allowed paragraphs, so there Enter is just Enter. Reopen a
verse that has only one of the two and it opens on that one.

It disturbs nothing. Not a word of the Greek moves to make room: the text wraps
where it always did and only the page gets wider. It goes into the sermon
outline under each heading, above the diagram — the English is the passage, the
diagram is the working.

## The Sermon Builder

A second tab on every passage. The exegesis tab is the working; this one is the
sermon.

**Three tabs** across the top: the text in its own language, the text in
English, and the Sermon Builder — in the order you work in. Tapping a language
keeps the passage you are on; if there is no English for it yet, you are asked
for it there and then. A pasted text is a **chapter**, so the English tab looks
for the English of the chapter you are standing in: 2 Corinthians 9 pasted does
not answer for 2 Corinthians 10, and on chapter 10 you are asked for chapter 10
rather than being moved to chapter 9.

**The spine**, down the left, is the sermon in the order it runs. The **big
idea** and the **aim** are pinned at its head — the big idea has moved off the
exegesis page, because it is not exegesis — and under them the **introduction**,
your **headings**, and the **conclusion**. The headings arrive on their own from
the section breaks you have already made, in the order they stand in the text,
and rename themselves when you rename them there. **Headings are written in, not read out.** One that came from a section break
writes back to that break, because it *is* that break — rename it here and it
is renamed in the text.

**Each one carries its verses**, beside it: *(vv.5-8)*, *(v.6)*, or
*(14:2-15:6)* when it runs over a chapter. When the passage itself runs over a
chapter, every heading names its chapter — *(13:1-10)*, *(13:6)* — so you never
have to work out which one it means. Where a break falls partway through a
verse, the halves are lettered: *(vv.14-16a)* and then *(vv.16b-22)*; a verse
cut twice has an *a*, *b* and *c*. A heading covers everything under
it, its subheadings included; a subheading covers its own. They are worked out
from the text, so they follow your section breaks as you move them, and they
are not part of the heading's name — renaming it leaves them alone.

**They can be corrected.** Tap the verses and type: what you type is kept with
that heading, synced with the rest of your work, and shown a shade darker so
you can tell it from the worked-out ones. Clear it and the worked-out verses
come back. A heading of the sermon's own starts with none, and you can give it
some the same way.

**The spine can be widened** for long headings: drag its right-hand edge (the
short bar halfway down, between the spine and the board). It goes from 220px
to six-tenths of the screen, and keeps the width you choose. A double tap on
the edge puts it back.

**＋ a heading of your own** adds one that belongs only to the sermon: an
introduction that needs two movements, a turn the preaching makes that the text
does not. It has nothing to be a section break of, so it lives on the board, is
set in italic in a different colour so you can see at a glance which headings
came from the passage, and moves up and down the spine with the arrows beside
it. It is numbered with the rest, because it is a heading like any other, and
it goes into the Word document in its place. Remove it and anything attached
comes back to the board. Add as many as you like: each new one goes at the
end of the spine, and you move it from there. (Before 2026-12-23b a second one
was made but never shown when the last thing on the spine was already a
heading of your own; those now appear, and you can remove any you don’t want.)

**A board you open for the first time is not quite empty.** Two cards are
waiting — *Big image / illustration* and *Key verse(s)* — the things asked for
in nearly every sermon and most easily forgotten. They are ordinary cards:
rename them, move them, throw them away. Once a board has been opened they are
never laid out again, so one you threw away does not come back.

**Everything else is a card.** Tap ＋ a card, or take one out of the tray at the
foot. A card holds as much as you write on it and grows to fit. Tap its kind to
cycle it — idea, quote, person, illustration, question, text — which is a hint,
never a slot you must fill.

Pull the **side** to set how wide a card is and let the writing find its own
height — a card made wider needs fewer lines, and holding its old height would
leave a band of blank paper under the last word. Pull the **corner** to set
both. The height you
drag it to is a **minimum**, never a maximum: write past it and the card grows
anyway, because a card that hides the end of a sentence is worse than a card
that is the wrong size. Tap the corner without dragging and it goes back to
fitting its writing. Attached to a heading it takes the width of the spine, and
remembers its own for when you pull it off again.

**A picture and a link go on a card**, beside whatever it says — a quote with
the page it came from, an illustration with the photograph. The two small
buttons in a card's header do each, or **drag a JPEG straight onto the card**.
Drop one on the bare board and it arrives as a card of its own, where you
dropped it; drag an address out of a browser's address bar and it does the same.

**Or paste it.** A picture pasted into a card — a screenshot, a photo copied
from Photos or a web page — goes on that card; pasted anywhere else on the
Builder it arrives as a card of its own. An address pasted onto the board
becomes a card carrying it, with its preview; any other writing pasted onto
the board becomes an idea card. Paste a YouTube or Vimeo address into a card
and its preview is up at once, not when you tap away. Writing pasted into a
box is the box's, exactly as before.

**A card that is only a picture looks like a picture.** With nothing written on
it, the border, the background and the kind chip go, and you are left with the
image alone — rounded, with a soft shadow under it. The controls come back the
moment you tap it, and the ✎ among them opens a writing box if you want one.
It is the same card underneath: it drags, attaches to a heading, resizes and
syncs like any other. A preview of a video carries a play mark, so a still from
a video reads as one.

Tapping a picture no longer removes it — that was a deletion sitting under your
finger. The ⊘ button in the header does it.

Pictures are re-drawn at a size that suits a card before they are stored,
because the whole document goes to your repository on every sync and a
four-megabyte photograph would be four megabytes of sync for something shown two
hundred pixels wide. A PNG stays a PNG; anything else becomes a JPEG. Tap a
picture to take it off.

Nous cannot show a **PDF** — rendering one needs a PDF engine, and Nous is a
single file that has to work on a plane. Export the page you want as a PNG or
JPEG, or put a link to the file on the card.

**Addresses you write are live.** A card shows what is written on it as ordinary
text with every address in it tappable, and turns into a writing box the moment
you tap it. A bare host counts as an address only when there is a path after it,
so `ccel.org/calvin` is a link and `Rom. 8` is not. The first address on a card
becomes the card's own link, unless you have set one yourself.

**A link to a picture or a video shows one.** Nous has no server and cannot
fetch a page to read its preview tags, so a preview is only offered where the
picture can be worked out from the address itself: an address that *is* a
picture, and YouTube or Vimeo, whose thumbnails have a predictable name.
Anything else gets the link and no pretence of a preview. Previews come off the
network, so they are blank offline.

The last turn of the chip is **one you name yourself**: nine names cover most
of it and none of them covers everything.

**A note card arrives as what it is anchored to**: *Vocabulary* for a note on a
word, *Phrase* for one on a run of words, *Verse* for one on a whole verse. That
is where it starts, not what it is stuck as — tap the chip and it moves on like
any other card, and what you call it stands. A vocabulary note that turns out to
be the illustration should be able to say so.

**A note you wrote on a word or a verse is already a card.** It appears on the board on its
own, saying which word it was written on. It is not a copy: writing on the card
writes the note, writing the note writes the card, and removing the card removes
the note from the word or verse as well. A note out in the context belongs to that
passage, not this one, so it stays where it is.

A card is in exactly one of two states. **Loose**, lying where you dropped it,
still being played with. Or **attached**, dragged onto a slot on the spine,
which means it belongs to that part of the sermon. That is the whole of the
structure: where you put a card is the only thing that decides what it means.
Delete a heading in the exegesis and anything attached to it comes back to the
board rather than going with it.

**The tray** holds what the exegesis has to offer — any verse you have
translated, any link or cross-reference you have drawn, and the people who will
actually be in the room. Nothing is poured in; you drag out what you want,
because most of a marked-up passage is working rather than material.

**Ask me something** deals one question from one of the seven lenses: salvation
history, Christ, the non-Christian, the Christian, the local church, the public
square, worldview. Answer it on the card or flick it away and deal another. The
lens is marked on the card for one reason only — so **What haven't I touched?**
can tell you which lenses have nothing answered against them. It says so in a
line across the top of the board that stays until you put it away, because it is
a list you work through rather than a notice you acknowledge: untouched lenses,
headings with nothing attached, no illustration, no aim. That is the grid's
real work, coverage, without a cell to fill. It drifts towards whatever you have
neglected without ever saying so.

**The outline comes out of this tab now**, not from the settings panel. Big
idea, aim, introduction, each heading with your English, its diagram and
whatever you attached to it, then the conclusion. Loose cards do not go in —
that is what loose means. On the way out it says in one line what it notices:
untouched lenses, headings with nothing attached, no illustration, no aim. It
never blocks and never nags.

**Hand this to Claude…** copies the board out as text. Nous has no AI in it,
which is why it works on a plane and costs nothing to run, so the thinking
happens where your congregation record already lives: paste it into a
conversation, paste the cards that come back into the lower box, and they land
on the board loose, for you to place.

Everything here lives in the book's own document, so it syncs between your
devices, merges card by card, undoes, and goes in the ten-day bin exactly as
your ink does.

## Working on an English passage

**Settings → Paste a passage in English.** Give it a name, say which verse it
starts at, paste the text, and it becomes a book like any other — it appears in
the book menu under *Pasted in English*, in the passage picker, and it is kept
with the rest of your corpus so it is still there next time.

**Tie it to the book it came from** and a button beside the tabs puts the two
one tap apart at the same chapter and verse — *Greek* or *Hebrew* from the
English, *English* from the other side. Which book it belongs to is **chosen**
rather than guessed: the name suggests one and you can accept it, but a switch
that silently took you to the wrong book would be worse than no switch at all.
If the pasted side does not cover the verses you are on, it says so and shows
you all of it.

**Settings → Edit the pasted passage on screen** opens it again with the text as
you pasted it, and is also where you **remove** one. Removing takes the text
and the work on it together, and both go into the bin for ten days — bring it
back and the passage returns whole, text, marks and all. The button sits apart
from the one that saves, so the two are never confused under a thumb. Fixing a typo moves nothing. Adding or removing a *word* shifts
everything after it in that verse, and the marks and notes on those words with
it, so you are told which verses are about to change and asked before anything
is written. Renaming it keeps the same passage: the key everything is filed
under does not move, so your work stays with it.

Then work on it exactly as you would the Greek: break and indent the lines,
mark and highlight the words, draw, lay down symbols, run arrows between them,
make section breaks, write notes on a word or a phrase or a verse, build the
sermon in the Builder, and export the Word document at the end.

**The outline is named after the passage**, the way you would write it:
*2 Corinthians 12vv1-13*, *Romans 1v18*, *Deuteronomy 4v7-5v2*, *Romans 8* for
a whole chapter. An English passage is named after the book it translates, and
one tied to no book loses its "(ESV)". It is only a suggestion — the save panel
on a Mac lets you change it on the way out.

**On the iPad it opens the share sheet**, so one tap on **Word** opens the
outline there and then (*Save to Files* is in the same sheet). A web app cannot
open Word on its own, on either device; on the Mac the file is saved or
downloaded as before, and you open it from there.

**It syncs, text and all.** Paste a passage on the iPad and it turns up on the
Mac with everything you have done on it. Each pasted passage's words go to the
sync repository in a file of their own, `nous/entext-….json`, beside the work
on it. Put a typo right on one device and the correction is what both keep;
remove it on one and it goes from the other, and is not sent back.

*Before build 2026-11-27a neither half of this was true.* The text stayed on
the device it was pasted on, and the work on an English page was never sent —
nor saved at all unless you went to another book before closing. Open the iPad
first after updating: that is where the passage is, and the first sync sends
it up.

**Verse numbers.** Paste the text with its numbers in it and they are read as
verse markers — but only when the number is the one that comes *next*. "To the
12 tribes" does not start verse 12. A number that carries its chapter, like
`8:1`, is never a guess and always starts a verse. Text with no numbers at all
is one verse, beginning where you said.

**What it has not got, it does not pretend to have.** There is no morphology and
no lexicon, so the inspector shows no parsing rows and no Accordance buttons.
Highlighting every occurrence of a word, and counting them, still work — in
English those are the useful ones — because a word's "lemma" there is simply the
word itself in lower case with its punctuation off.

**English pasted before English could be tied** (before late 2026) is put right
the first time 2026-12-23c opens it: a text named like a New Testament passage
("Mark 7:1-13") is tied to that book, and a heading line the paste had taken
for a verse ("Mark" as 1:1) is dropped. Your marks, ink and notes on it stay
where they were. An old copy of verses that another English text is already
tied to is left untied, so it can never stand in front of the one you work in;
remove it if you don't need it.

## Side by side, on a wide screen

⋯ → **Screen → Layout → Side by side** puts the **Greek** (or Hebrew), the
**English** and the **Sermon Builder** in a row, and you slide across between
them — with a trackpad, a swipe, or the tabs, which now take you to each one
instead of swapping. It is off unless you turn it on, and remembered once you
do; turning it off puts everything back as it was.

**The one you touch is the one you are working in.** Nous still has one
passage open at a time, and side by side does not pretend otherwise: the
Greek with its Sermon Builder is one, the English is the other. The side you
are not working in is shown exactly as you left it — you can scroll it and
read it — with a small tag at the top saying *tap to work here*. Tap it and it
is live; the side you left becomes the picture. The tools, the colours and
Undo always act on the live side.

- **The Sermon Builder belongs to the Greek**, because the sermon is preached
  from it. Working in the Builder makes the Greek live; working in the English
  shows the Builder as it was left.
- **Each side keeps its own Undo** while you are in the other, so going across
  to check the English does not cost you what you could take back. (If the
  passage changed in the meantime — a sync came in — that history is dropped
  rather than offered, because it would no longer fit.)
- **Change the passage** on either side and the other follows.
- **No English pasted** for the chapter? The English pane says so; tap it to
  paste one. Once it is pasted, or arrives from your other device, the pane
  shows it. (Before 2026-12-23a the "none yet" note stayed behind after
  pasting, so tapping the English pane kept asking you to paste a text that was
  already there.)

## Choosing a passage

**It opens where you left it** — the same book, the same passage, the same
tab — **at the top of the passage**. Before 2026-11-27a it remembered the book
but opened on the whole of it: the passage was being saved under the same name
as the tab, and the tab won. Before 2026-11-27b it also put back how far down
you had scrolled, which mostly meant opening partway down a passage; it no
longer does. Switching to Accordance and back without the app being closed
still leaves the page where it was.

**The Greek is always primary.** The box lists the Greek's (or the Hebrew's)
chapters and verses, and it always opens the Greek, whichever language you were
reading. The English follows it — beside it when side by side, or on the
English tab — showing as much of the same passage as has been pasted. (Until
2026-12-03d it kept you in English if you had been reading English; since a
pasted English is one chapter, a passage running on into the next chapter,
such as 2 Corinthians 12:14–13:13, opened the English and stopped at 12:21.)

**One box, and one way in.** Tap it and choose, left to right: the book, the
chapter, the verse it starts at, and the verse it ends at. Leave the end alone
and you get the whole chapter; tap one verse and nothing else and you get that
verse. It opens on the book and chapter you are already in, so the next few
verses are two taps away.

**A passage may run past the end of a chapter.** The *To* column carries on
into the chapters that follow, so 2 Corinthians 11:5–12:4 is there to be
chosen: one argument, one sermon, and the chapter break in the middle of it is
a later addition to the page rather than a seam in the letter. Verses in a
later chapter are listed with their chapter — *12:4*, not *4* — and the list
stops where the page does, since a passage too long to lay out would be dropped
back to the chapter it began in. A single chapter is still laid out whole,
however long it is.

**Which language you read it in is the tabs’ business, not the box’s.** Tap
**English** on a passage you have not pasted yet and you are asked for it there
and then — and asked for nothing else. Which book, which chapter, which verses
and what it is a translation of were all settled when you chose the passage, so
the sheet says *Paste John 1:1–18 in English* and gives you somewhere to paste.
It opens on the passage you asked it for, and the tabs then put the original
and the English one tap apart at the same place. Going somewhere else keeps the
language you are reading in where it can, and never opens a paste sheet you did
not ask for.

**A text that answers to no book** — a hymn, a creed, a paragraph of a
commentary — has its own way in at the foot of the passage box. That is the one
place that asks for a name, because a name is the one thing it cannot work
out.

Nothing is typed and nothing is spelled. The whole canon is listed, and the
books you have not installed are shown greyed out rather than left out — so a
missing book reads as a book to install, not as an app that has not heard of
Habakkuk.

## Lines, and indenting them

**A line is never folded.** A line is a clause, and a clause dropped onto a
second row looks like two lines when it is one — which is the single thing a
flow diagram exists to show. So a line too long for the page is given its own
width and the sheet grows to hold it, rather than losing its last word
underneath itself.

Drag the grip beside a line to step it right. It keeps its full width wherever
it starts. Everything that lives to the right of the text — your English, the
rules in the margin — moves out with it, and it all comes back when the indent
does.

There is one limit. Past about two and a half times the ordinary width a line
does wrap after all: the ink layer has a fixed number of pixels spread over the
area of the sheet, and a page six thousand wide would cost resolution
everywhere, including on the short lines. Split such a line with **Split/Join**
and both halves fit comfortably.

Hebrew does the same thing mirrored. It runs right to left from a right-hand
edge into a left margin that cannot move, so a long Hebrew line is given its
room by pushing that right-hand edge further out — every line shifts over and
the sheet grows on the right.

## Tidying up after the Pencil

**Settings → Drawing → Tidy up.** Off by default.

With it on, a highlight scribbled over some words becomes a clean highlight
*of* those words — the same thing you would get by selecting them and tapping a
colour, which means it travels when the lines are re-flowed and shows up in an
export. A stroke that crosses no words is left as ink.

Freehand pen lines are smoothed as you lift the Pencil: the tremor is averaged
out, the ends stay exactly where you put them, and the pressure is untouched.
This is smoothing, **not handwriting recognition** — your writing stays your
writing, just steadier. Turning handwriting into type is iPadOS's Scribble,
which already works in every box Nous asks you to write in.

## Drawing on the board

The Sermon Builder's board takes the same instruments as the page: the pen and
its nibs, straight lines and their weights, boxes, ovals, symbols, the
highlighter, the eraser. Pick one up and the board becomes something to draw on;
pick up **Move/Select** and it is a board of cards again.

Ink is anchored the way it is on the page. There, a stroke belongs to a word and
keeps its points relative to it, which is what lets you re-split the lines
without the ink sliding off — and every stroke belongs to one, the nearest,
however far out in the margin you draw it. That is what keeps a box drawn
beside 12:1–10 on 12:1–10. When the page is showing the verses either side
of the passage, faded, new ink belongs to the passage's own words, not to
theirs. (Until 2026-11-27a ink drawn far from the words belonged to nothing
and turned up on every passage of the book. From 2026-12-02a that old ink finds
its own passage by itself: it is shown only on the passage you were working on
when you drew it — told by the other ink of that sitting — and settles there
for good the first time that passage is open. Ink drawn in a sitting with
nothing else to go by stays as it was; nudge it once on the passage it belongs
to and it settles there.) Here, **a card is the word**: a stroke drawn near
one belongs to it and moves when you move it. Ink drawn well away from
everything is anchored to nothing and stays where you put it.

It is the board's ink, not the page's — two different surfaces with two
different sets of marks, drawn by the same code. It syncs, merges stroke by
stroke, and goes in the ten-day bin like everything else.

## Zooming

**Type a percentage** into the box in the header, or pinch. Pinching gets you
close; sometimes you want exactly 150%, or exactly back to 100. A number the
page cannot do is brought inside what it can, and says so.

Pinch to make the **page** bigger: the sheet of paper grows and the header, the
colour rail and the symbols stay exactly where they are and exactly the size
they were.

The browser's own pinch — the one that magnifies the whole window, rails and
all — is refused. It used to depend on how Nous happened to be launched: the
`user-scalable=no` in the page is ignored by Safari and honoured only in an
installed app, so in a browser tab a pinch could magnify the lot. It is now
turned down outright, and a pinch that starts in the margin beside the paper
zooms the page like any other.

## Getting about a long passage

Two fingers move the page, as they always did. On a passage several screens
tall that is a lot of gesturing, so on a tablet there is also a **bar between
the paper and the symbols**: drag the thumb, or tap anywhere on the track to go
there. The thumb is as long as the view is of the whole, so it also says where
you are.

It appears only where it is needed. On a desktop, where the window already has
a scrollbar you can take hold of with a mouse, Nous adds none — and that is
measured rather than assumed from the kind of device: a scrollbar that reserves
space in the layout is a real one, and one that reserves none is an overlay
that fades away. It also stays out of the Sermon Builder, which does its own
scrolling, and goes when there is nothing to scroll.

## Putting a word right

**Settings → Putting a word right.** Off by default, because a page where every
word is a text box is a page you cannot draw on.

A pasted passage comes in with the odd thing wrong: a stray bracket, two words
run together, a footnote letter that came along for the ride. With this on, a
tap on a word opens it for correction.

It is a **correction, not an edit**. Every mark, note, line and arrow on the
page is filed under where a word sits in its verse; a correction changes what a
word *reads* and not where it sits, so nothing on it moves. And it is stored as
a small list laid over the text rather than written into it — the text
underneath is never rewritten, and clearing a correction puts the original word
back.

## Colour

One row of colours, not two. Whether a colour goes down at full strength or
softened is the nib's business: pick the **Highlighter** from the Pen menu, or
select some words and tap a colour. The swatches preview which you will get.

**Forty colours, round the rainbow.** Each family — reds, oranges, yellows,
greens, blues and so on — fills two rows of the rail, lightest first, with the
browns and neutrals at the foot and any colours you mixed yourself after them.
(There were twenty until 2026-12-02a. Section breaks keep the colours they
had, including any coloured with a mix of your own.)

**Which colours are taken.** A swatch with a **box** round it is already used
somewhere in the passage on screen; a **dotted box**, only elsewhere in the
book. Everything counts — highlights, underlines and boxes on words, coloured
letters, ink of every kind, arrows, section breaks, a word lit wherever it
occurs — so a new kind of thing can be given a colour that does not already
mean something else. The key is under the swatches.

**Who the colour is for.** With words selected, a colour paints them. The
moment you reach for a different instrument — Line, Box, Pen, a symbol — a
colour is for that instrument instead, and the words you had selected are left
exactly as you coloured them. Touch a word again and it is yours to colour
again.

The selection itself is not thrown away when you change tools, because it is
still doing a job: tap a word inside it with the Line tool and the whole
selection is underlined at once. What colour that line should be is a different
question from which words it goes under.

## Links and cross-references

Both open a sheet with a field big enough to write in with a Pencil, and a
**Choose…** button beside it: three scrollable columns — book, chapter, verse.
The sheet fills the bottom half of the screen, which is where your hand is.
What the picker offers comes out of the books actually installed on this
device, so it can never offer you Philippians 5. A book you have not installed
is still in the list; you just type the numbers yourself. Whatever you pick is
written into the field, and you can edit it by hand afterwards.

**＋ a second reference** lets one link or box point at two places. Both are
drawn on the page, and tapping it asks which one you meant.

## Reading the context

A faint line sits in the margin above the first verse and below the last,
offering **the rest of the chapter** or **the whole book**. Tap one and those
verses are laid out around your passage. They are ordinary text — you can
split, mark and translate them — but they are set back a little on the page,
so it is always plain which words the sermon is actually on. **↩ back to…**
returns to the passage alone. A book too big for one page is opened as far as
it will go, evenly on both sides, and says so.

**This does not change what you are preaching on.** The passage is what you
chose, and only the passage button, the book and chapter menus, or following a
link will change it. The big idea stays filed under it, the
reference box keeps saying it, "remove my work on this passage" still means it,
and the sermon outline exports it and not the context.
