# The JSON files

Every format, field by field. This is for somebody writing a producer or a
consumer of one of these files. Nobody installing a station or writing a theme
needs any of it.

Each format also exists as a TypeScript type under `src/core/contracts/`, which
is the same description in a form a compiler checks, and as a real file under
`fixtures/golden/` once the skins have been rendered. When the two disagree, the
contract is right and the page is what enforces it:

```bash
npm run check:data https://example.com/weather/
```

The values below are from the reference station that ships in every release: six
years of record, fifteen-minute archive interval, `metricwx`.

## Where they sit

```
data/station.json              the station, and what else there is
data/index.json                the unit table and the plot definitions
data/archive/index.json        which chart data exists, at which resolution
data/archive/<group>-<stamp>.json   the readings
data/archive/daynight-<YYYY>.json   sunrise, sunset and twilight
data/climate.json              one row per month, for the whole record
data/days-<YYYY>.json          one row per day, one file per year
data/almanac.json              sun, moon and planets
data/reports.json              which NOAA summaries exist
data/forecast.json     ┐
data/air.json          │ written by the fetch service, or by anything else
data/warnings.json     │ that writes the same shape
data/imagery.json      ┘
lang/<code>/lang.json          every word and unit, one file per language
live.json                      the current readings, from weewx-livedata
```

Two rules every producer must follow.

**Write atomically.** Into a temporary file in the same directory, then rename.
The page may be fetching the file at that moment, and a rename is the only way a
reader gets the whole old one or the whole new one rather than half of each.

**Carry `generated`.** Unix seconds, when the file was written. A stale forecast
looks exactly like a current one, and this is the only thing that says
otherwise.

---

## station.json

Written by `SkeletonData`. The first file the page fetches, because it says what
else to fetch.

```json
{
  "generated": 1788216111,
  "timezone": "CEST",
  "utc_offset": 7200,
  "location": "Skeleton Test Station",
  "latitude": 47.801,
  "longitude": 11.011,
  "hardware": "Simulator",
  "weewx_version": "5.6.0",
  "week_start": 0,
  "rain_year_start": 1,
  "altitude": 620.0,
  "altitude_unit": "meter",
  "first": 1630535400,
  "last": 1788215400,
  "archive_interval": 900,
  "day_years": [2021, 2022, 2023, 2024, 2025, 2026],
  "languages": [
    {"code": "en", "label": "English", "path": "lang/en/lang.json"},
    {"code": "de", "label": "Deutsch", "path": "lang/de/lang.json"}
  ]
}
```

| Field | |
|---|---|
| `first`, `last` | the ends of the record, in seconds. Every window the page opens is checked against these |
| `archive_interval` | seconds between records. What the freshness ladder is measured in |
| `week_start` | 0 for Sunday, 6 for Monday. WeeWX's own setting, used for week windows |
| `day_years` | which years have a `days-<YYYY>.json`. The page asks for these and not for a range it guessed |
| `languages` | one entry per language report. Fewer than two and the page shows no switch |

`day_years` is the field to get right in a replacement producer. It is how the
page knows which years exist without probing for 404s, and the climate panels
are gated on its length rather than on what happens to be in memory.

## index.json

Written by the JSON generator. The unit table and the plot definitions: what
converts to what, how many digits each unit is written with, what each unit's
label is. 9.1 kB.

Everything the page shows goes through this. It is WeeWX's own `unit_dict`,
`format_dict` and `label_dict`, so a page and a skin agree on what 14.8 is and
what to call it.

## archive/index.json

Written by the JSON generator. Which chart data exists, and at which resolution.
19.5 kB for six years and twelve groups.

```json
{
  "interval": 3600,
  "fine_interval": 900,
  "first": 1630535400,
  "last": 1788215400,
  "groups": [
    {
      "name": "ET",
      "title": "ET",
      "unit_label": "mm",
      "years": [2021, 2022, 2023, 2024, 2025, 2026],
      "covered": {"2026": 1788215400, "2025": 1767222000},
      "intervals": {"2026": 3600, "2024": 14400},
      "fine": {"2026-09": 1788215400, "2026-08": 1788213600},
      "fine_intervals": {"2026-09": 900},
      "raw": {"2026-09-01": 1788215400, "2026-08-31": 1788213600},
      "raw_intervals": {"2026-09-01": 900}
    }
  ]
}
```

Three tiers, and each is a trade between resolution and size:

| Tier | File | Holds |
|---|---|---|
| `raw` | `<group>-raw-YYYY-MM-DD.json` | one day at the archive interval. Trimmed as it ages |
| `fine` | `<group>-fine-YYYY-MM.json` | one month, at `fine_interval` |
| `years` | `<group>-YYYY.json` | one year, at whatever `intervals` says for it |

Note `intervals`: an older year is written at a coarser grid than a recent one.
Six years of `ET` is 3600 seconds for 2026 and 14400 for 2022, which is why the
whole archive is 4.2 MB rather than four times that.

`covered` is how far into each stamp the data actually reaches, and it is not
decoration. A year file for the running year exists from January and is empty
until the year gets there; a page that fetched it on the strength of the file
existing would draw an empty chart for a window it has data for at another tier.

## archive/&lt;group&gt;-&lt;stamp&gt;.json

The readings. Parallel arrays, not pairs of `[time, value]`.

```json
{
  "name": "tempdew",
  "start": 1735686000,
  "interval": 3600,
  "yscale": [-40.0, 30.0, 10.0],
  "count": 8760,
  "covered": 1767222000,
  "resume_ts": 1767218400,
  "resume_slot": 8759,
  "unit": "degree_C",
  "unit_label": "°C",
  "series": [
    {
      "obs_type": "outTemp",
      "label": "Outside Temperature",
      "aggregate_type": "avg",
      "values": [-7.08, -7.55, -7.73],
      "color": "#4282b4"
    }
  ]
}
```

The time of slot *n* is `start + n * interval`. There are no timestamps in the
file, and that is most of why it is small: a year at an hourly grid is 8760
numbers rather than 17520.

| Field | |
|---|---|
| `yscale` | `[min, max, step]` the PNG generator would have used. Worth taking: left to itself a chart library gives an axis reaching 400 degrees of wind direction |
| `covered`, `resume_ts`, `resume_slot` | where the generator got to. It appends rather than rewriting |
| `label` | **in the report's language.** Do not use it. Look the name up by `obs_type` |
| `unit` | what `values` are in. Convert from this, do not assume |

A vector group carries more:

```json
{"obs_type": "windvec", "aggregate_type": "avg",
 "values": [8.87], "vector_x": [8.74], "vector_y": [-1.52],
 "directions": [99.84], "plot_type": "vector", "vector_rotate": -90.0}
```

`directions` is what makes a wind rose possible without a second fetch: the
bearing travels beside the speed, in the same slot, at the same resolution.

## archive/daynight-&lt;YYYY&gt;.json

Written by the JSON generator, from the station's latitude. What a chart shades
the night with.

```json
{
  "first": "night",
  "start": 1735686000,
  "transitions": [1735712935, 1735745600],
  "twilight": [{"from": 1735712935, "to": 1735715088, "dir": "dawn"}]
}
```

`transitions` alternate, and `first` says which way the year opened. 730 of them
in a year, plus 730 twilights.

The obvious alternative, taking sunrise and sunset from `almanac.json`, is wrong
twice over: that file covers a week, so a reader looking at last March gets no
shading; and it has the horizon crossings without the twilight, so the sky steps
from day to night where it actually fades over half an hour, or over several at
a high latitude in summer.

## climate.json

Written by `SkeletonData` with Cheetah. One row per month for the whole record,
plus the definitions of every counted day. 58.8 kB for 61 months.

```json
{
  "generated": 1788216111,
  "units": {"temp_avg": "degree_C", "rain_sum": "mm"},
  "days": {
    "desert_day": {"obs": "outTemp", "aggregate": "max_ge",
                   "threshold": 35.0, "unit": "degree_C"}
  },
  "derived": {
    "clear_day": {"quantity": "cloud_cover", "comparison": "lt",
                  "threshold": 0.2, "unit": "fraction"}
  },
  "months": {"2025-06": {"temp_avg": 18.4, "rain_sum": 91.2,
                         "days": {"summer_day": 11}}},
  "years": {"2025": {"temp_avg": 10.0, "rain_sum": 5930.392}},
  "complete_years": [2022, 2023, 2024, 2025]
}
```

Three things here are load-bearing.

**The definitions travel with the counts.** `days` says what a desert day *is*,
so the page can label the row "Daily maximum at or above 95 °F" on a station
reporting Fahrenheit, from a threshold written in Celsius, without either number
being written down in the front end. Change the threshold in `skin.conf` and the
count and the label move together.

**`derived` is what WeeWX has no aggregate for.** Cloud cover is
`1 - radiation / maxSolarRad`, and no WeeWX aggregate expresses it, so the page
counts those days itself off the day rows. The definition still travels here, in
the same shape.

**`complete_years` is not derivable.** A year with readings in every month may
still have started on the fifteenth of January, and a partial year wins
"driest" every time: eight months of rain against twelve. Anything comparing
whole years uses this list rather than the keys of `years`. Leaving it out is
the single easiest way to produce a page that is confidently wrong.

## days-&lt;YYYY&gt;.json

Written by `SkeletonData` under `[[SummaryByYear]]`. One row per day. 65.8 kB
for a year of twelve columns.

```json
{
  "generated": 1788216111,
  "year": 2025,
  "units": {"tmin": "degree_C", "rain": "mm", "rad": "watt_per_meter_squared"},
  "figures": {"tmin": {"obs": "outTemp", "aggregate": "min"}},
  "days": {
    "2025-06-30": {"tmin": 16.509, "tmax": 27.648, "tavg": 22.031,
                   "rain": 35.56, "et": 4.705, "gust": 10.729, "wind": 7.386,
                   "press_avg": 993.771, "hum_avg": 76.082, "dew_max": 22.487,
                   "rad": 30135.0, "maxrad": 33247.081}
  }
}
```

**A day the station was down is absent, not present with nulls.** The page tells
"no reading" from "nothing fell" by asking whether the day is there, once,
rather than once per figure.

**`figures` says what each column holds**, and nothing outside this file should
spell a column name. `tmin` is a line in `[[DayFigures]]` that a station may
change; a counted day is defined as `outTemp.min_le`; the two are matched
through this block. Four places in the front end once used a hard-coded table
instead, and every one of them failed the same way when a column was renamed:
the panel quietly stopped appearing.

**It is affordable because of how WeeWX schedules it.** `cheetahgenerator` skips
a summary file whose period has ended and whose file already exists, so a year
that is over is written exactly once, ever. Six years cost six renderings on the
first run and one a day after that.

Today's row is therefore up to a day old, which is correct: today's numbers come
from `live.json` and the archive.

## almanac.json

Written by `SkeletonData`. Sun and moon for today and the days ahead, and the
planets as they stood when the file was written. 3.9 kB.

`has_extras` says whether pyephem was installed. Without it WeeWX still gives
sunrise, sunset and the moon phase, and nothing else; the page reads that flag
and drops the twilight and planet rows rather than showing them empty.

The moon phase is an index, 0 to 7 from the new moon. Its name is in
`lang.json`: a file with "Waxing gibbous" in it would serve one language and no
other.

## reports.json

Written by `SkeletonData`. Which NOAA summaries exist, because a browser cannot
list a directory.

```json
{"generated": 1788216111, "path": "NOAA",
 "years": ["2021", "2022"], "months": ["2021-09", "2021-10"]}
```

Guessing would be worse than not knowing. A page assuming a file for every month
between the first reading and the last would offer links to the months the
station was down for, each a 404 the reader finds by clicking.

The list is what WeeWX recorded as it went, which includes periods it skipped
because the file already existed. That is what makes it right on the second run
as well as the first.

## lang/&lt;code&gt;/lang.json

Written by `SkeletonLang`, one report per language. 12.8 kB.

```json
{
  "lang": "de",
  "labels": {"outTemp": "Außentemperatur"},
  "units": {"outTemp": "degree_C"},
  "text": {"panel_frost": "Frost"},
  "moon_phases": ["Neumond", "zunehmende Sichel"],
  "ordinates": ["N", "NNO", "NO"],
  "station": "Skeleton Test Station"
}
```

| Field | |
|---|---|
| `labels` | 93 entries. What each observation is called. WeeWX's own translations |
| `units` | 70 entries. Which unit this reader wants each observation in |
| `text` | 232 entries. The words the page adds that WeeWX has no tag for |
| `ordinates` | 17. WeeWX writes one more than there are points; the last is "no direction" |

`units` is why the language switch changes the charts. It is not a translation
table, it is a *preference* table, and it is what step 5 of the reading chain
converts into.

## forecast.json, air.json, warnings.json, imagery.json

Written by the fetch service, or by anything else that writes the same shape.
The page does not care who wrote them.

```json
{"source": "open-meteo", "generated": 1788216111, "run": "2026-09-01T00:00",
 "units": {"temp": "degree_C", "rain": "mm"},
 "days": [{"date": "2026-09-01", "code": 3, "high": 20.5, "low": 11.6,
           "rain": 0, "rain_mm": 0.0, "wind": 12.0,
           "sunrise": "2026-09-01T06:34", "sunset": "2026-09-01T19:57"}],
 "hours": []}
```

**The weather is a WMO 4677 code and nothing else.** `"code": 3` is overcast.
What it is called is in the language file, keyed `wx_3`; which picture it asks
for is worked out in `src/core/weather-codes.ts`. A source speaking its own
dialect translates on the way in, which is the fetcher's job: a code meaning
"moderate drizzle" cannot be quietly reinterpreted the way a string can.

That is the whole reason these are a documented shape rather than a passthrough.
Turn ours off and write your own from any model you like, and the page looks
identical.

`warnings.json` is the one file that is *replaced with nothing* when the source
says nothing. The services publish an empty list when the weather is calm, and
that means the warnings have ended. Leaving an expired storm warning on a page
is the one failure here that matters, so a failed fetch keeps the old file for
every source except this one.

## live.json

Written by [weewx-livedata](https://github.com/hilman2/weewx-livedata), and
optional. Without it the page shows the last archive record and says how old it
is.

It differs from everything else here in a way that has bitten people: **live
values are raw, in whatever the station measures in**, while archive values have
already been converted to the report's unit. Getting that backwards shows a
plausible number that is wrong by a factor, which is the worst kind. The page
asks each source which unit it is in rather than assuming.

It is also the only file fetched with the cache bypassed. Its URL is fixed and
its content changes, and a cached copy of it freezes the page for everyone but
the first reader.
