# novikez

novikez: a Rust dotenv file checker with a config file to validate keys.

## Overview

The program parses environment definition files and reports structural faults. When a template is supplied, it additionally compares the set of names in the subject with the set in the template. Both operations are read-only.

A fault in such a file rarely announces itself at load time. A missing name often becomes an empty string, and the consequence appears later, in an unrelated part of the application. Checking the file before start-up moves that discovery to a point where the cause is still obvious.

## Installation

The distribution consists of one file, `novikez`.

- Copy it to a location on the executable search path and grant execute permission, or
- build it from source and copy the resulting binary to that location.

Neither method requires further components.

## Usage

Structural examination of a single file:

```bash
novikez config/production.env
```

Comparison with a template, using an explicit settings file:

```bash
novikez config/production.env --example config/template.env --config ./novikez.ini
```

## Options

Stored preferences reside in `novikez.ini`. An option given at invocation replaces the stored one.

**--example PATH** names the template.

**--allow-empty NAME** exempts one name from the empty-value rule and may be repeated.

**--batch-size COUNT** sets the number of entries processed together. The maximum is 1000 items.

**--timeout SECONDS** limits the run. The default is 5 seconds.

**--port NUMBER** selects the local port, otherwise 27404.

**--config PATH** designates the settings file.

A representative settings file:

```
[rules]
allow_empty = LOG_PREFIX, PROXY_URL
timeout = 5
```

## Exit codes

- 0: ok; no fault was detected.
- 1: problems found; the report enumerates them.
- 4: bad input; a path was unreadable or an argument invalid.

## Example of the report

```
config/production.env
  L3   SMTP_HOST      value empty
  L7   FEATURE FLAGS  whitespace inside name
  L15  REDIS_URL      name repeated, later entry takes effect
  --   JWT_ISSUER     required by template, not defined
result: 4 faults
```

Line numbers refer to the subject file. Entries marked with two dashes concern names that have no line because they are absent.

## Limitations

Correctness of values lies beyond the program. It cannot establish that a host is reachable, that a password is current or that a number is within the range the application expects.

Interpolation of one variable inside another is not evaluated. A reference to an undefined variable therefore passes unnoticed unless that variable is itself listed in the template.

The template must be maintained. If a developer adds a setting to the application but not to the template, no comparison can reveal that it is missing from a deployment. Reviewing template changes together with code changes is the practical remedy.

Multi-line values, such as private keys pasted directly between quotes, are accepted when the quotes balance, although their content is not inspected. Very long files are processed in successive groups.

In short, keep the check close to the work. Run it when you add a key, and run it when you take one out. Read each line in the report. Most are quick to fix. A blank may need a real value, and a name used twice may need one of the two cut. Then run it once more. When it says all is well, you can ship with less worry. If a new team mate joins, have them run it on day one. It is a fast way to learn what the app needs to start, and it may show a gap that the rest of you no longer see.
