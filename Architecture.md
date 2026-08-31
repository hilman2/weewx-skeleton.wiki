# Architecture

Skip this if you are installing or theming. It is here for somebody deciding
whether to build on this, or writing a front end of their own against the same
files.

## Two halves, and they do not know each other

```
    WeeWX                          somebody's web space
  ┌───────────────────────┐      ┌──────────────────────────┐
  │ JSONGenerator         │      │ index.html               │
  │   the archive         │      │ assets/                  │
  │                       │      │                          │
  │ SkeletonData (Cheetah)│ ───► │ data/*.json              │
  │   climate, days,      │ JSON │ lang/<code>/lang.json    │
  │   almanac, station    │      │ NOAA/*.txt               │
  │                       │      │                          │
  │ SkeletonLang (Cheetah)│      │  read by the page, which │
  │   one file per lang   │      │  is a static bundle and  │
  │                       │      │  runs entirely in the    │
  │ StdSkeletonFetch      │      │  browser                 │
  │   forecast, warnings, │      │                          │
  │   air, radar          │      └──────────────────────────┘
  └───────────────────────┘
```

The left half renders no HTML at all. The right half makes no request that is
not for one of the documented files. Between them is a directory of JSON, and
that directory is the entire interface.

That has two consequences worth the trouble:

**Either half is replaceable.** Somebody who wants a different page writes one
against the same files and keeps the WeeWX side. Somebody who already has a
forecast from another extension turns ours off, and the page cannot tell which
of them wrote `forecast.json`.

**Nothing on the station runs Node.** The page is built on a laptop and copied
across as static files. A Raspberry Pi serving a weather site does not need a
toolchain, and an update to the page is a file copy.

## What is where

```
skins/SkeletonData/     the archive and the aggregates. Renders no HTML.
skins/SkeletonLang/     lang.json, one report per language.
bin/user/skeletonfetch.py   the fetch service, and a standalone script.
src/core/               data. No DOM. Testable in Node.
src/core/contracts/     one file per JSON format. The only place a format lives.
src/runtime/            DOM. Registry, template binder, layout, router.
src/panels/<id>/        a panel: panel.ts, panel.html, panel.css.
src/charts/             the chart adapter, and the ECharts one behind it.
themes/<name>/          theme.json, theme.css, page.html, panel overrides.
```

Two boundaries, and nothing crosses them.

**`src/core/` knows no DOM.** No `document`, no `window`, no element. Every
figure the page shows is computed by a pure function that takes rows and returns
numbers, which is why the climate arithmetic can be tested in Node in under a
second.

**A theme knows no `fetch`.** It arranges panels and styles them. A theme that
needs data writes a panel, and a panel gets a `StationData` rather than a URL.

## The chain of a reading

A temperature on the page has been through six hands, and each one is worth
knowing about because each is a place a mistake hides.

1. **The station** reports it in whatever the hardware speaks.
2. **WeeWX** stores it in the database's unit system.
3. **A report** renders it into the unit *that report* was configured with.
   `SkeletonData` runs in `metricwx`; a station may run a second in `us`.
4. **The archive file** carries the value and the unit it is in.
5. **`Localise`** converts it into the unit the reader asked for, which comes
   from `lang.json`, and looks the label up again by observation type.
6. **`show()`** formats it in the reader's notation, with the digits the unit
   table gives.

Step 5 is the one people leave out, and leaving it out is why so many weather
pages have a language switch that changes the navigation and nothing else. The
archive files were rendered in one language; a label taken straight out of one
is a label that stays English forever. So the labels are thrown away and looked
up again, and the values are converted.

Step 6 is where rounding happens, and only there. Rounding at step 4 was tried:
WeeWX writes inches to two places, an hour of rain is 0.0177 of one, and
rounding the readings turned an evapotranspiration chart into a staircase of
0.01 and 0.02. Digits are a display question.

## Where the work happens

Deliberately, almost none of it on the station.

| | |
|---|---|
| WeeWX | reads sensors, stores rows, renders JSON on a schedule |
| The browser | every figure the climate pages show |

The station writes one row per month and one row per day. Records, streaks,
water balance, grassland sums, warming stripes, anomalies, "today against the
other years" and the counted-day matrix are all computed in the browser out of
those rows, on a page load, in a few milliseconds.

That is not an optimisation. It is the reason a question nobody anticipated can
be answered without touching a template. See
[Why rows and not answers](Why-rows-and-not-answers).
