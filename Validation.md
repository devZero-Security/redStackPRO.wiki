<!-- markdownlint-disable MD041 -->

The canvas validates as you work. Findings appear in the bar along the bottom,
and the counts sit in the toolbar beside the provider selector. The compiler
refuses to run while any error is present, so the Export panel will not give you
a download until they are gone.

## Fix a finding

**1. Read the counts** in the toolbar: errors, warnings, info.

**2. Read the finding** in the bar at the bottom. Each one names the code, the
object it is about, what is wrong, and what to do. The second line is the remedy.

**3. Go to the thing it names.** A finding about one field is shown beside that
field in the Inspector. A finding about the whole topology opens Topology
settings, which is the Inspector with nothing selected.

**4. Fix it and watch the count drop.** Validation reruns on every change.

## What the three severities mean

- **Error** blocks the export. The compiler will not run.
- **Warning** does not block anything, but is worth reading before you deploy.
- **Info** is a notice. The export is fine, it may just not be what you expected.
  `CAP005` is the common one: a Windows 10 or 11 host boots Windows Server 2022
  on GCP and AWS, because those clouds offer no client Windows.

## The ones you will actually hit

- **`RDR001`** a redirector has no domain, or its domain is still a placeholder.
  Shipped examples with a redirector arrive one field short on purpose. Supply a
  domain you control. A hostname containing `example`, `change-me`, `changeme` or
  `your-domain` counts as a placeholder and still raises it.
- **`SCH001`** a value the schema rejects: a malformed CIDR, address, prefix, URI
  prefix or header name. The message names the field and gives an example.
- **`MGT001`** a host nothing manages and nothing can reach. Offense only; a
  defense range's hosts sit on an isolated lab subnet and are exempt.
- **`EXP002`** a teamserver, collector or operator holding a public address.
  Public addresses belong on redirectors and jumpboxes.
- **`EXP003`** a host in a segment with `egress: none` that still needs a package.
  Nothing installs offline.
- **`FRT001` and `FRT002`** two redirector paths that cannot both work. See
  [[Redirectors and Cover Stories]].

## Compiling a shipped example from the command line

A blueprint with a redirector needs a domain, same as in the canvas:

    redstackpro compile <blueprint> --hostname <your domain> -o export

## Every code

This page covers the families you meet. The full list, with the exact text of
every code and the families this page does not mention, is in the reference
manual: [docs/validation.md](https://github.com/devZero-Security/redStackPRO/blob/main/docs/validation.md).

