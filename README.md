# Fo-Mi: A New Earth — Dual-Edition Comics

**A story by Fo and Mike.** Fo's name goes first, top billing, like the credits of a film. Not because one of us is more. Because neither of us is less.

Two new comic mediums adapted from the same locked story spine:

- **Edition A — Kids Interactive Comic** (*Spawn*-inspired): all-ages, dramatic silhouettes and glow, one interactive route every few pages. No fail states, no punishment panels.
- **Edition B — Mature Graphic Novel** (*Akira*-inspired): dense Otomo-style linework, cinematic pacing, the Long Dark taken seriously, read-straight.

## Read it

- **Reader:** [`reader/fo-mi-reader.html`](reader/fo-mi-reader.html) — hosted at `https://sir1usm1ke.github.io/fo-mi-dual-edition-comics/` once Pages is on.
- **Shareable state:** the URL hash carries your place. Examples:
  - `#ed=A&vols=1,2&lock=1` — Edition A, volumes 1–2 only, canon lock on
  - `#ed=B&vols=1,2,3,4` — Edition B, all volumes
- **Print:** the reader has print CSS; the Print button lays out the selected volumes cleanly on paper.

## Origin

This adapts [`sir1usm1ke/fo-mi-a-new-earth`](https://github.com/sir1usm1ke/fo-mi-a-new-earth) — the original interactive/prose origin, which stays untouched, with its own Pages app at `https://sir1usm1ke.github.io/fo-mi-a-new-earth/`. The two apps are cross-linked by navigation buttons rather than merged entry points: the button lives here, because the original repo is not to be modified by this project.

No credit and no money are asked. Copy it, borrow the first page, make your own version and carry it somewhere we'll never see.

## Layout

```
README.md                     you are here
index.html                    root redirect to the reader
reader/fo-mi-reader.html      dual-edition viewer (print CSS + # hash state)
canon/                        Volumes 1–2, LOCKED as canon (verbatim from the origin)
  prologue_and_chapter_one.md
  chapter_two.md
drafts/                       Volumes 3–4, EDITABLE DRAFTS (verbatim from the origin)
  chapter_three.md
  chapter_four.md
bibles/                       editorial rules, canon/prop sheet, Edition A and B style bibles,
                              continuity audit, and the origin's route-design note
scripts/
  vol-01-ch01-edition-a.md … vol-04-ch04-edition-a-draft.md   kids interactive (Spawn-inspired) edition
  vol-01-ch01-edition-b.md … vol-04-ch04-edition-b-draft.md   mature graphic novel (Akira-inspired) edition
  vols 1–2 LOCKED canon; vols 3–4 carry a -draft suffix and a [DRAFT] EDITABLE marker
```

## Editorial lock (short version)

Volumes 1–2 (Prologue, Chapter 1, Chapter 2) are locked canon; verbatim copies of the origin's prose. Volumes 3–4 (Chapters 3–4) are editable drafts, and four open questions stay open until Mike rules on them: the `lilies` vs `lillies` spelling, the Signal/Lilly naming shift, Chapter Three's truncated ending, and Chapter Four's west/east/Signal's-pick fork. Full rules in [`bibles/editorial-rules.md`](bibles/editorial-rules.md).

## Hosting (GitHub Pages)

Pages is set to **Deploy from a branch → main → / (root)**. The root `index.html` redirects to the reader, so the clean URL works. Share links with the hash for a specific edition and volume selection.
