# The capability model

How "the page never looks broken" is implemented, rather than hoped for.

## The problem

A weather page is built once and installed on stations that are all different. A
station with a thermometer and nothing else installs the same page as one with a
pyranometer, a soil probe, a lightning detector and fourteen years of record.

Almost every skin handles that by showing the panel anyway. You have seen the
result: a wind card reading `0.0 km/h` on a station with no anemometer, a UV
index of `--`, a rainfall total of `0.0 mm` from a gauge that does not exist.
Each of those is worse than nothing, because the reader cannot tell it from a
real reading. A rain gauge that reports 0.0 mm and a missing rain gauge look
identical, and only one of them means it did not rain.

## Three outcomes, and there is no fourth

Before anything is drawn, the page builds a report of what the station can
answer: which files are usable, which observations have data, which chart groups
exist, which years of day rows are available, and which named features follow
from those. Every panel declares what it needs. Three things can happen.

**Satisfied.** The panel is rendered.

**Not satisfied.** The panel is not rendered, and the layout closes over the
space. Not greyed out, not collapsed, not a card saying "no data". A station with
no wind sensor has no wind panel and no gap where one would have been, and
nothing on the page suggests something is missing.

**A value is missing right now.** The sensor is there, the reading is not: the
station has gone quiet, or the archive file for that hour never arrived. The
panel shows the dash, `—`. Never a zero, which is a different claim. Never a
blank, which is a hole a reader cannot interpret.

The same rule applies inside a panel. A reading the station does not have is not
a row.

## Asking for a feature, not for a column

A panel could declare `dayFigures: ['rain', 'et']`, the two columns a water
balance needs. That works until somebody renames a column in `[[DayFigures]]`,
at which point the garden panel disappears and there is no error anywhere. It is
correct behaviour by the rules above, applied to a wrong premise.

So panels ask for named features instead:

```
live  charts  climate  history  stripes  almanac  twilight  planets
cloud  sunshine  water  degreeDays  wind  language  forecast  airQuality
pollen  warnings  radar  pictures
```

`features: ['water']` means "this station can express a water balance", and what
that requires is worked out in one place, from what each day column *holds*
rather than from what it is called:

```ts
if (dayHolds.has('rain.sum') && dayHolds.has('ET.sum')) features.add('water');
```

The day file says which observation and aggregate each column came from, so a
renamed column moves the feature with it.

## The freshness ladder

A station that has stopped sending is not the same as a station with no sensor,
and the page says which.

| | |
|---|---|
| `fresh` | just arrived |
| `aging` | older than two archive intervals |
| `stale` | older than an hour |
| `offline` | nothing for six hours |

The last readings stay on screen at every step, with an honest timestamp beside
them. Blanking the page when a station goes quiet throws away the last thing it
said, which is usually what somebody came to see; showing a two-day-old
temperature as if it were current is the lie the ladder exists to prevent.

The state is written onto the element as `data-state`, so a theme decides what
each looks like. The skeleton picks no colour.

## Why the layout has to know

A panel that renders itself empty is one that has already been placed, and the
grid has already made room. So the decision happens in the layout, before an
element is created:

```
/climate: 3 panel(s) left out
  garden: no feature water
  wind: no group windvec
  planets: no feature planets
```

That line in the console is deliberate. "Why is there no garden panel" is the
question this design will be asked most often, and the answer belongs somewhere
a person can find it rather than in somebody's head.

The navigation is gated the same way. A route whose panels would all be dropped
is not offered, because a link to an empty page teaches a reader only that the
site is unfinished.

## Proving it

None of the above is worth anything as a claim. Nine stations that are each
wrong in a different way ship with the release, and the page is rendered against
every one of them through a theme that adds no CSS at all:

```bash
npm run test:e2e
```

No empty panel, no `NaN`, no `undefined`, no blank value cell, no console error
from our own code, no horizontal scrollbar at three widths, and the
missing-reading mark actually reaching the page. The last two are a pair on
purpose: a page that had stopped marking anything would pass the blank-cell
check by inventing a number for every gap.

See [How it is tested](How-it-is-tested), including the two faults the suite
found the first time it ran.
