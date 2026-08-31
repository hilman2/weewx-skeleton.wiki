# How it is tested

Four layers, each answering a question the others cannot. Read this if you are
changing the skeleton, or if you want to know how much the claim on the front
page is worth.

## The synthetic station

Everything starts from one render. WeeWX's own `gen_fake_data` fills a database
with six years of readings, both skins run against it in Docker, and what comes
out is `fixtures/golden/`.

```bash
WEEWX_SRC=/path/to/weewx/src \
    docker compose -f tests/docker/compose.yml run --rm render
```

That fixture ships in every release, which is why somebody can unpack a release,
`npm install`, `npm run dev`, and see a full weather site without WeeWX, Docker
or a station anywhere.

Two details that were learned the hard way and are now in the compose file:

**The container runs in `Europe/Berlin`.** WeeWX cuts its days in the station's
zone, so a container left at UTC produces day rows and day files that start at
02:00 for a Berlin reader. That reads as a bug in the page and is not one. The
zone also has a clock change in it, and calendar stepping is most of what can go
wrong in a chart window.

**It needs WeeWX's `development` branch.** `master` has no
`weewx.jsongenerator`, and a run against it fails only *after* it has emptied
`data/archive`, so the fixture is gone as well as the run.

The render then reads every file it wrote: valid JSON, and none of the marks a
Cheetah error catcher leaves. `#errorCatcher Echo` turns an unknown name into an
empty string and logs nothing, so the only trace is `{"generated": , ...}`. The
NOAA reports get a different test, since a text file cannot have an empty JSON
value: an unparsed tag stays in one as a literal `$something`.

## Nine crippled stations

`npm run fixtures` derives them from the golden render by taking things away.
Deriving rather than writing them by hand matters: a hand-written fixture is a
guess about a format, and it drifts.

| Profile | |
|---|---|
| `rich` | everything, and a live feed |
| `minimal` | one sensor, one day of record |
| `no-radiation` | no pyranometer: no cloud cover, no sunshine, no UV |
| `no-almanac` | no pyephem: no twilight, no planets |
| `no-climate` | the climate skin was never installed |
| `no-lang` | no language report |
| `partial` | archive files the index promises and the server does not have |
| `offline` | stopped sending three days ago |
| `no-live` | no live extension |

The synthetic station also has no snow, no lightning, no soil probe and no UV,
which is the point rather than a limitation: everything depending on those has
to vanish rather than turn up as zeroes.

## The unit tests

`npm test`. Ten of them, in Node, in under a second, over `src/core/`.

They are deliberately not a coverage exercise. Every case is one a real record
produces and the synthetic station does not: a station that came online in
September, a year still running, a gap in the middle of a dry spell, a column
the skin renamed, a threshold in Celsius against rows in Fahrenheit.

The fixture is too regular to break anything. Its four complete years have mean
temperatures of 10.0, 10.0, 9.966 and 10.0 °C, so a bug in the anomaly
arithmetic would show as zero either way.

## The torture tests

`npm run test:e2e`. The page is built once, staged beside each of the nine
profiles, and rendered through `themes/bare`, which adds no CSS at all.

Bare matters. A theme can hide a great deal with a minimum height and a border;
a page with no styling shows exactly what the markup says.

Six checks, 58 assertions, about a minute:

* no panel that is on the page but empty
* no `NaN`, `undefined` or `null` in the text
* no console error from the page's own code
* no horizontal scrollbar at 360, 768 and 1280 pixels
* no blank value cell
* the missing-reading mark actually reaching the page

The last two are a pair on purpose. A page that had stopped marking anything
would pass the blank-cell check by inventing a number for every gap, so the
second test insists that something on each of these deliberately incomplete
stations is still marked missing.

### What it found on its first run

Two faults, and neither was findable by looking.

**A station with no language file had a horizontal scrollbar on every page.**
The navigation falls back to the theme's raw route labels, and
`panel_climate_days` has no break opportunity in it, so at 360 pixels it pushed
the whole document sideways. Invisible at desk width, on the one profile nobody
opens.

**The counted-days matrix wrote 76 empty cells.** A month with no count rendered
as a blank, deliberately, so that a theme could tell it from a zero. On a theme
that draws no grid a blank cell is indistinguishable from the end of the row.
It is the dash now, and `data-some` still separates the three cases.

Fixing the second turned up a third: the row total was added by parsing the
rendered cells back into numbers, and `Number('—')` is `NaN`. The total is now
added from the counts.

## The install check

`docker compose ... run --rm install`. It installs the extension into a
throwaway WEEWX_ROOT and reads the result.

The render answers "do the templates work". This answers "does installing this
produce a station that would run them", and they turn out to be very different
questions. It found two faults that had been shipping:

**The skins never arrived.** WeeWX works out where a file goes from the longest
prefix its source and destination paths share. Sources under `weewx/skins/`
share none with `skins/`, so every file was copied to
`skins/SkeletonData/weewx/skins/SkeletonData/`, where no report looks. Nothing
reported a failure. Every file was copied; none arrived.

**Every report pointed at the wrong directory.** WeeWX prepends the
installation's `HTML_ROOT` to whatever an extension asks for, and its own source
comment says so. Asking for `public_html/weather` therefore produced
`public_html/public_html/weather` on every station there is. The reports would
have run, written their JSON, and served nothing.

The check originally verified that the reports *existed*. Existing was never the
question, and it now checks where they point. It also checks that every language
the skin offers has a report writing it, because adding a language is two edits
in two files and doing one of them puts a switch on the page that fetches a file
nobody generated.

## Against a real station

```bash
npm run check:data https://example.com/weather/
```

Reads a live site through the same contracts the page uses and says, per file,
what is missing or misshapen. It follows the station rather than a fixed list:
which years to ask for comes from `day_years`, which languages from `languages`,
which chart groups from the archive index.

That is the tool to reach for when somebody's page is not showing something and
nobody knows whether the fault is in the skin, the fetch service or the theme.
