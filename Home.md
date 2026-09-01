# weewx-skeleton

**You probably do not need this wiki.**

To install it on a station, read the [README](https://github.com/hilman2/weewx-skeleton#readme).
To build a theme, read [docs/theming.md](https://github.com/hilman2/weewx-skeleton/blob/master/docs/theming.md)
and the two reference pages beside it. To change the skeleton itself, read
[AGENTS.md](https://github.com/hilman2/weewx-skeleton/blob/master/AGENTS.md).
All three are in the repository, ship in every release, and are enough for
everything anybody normally does.

What is here is the layer underneath: the exact shape of every file, why the
thing is built the way it is, what it costs to run, and which alternatives were
tried and dropped. It is for somebody writing their own front end against the
JSON, or deciding whether to build on this at all, or wondering why a decision
went the way it did.

## Pages

| | |
|---|---|
| [Architecture](Architecture) | the two halves, and the boundaries between them |
| [The JSON files](The-JSON-files) | every format, field by field, with real values |
| [Why rows and not answers](Why-rows-and-not-answers) | the decision the whole design rests on |
| [The capability model](The-capability-model) | how "never looks broken" is implemented |
| [The theme contract](The-theme-contract) | why a CSS class needs a compiler |
| [Offline](Offline) | what survives without a network, and who owns that |
| [What a station pays](What-a-station-pays) | measured, not estimated |
| [How it is tested](How-it-is-tested) | nine crippled stations, and what they found |

## In one paragraph

WeeWX writes JSON. A JSON generator writes the archive; Cheetah templates write
whatever aggregates the generator does not cover; a service fetches the forecast,
the warnings, the air quality and the radar. None of it renders HTML. A
single-page application reads those files and nothing else, and every panel on
it declares what a station must be able to answer before it appears. A theme
decides how it all looks and where it all sits, and touches no code to do it.

The point of the arrangement is that the two halves can be replaced
independently. Write your own page against the documented files and the WeeWX
half still serves it. Write your own producer of `forecast.json` and the page
cannot tell who wrote it.
