# ruff

A [Dagger](https://dagger.io) module, written in Dang, that lints and checks
the formatting of your Python projects with [Ruff](https://docs.astral.sh/ruff),
using each project's own Ruff configuration and version.

## Requirements

Requires Dagger v1.0.0-beta.15 or later.

## Install

```sh
dagger install github.com/prairialab/dagger-ruff
```

## Projects

The module checks each **Ruff project** in your workspace separately. A project
is a directory holding a Ruff config, in the order Ruff itself reads them:

- `.ruff.toml`
- `ruff.toml`
- `pyproject.toml` with a `[tool.ruff]` table (or one of its subtables). A
  `pyproject.toml` without one configures nothing for Ruff, so it is no project.

A project is keyed by its path from the workspace root (`.` for the root).
List the projects visible from where you stand:

```sh
dagger list ruff-projects -a
```

Discovery scans the whole workspace once, reading only file names and config
text; it never runs Ruff, so listing stays fast, and what is a project does not
depend on where you run `dagger`. That has limits:

- The directories Ruff excludes by default (`.git`, `.venv`, `venv`,
  `node_modules`, `site-packages`, `dist`, `.tox`, `__pypackages__`, and the
  rest of Ruff's default `exclude` list) are never searched.
- A config inside a directory that the **nearest** enclosing config excludes
  (through `exclude` or `extend-exclude`) is not a project, and neither is
  anything below it: Ruff never descends there. Only literal string patterns
  are read, from the config's top level (a `ruff.toml`) or its `[tool.ruff]`
  table (a `pyproject.toml`). A pattern without a slash matches any path
  segment, as in Ruff.
- A directory without its own config is checked as part of the project that
  encloses it. Python files with no config at or above them are not checked.

Each project is checked from its own directory. Projects nested inside it are
excluded there (`--extend-exclude <nested>`) and checked on their own, with
their own config, so no file is checked twice. Ruff does not merge a nested
config with its parent unless the nested one says `extend = "..."`, so this
gives the same answer as running Ruff once from the root.

## Working directory

Which projects you see depends on where you run `dagger`:

- **At a project root:** that project and the projects below it.
- **Inside a project's subdirectory:** the enclosing project, plus any projects
  below where you stand. A directory the project excludes counts as its
  subdirectory, even if it holds a config of its own.
- **Outside any project:** the projects below you.

So you don't need a flag to check the project you are working in:

```sh
cd app/src && dagger check     # checks the app project
```

## The Ruff version

Ruff runs through [uv](https://docs.astral.sh/uv), which installs the requested
version into a cache volume, so each version is downloaded once:

1. the `version` setting, when set;
2. else the project's own `required-version` (a bare version such as `0.15.0`
   means exactly that version, as in Ruff; a specifier such as `>=0.15,<0.17`
   picks the newest match);
3. else the latest Ruff release.

When the `version` setting and a project's `required-version` disagree, Ruff
itself refuses to run and says so, and the check fails with that message.

The whole workspace is mounted (minus `.git`, `.venv`, `node_modules` and
anything `.gitignore` names), so a config that `extend`s one outside its
project still resolves. Ruff runs with `NO_COLOR=1`, without its cache (so
`fix` and `format` never return a `.ruff_cache`), and with
`RUFF_OUTPUT_FORMAT=concise`: one line per finding, path first, so the end of
the output that a failure message quotes still says where. Set
`RUFF_OUTPUT_FORMAT` in `environment` to change it; this also overrides an
`output-format` in your config.

Failures name the project and the step: `ruff check failed (exit 1)` or
`ruff format --check failed (exit 1)` with the end of Ruff's report. Exit 2
means Ruff could not run at all, for example on an invalid config.

## Checks

| Address                      | Runs                                             |
| ---------------------------- | ------------------------------------------------ |
| `ruff/projects/lint`         | `ruff check` in each project (`@check`)          |
| `ruff/projects/format-check` | `ruff format --check` in each project (`@check`) |

```sh
dagger check                                  # every check in the workspace
dagger check --ruff                           # every Ruff check, every project
dagger check ruff/projects/lint               # linting only, by address
dagger check --check format-check             # checks named format-check, in every module
dagger check --ruff --ruff-project=app        # one project (repeatable)
dagger check -l -a --ruff                     # list one line per project
dagger check -l -a --ruff -f=cli              # ...as flags you can paste back
```

The selected projects are checked in parallel, and every failing project is
reported.

Run the checks with `dagger check`, in CI especially: `dagger call` on a check
function does not fail the command when the check fails.

The flags for this module (see `dagger check --help`):

| Flag                    | Selects                                |
| ----------------------- | -------------------------------------- |
| `--ruff`, `--by-ruff`   | checks from this module                |
| `--ruff-project=PATH`   | one project (repeatable)               |
| `--ruff-projects`       | every project                          |
| `--check NAME`          | checks with that name, in every module |

## Fixing and formatting

Each project has two functions that return their changes as a `Changeset`,
rooted at your working directory:

- `fix` runs `ruff check --fix`. It keeps the fixes even when problems Ruff
  cannot fix remain, and leaves those for `lint` to report.
- `format` runs `ruff format`.

Neither is a generator, so they add no check to `dagger check`. Apply a
project's changes from the CLI with a Dagger script (run it from the workspace
root, since the changes are rooted where you run it):

```sh
dagger -c 'ruff | projects | get app | fix | export .'
dagger -c 'ruff | projects | get app | format | export .'
dagger -c 'ruff | projects | get . | format | modified-paths'   # preview only
```

## Using it from another module

`projects(ws)` returns a collection. Use `keys`, `get(key:)` and
`subset(keys:)` to select projects, and `batch` to run a function over the
selection:

```dang
let projects = ruff.projects(ws)
projects.keys                                    # [".", "services/api"]
run(projects.batch.lint(ws))                     # lint every project
run(projects.subset(keys: ["."]).batch.formatCheck(ws))
run(projects.get(key: ".").lint(ws))             # one project
projects.get(key: ".").fix(ws)                   # its fixes, as a Changeset
```

A check called through a dependency returns a `Check` that has not run yet.
Wrap it to run it and raise its failure:

```dang
let run(check: Check!): Void {
  if (check.pass == false) {
    raise check.error.message ?? "check failed"
  }
  null
}
```

## Settings

Set these in your workspace `dagger.toml`:

```toml
[modules.ruff]
source = "github.com/prairialab/dagger-ruff"
settings.baseImageAddress = "astral/uv:python3.12-alpine"  # default: astral/uv:python3.13-alpine; any image with uv
settings.version = "0.16.10"                              # default: "" (required-version, else latest)
settings.environment = ["RUFF_OUTPUT_FORMAT=full"]        # default: []; KEY=VALUE for Ruff
```

Or from the CLI:

```sh
dagger settings ruff version 0.16.10   # set
dagger settings -u ruff version        # unset, back to the default
dagger settings ruff                   # show every setting
```

An image without uv fails the check with a message saying so.

## Development

The end-to-end checks live in `.dagger/modules/e2e`, against the fixtures in
`.dagger/modules/e2e/fixtures` and the Python package of
[dagger/pytest](https://github.com/dagger/pytest) as a real-world smoke test:

```sh
dagger check
```

On a Windows host, the Dang SDK's `stale` check reports generated files as out
of date even right after `dagger generate`; the same tree passes it from a
Linux client. The e2e checks are unaffected.
