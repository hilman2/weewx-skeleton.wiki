# Offline

Where the PWA lives, and why it is split the way it is. Read it if you are
changing what gets cached, or wondering why a theme cannot.

## The question it answers

A progressive web app is two things wearing one name: a service worker, which
decides what survives without a network, and a manifest, which decides what the
thing is called on a home screen. They look like one feature and they belong to
different owners.

**The service worker is the skeleton's.** Every one of its rules follows from a
data contract, and a theme has no way to know any of them.

**The manifest is the theme's and the station's.** A name, a colour, a picture.

Putting the worker in `themes/bare` was considered, so that a theme copied from
it would inherit one. It is the wrong level: every theme would then own a copy
of the caching rules, they would drift, and a fixed rule in the skeleton would
reach nobody.

## The rules, and where each comes from

| File | Treated as | Because |
|---|---|---|
| `live.json` | never cached | fixed URL, changing content. A cached copy freezes the page for every reader but the first |
| `warnings.json` | never cached | the services publish an empty list when the weather is calm, and that means the warnings ended. An expired storm warning is the one failure that matters |
| `assets/*-<hash>.js` | cache first, forever | a changed file is a different URL |
| `days-<past year>.json` | cache first, forever | WeeWX writes a finished year exactly once, ever |
| `<group>-<past year>.json` | cache first, forever | the archive is appended to only for the year in progress |
| everything else on this origin | network first, cache as fallback | it changes, and a stale copy is better than nothing as long as it says it is stale |
| anything cross-origin | not touched | radar tiles and satellite pictures are somebody else's, and storing them puts third-party imagery on a reader's device unasked |

Network-first rather than stale-while-revalidate, deliberately. Serving the old
value and replacing it a moment later means a number changing under somebody's
eyes, and the number is what they came for.

## Why it stays honest

The rule the whole project rests on is that the page never shows something it
cannot stand behind. An offline cache is the easiest way in the world to break
that: yesterday's temperature, rendered exactly like today's.

It does not break here, and not because of anything the worker does. Every file
is served with the timestamps it was written with, the freshness ladder reads
those, and a reading fetched two hours ago is labelled *2 hours ago* whether it
came from the network or from the store. The same ladder that handles a station
which has gone quiet handles a reader who has.

The panels whose files were never cached are absent, exactly as on a station
that never had those sensors. So an offline page is a smaller page, not a broken
one, and no part of it needed a design of its own.

The one thing a theme can get wrong is styling `data-state="stale"` to look like
`data-state="fresh"`. That turns an honest page into a lying one, and offline is
where it would matter most.

## What had to be worked out

Four things, each found by testing rather than by reading, and each obvious only
afterwards.

**A worker does not intercept the navigation that installed it.** On a first
visit the page, the bundle and every file the page asks for at startup are all
fetched before the worker takes control, so none of them reaches the store. Left
at that, the first time somebody loses their network they get nothing at all. So
the document, `station.json`, `index.json` and `archive/index.json` are fetched
on install, along with each language file the station lists.

**The bundle's names are hashed, so they cannot be listed.** They are read out of
the document instead, which is already in the store and always names them. That
is simpler than shipping a build manifest and cannot go out of step with one.

The chart library is not among them: it is a dynamic import, so it is not in the
document either, and it is cached the first time a chart is drawn. Somebody whose
first-ever visit is offline gets a page with no charts, which is the right way
round.

**A worker's scope is the directory it is served from.** Registered relative to
its own module it would sit under `assets/`, control `assets/`, and intercept
nothing that matters. It is registered relative to the page.

**It must not run while developing.** A worker installed against a dev server
serves yesterday's modules over today's edits, and finding that out costs an
afternoon. It is registered only in a built site.

## What it did to the tests

Installing it made every page load instant, and four torture tests failed
against a page that was entirely correct.

Their wait was a fixed pause. It had been passing because loading was slow
enough that the pause covered it; with everything cached, the pause started
elapsing while the previous route was still on screen, and the assertions read
that.

A test that passes because the page is slow is not a test. It now waits for the
panel count to hold still, which is both correct and three times faster.

That is the second time in this project's short life that a change exposed a
test which had been passing for the wrong reason. The first was a fixture too
regular to break anything. It is worth expecting a third.
