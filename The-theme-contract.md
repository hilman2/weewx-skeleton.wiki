# The theme contract

Why a CSS class name needs a compiler, and what happens without one.

## The failure this exists for

A theme is CSS and markup pointed at class names, custom properties and data
attributes. None of those is a function call, so none of them fails loudly.

Rename `.wx-lead-value` in the skeleton and every theme in the world keeps
building. Keeps deploying. And quietly stops styling that number. TypeScript
cannot see it, because it is a string in a stylesheet. A screenshot cannot see
it either, because the only theme that got updated at the same time is the one
in the repository.

The reader finds out. Nobody else does.

This is not hypothetical: it is what happens to every themeable project that
grows past its first release, and it is why "themeable" so often means "you may
change the colours and nothing else, and even that will break".

## What is declared

`contract/surface.json`, and it is generated from what the panels actually emit:

```json
{
  "version": 1,
  "tokens": {
    "--wx-accent": "The one colour that means \"this station\". The first chart line."
  },
  "classes": {
    "_": ["wx-nav", "wx-page", "wx-panel", "wx-panel-*"],
    "records": ["wx-record-name", "wx-records"]
  },
  "attributes": {
    "data-region": "On an element of a theme's page.html: which region it is."
  }
}
```

Currently 18 custom properties, 239 class names across 24 panels, 18 data
attributes. `_` holds the ones the layout, the shared stylesheet and the chart
adapter emit, so they appear on more than one panel.

The descriptions are kept by hand and survive a regeneration. Everything else is
read out of the markup, the stylesheets and the panel code, including the
classes a script writes with `classList.add`, which are as much a theme's
surface as anything in a template and which no stylesheet mentions.

## Checked in both directions

```bash
npm run contract
```

* **A class used and not declared.** Surface added without meaning to. Somebody
  wrote a class in a panel, a theme will find it, and now it cannot be renamed
  without warning.
* **A class declared and not used.** Surface removed. There is a theme
  somewhere that styles it, and it has just stopped working.

Both fail. Widening the surface is a deliberate act. Run `--update`, and the
change appears in the diff as what it is, an API change. Narrowing it is the
same act and wants a version bump beside it.

It also refuses a literal colour anywhere under `src/`. A panel stylesheet that
hard-codes one is a panel that ignores the theme, in one place, in one theme,
quietly.

And it runs against a theme:

```bash
npm run contract -- themes/mine
```

A property the skeleton does not read, a class it does not emit, a panel that
does not exist. Each of those would otherwise be a rule that never matches and
never complains.

## The version

`version` is bumped when something is taken away or renamed. Adding does not
bump it: an older theme cannot be relying on something that did not exist.

That makes it the number to look at when a release arrives. Same version means
nothing a theme could have been using has gone.

## What it caught

The checker earns its keep on the first run of anything.

`themes/bare` declared twelve custom properties the skeleton never read. Twelve
promises nobody kept: set any of them and nothing happened, with no error to
find. That is exactly the failure a theme author cannot debug, because there is
nothing to debug.

Later, moving the shell markup out of `index.html` and into the runtime made
`wx-nav` and `wx-page` disappear from everything the checker scanned. It called
it immediately: two classes declared, gone from the markup, every theme styling
them broken. The fix was two lines. Without the checker it would have been a bug
report from somebody whose navigation lost its styling three releases later.

## Why not just CSS Modules

Scoped class names solve the opposite problem. They stop a theme from colliding
with the skeleton, which is not a difficulty here: everything is prefixed `wx-`
and the panels are in the light DOM precisely so a theme *can* reach them.

What is needed is the reverse, a guarantee that the names a theme reaches for
keep existing, and a hashing scheme makes that worse rather than better: the
names stop being writable by hand at all.

Shadow DOM was considered and rejected for the same reason. It would make each
panel's styling private, which is a strange thing to want from something whose
entire purpose is to be restyled from outside.
