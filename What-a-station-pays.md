# What a station pays

Measured on the reference station that ships in every release, not estimated.
Six years of record, fifteen-minute archive interval, `metricwx`, twelve chart
groups, sixteen counted days.

Read this if you are running on a Raspberry Pi with an SD card, or on hosting
that charges for bandwidth, or if you want to know whether the design is
affordable before you adopt it.

## Disk, on the station

| | |
|---|---|
| `data/archive/` | **4.2 MB**, 460 files |
| `data/days-*.json` | 395 kB, 6 files, 65.8 kB per year |
| `data/climate.json` | 58.8 kB |
| `NOAA/*.txt` | 220 kB, 67 files |
| `lang/de/lang.json` | 12.8 kB |
| everything else | under 60 kB |
| **total** | **5.0 MB** |

The archive is 84% of it, and it is tiered rather than uniform. A recent year is
written at an hourly grid and an older one at four-hourly, so six years cost
what two would at a single resolution. The last thirty days also exist at the
raw archive interval, and those files are trimmed as they age.

`days-*.json` is the cost of [rows rather than answers](Why-rows-and-not-answers):
about eight bytes per column per day, twelve columns, 65.8 kB a year. Trim
`[[DayFigures]]` on a station with a long record and a slow connection.

## Time, on the station

A full render of both skins against the six-year database: **92 seconds**,
almost all of it the first-ever pass over the archive.

After that it is much less, because of how WeeWX schedules the work:

* **The archive is appended, not rewritten.** Each file records where the
  generator got to (`covered`, `resume_ts`, `resume_slot`), and the next run
  continues from there.
* **A finished year is written once, ever.** `cheetahgenerator` skips a summary
  file whose period has ended and whose file exists, so five of the six
  `days-*.json` are never touched again.
* **`stale_age` holds the rest to once a day.** `climate.json` and the running
  year's day rows are rebuilt daily, not every archive interval.

So the steady state is one archive append per interval, plus a daily pass over
the monthly rows.

## Bandwidth, per reader

What a first visit to the front page actually fetches:

| | |
|---|---|
| `index-*.js` | 131.8 kB, 39 kB gzipped |
| `echarts-*.js` | 554 kB, 193 kB gzipped, **loaded only when a chart is drawn** |
| `station.json`, `index.json`, `archive/index.json` | 29 kB |
| the newest `days-*.json` | 65.8 kB |
| `lang/<code>.json` | 12.8 kB |
| one day of chart data | a few kB per group |

The chart library is dynamically imported. A page whose theme has no chart on
the front page, or a station with no archive at all, never fetches those 554 kB.

The climate pages fetch more, and only when opened. Every year of day rows is
395 kB, which is what the panels comparing years need and what nobody who never
opens them pays.

## What the fetch service costs

Off until it is turned on, and each source is separate.

| Source | Interval | Fetches per day |
|---|---|---|
| forecast | 3600 s | 24 |
| air quality | 7200 s | 12 |
| warnings | 600 s | 144 |
| radar frames | 600 s | 144 |

Each runs on its own thread with its own timeout, so a service that has stopped
answering waits on its own rather than in WeeWX's archive loop.

**The radar tiles are not in that table**, and this is the one place where a
reader's privacy is at stake rather than a station's bandwidth. The frame *list*
is fetched by the station; the tiles themselves have to be fetched by whatever
draws them, so every reader's browser talks to RainViewer directly. Nine tiles
times thirteen frames is 117 requests per visit. The page says so beside the
radar, and `radar = false` is a supported answer.

## The code

| | |
|---|---|
| `src/core/`, `src/runtime/` | 5,779 lines |
| Panels | 24, in 57 TypeScript files |
| Runtime dependencies | one: ECharts |

The single dependency is deliberate. There is no framework: panels are custom
elements in the light DOM, and the template binder is about 150 lines with seven
attributes and no expression language. That is not minimalism for its own sake.
It is what lets a theme override a panel's markup *as HTML*, without writing
TypeScript and without rebuilding a component.

ECharts sits behind `src/charts/adapter.ts`, which is the seam to replace if you
would rather have uPlot or anything else.
