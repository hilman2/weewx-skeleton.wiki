# Why rows and not answers

The decision the rest of the design rests on. Read it if you are wondering why
the station writes so little and the browser does so much.

## The choice

A skin that wants to show the wettest year has two ways to do it.

**Write the answer.** A Cheetah template asks the database for the wettest year
and writes `{"wettest_year": 2024, "rain": 1204.6}`. Small, fast, done.

**Write the rows.** The template writes one line per year, and whatever reads
the file works out which is the wettest.

The first is what almost every skin does, including good ones. This does the
second, everywhere, and the difference shows up the first time somebody asks a
question the template did not anticipate.

## What it buys

**Questions nobody anticipated.** WeeWX computes growing degree days over the
base in its own configuration. A reader growing maize wants ten degrees; a
reader with a lawn wants five. Rows answer both, from `tmin` and `tmax`, in the
browser, with a button. An answer answers one, and adding the other is a
template change, a re-render of the whole record, and a release.

**Figures that cross the rows.** The longest dry spell is not in any monthly
row and cannot be: it is a property of the sequence. Neither is "the warmest
31 August since records began", nor a running total drawn against the band every
other year drew, nor the frost-free period. Each of those needs the days beside
each other, and once the days are there all of them are a few lines of
arithmetic.

**The reader's own units.** A threshold written as 35 °C in `skin.conf` reaches
the page as `{"threshold": 35.0, "unit": "degree_C"}` and is shown as 95 °F to
somebody reading in Fahrenheit. An answer computed on the station is computed in
one unit system, and converting a *count* afterwards is meaningless: the count
of days above 35 °C is not the count of days above 35 °F.

**One template serves everybody.** `skins/SkeletonData/` names no figure. The
counted days, the monthly figures and the day columns are all lists in
`skin.conf`, and the templates walk them. Adding a figure is a line of
configuration; nobody edits Cheetah.

## What it costs

Measured on the reference station, six years of record:

| | |
|---|---|
| `climate.json` | 58.8 kB, 61 monthly rows, fetched once |
| `days-<YYYY>.json` | 65.8 kB per year, fetched when a panel needs it |
| Every year at once | 395 kB, and only the panels that compare years ask for it |

Against that, the answers those rows replace would be a few hundred bytes. So
the file is a hundred times bigger and is fetched once, gzipped, from the same
server as the page.

The arithmetic is the cheaper half. Six years of daily rows is 2200 objects;
finding the longest run through them, or the anomaly of every month against
every other month of the same name, is a single pass. It happens between a click
and a repaint.

## Where the line is

Not everything is a row, and the exceptions are worth stating because they look
like inconsistencies.

**Aggregates WeeWX already computes** are taken from WeeWX. Heating, cooling and
growing degree days over the configured base; the counted days that one of its
`_ge` / `_le` aggregates expresses; sunrise and twilight. Recomputing those in
the browser would be a second implementation of something that already has one,
and the two would eventually disagree. The rule in `AGENTS.md` is the general
form of this: before building anything, look for it in WeeWX.

**`complete_years` is written down** because it cannot be derived. A year with
readings in every month may still have started on the fifteenth of January, and
only the station knows where its record actually begins.

**The archive is the generator's**, not Cheetah's. Chart data is thousands of
points per group per year, and a Cheetah template producing that would be slow
and would duplicate a generator that already exists, complete with the tiering
that keeps it small.

## The rule, stated once

> Write numbers, not answers, unless WeeWX already has the answer.

Everything in `skins/SkeletonData/` follows from that, and so does the shape of
`src/core/climate.ts`, which is a file of pure functions that take rows and
return numbers, and which is the reason the climate arithmetic can be tested in
Node without a browser or a station.
