# Collections

One directory per published collection **version**. Nothing here is ever edited
or deleted once merged — a correction is a new version.

```
collections/
  example-1/
  example-2/    <- supersedes example-1
```

The naming suffix is deliberately visible rather than hidden in metadata, so it
is obvious from a file path alone which version something is.

The `foda-1` collection is published by the Pages workflow at
<https://analect.callerscompendium.com/collections/manifest.json>, in four
versions: `foda-1-1`, `foda-1-2`, which supersedes it, `foda-1-3`, which
supersedes `foda-1-2`, and `foda-1-4`, which supersedes `foda-1-3` with one
figure changed. The feed is
signed with a detached Ed25519 signature and contains immutable, dance-only
archives (Caller's Compendium archive format, schemaVersion 1 to 8; the
encoder writes the lowest version a file needs) for CallersCompendium PR #1007.

The `foda-2` collection (*Free and Open Dancing for All Vol. 2*) is published
the same way, as `foda-2-1` and `foda-2-2`, which supersedes it.

The `easy-contras` collection (*Easy Contra Dances, Compiled by Michael
Fuerst*) is published as `easy-contras-1`, `easy-contras-2`, which
supersedes it with one figure corrected, and `easy-contras-3`, which supersedes
`easy-contras-2`.

The `midwest-folklore` collection (*Midwest Folklore and other dances*,
compiled by Michael Fuerst) is published the same way, as
`midwest-folklore-1`: choreography only, with no permission grant. Its 3
squares and its English waltz first became readable in app 0.11.0.

The `son-of-shadrack` collection (*Son of Shadrack and Other Dances*, Tony
Parkes) is published the same way, as `son-of-shadrack-1`: choreography only,
with no permission grant. Its 11 squares first became readable in app 0.11.0.

The `one-good-turn` collection (*One Good Turn Deserves Another*, Melanie
Axel-Lute, 2006) is published the same way, as `one-good-turn-1`:
choreography only, with no permission grant. Its 61 dances are built with
compendium_core v1.0.0.

The `northwest` collection (*Contra Dancing in the Northwest*, Penn Fix, 1991)
is published the same way, as `northwest-1`: choreography only, with no
permission grant. Its 35 dances are built with compendium_core v1.0.0.

`easy-contras-3`, `foda-1-3`, `foda-1-4` and `foda-2-2` are built with compendium_core
v1.0.0. Since they were published the catalog as a whole needs app 1.0.0 or
later (the manifest's `minReaderVersion`): an older app is told to update.

Each version directory also contains the publication inputs:

```
collections/foda-1-2/
  archive.json       # app export; source metadata is mapped out for v1
  collection.json    # immutable identity, title, capabilities, licence
  permission.json    # who granted commentary, on what terms, and which fields
```

`permission.json` is only present when a collection carries commentary. A
choreography-only collection records "No grant: choreography only" in the
`permission` object of its `collection.json` instead.

The generated archive contains dances and only the choreographers they
reference. The publisher maps published sources, source citations and import
provenance out of it. Programs, venues, tags, custom fields, and embedded
published-collection provenance are refused by the publication gate. Commentary is never silently removed: every populated
publishable field must be covered by the permission declaration, and custom
field content is refused because the app's v1 reader does not import it.

Archives and their manifest entries are immutable. A correction is a new
visible version directory with `supersedes` pointing to the version it
replaces (`foda-1-2` supersedes `foda-1-1`); the generator derives the archive
byte count, SHA-256, dance count, and URL from the generated artifact rather
than trusting metadata.

The Pages job needs the maintainer-held `ANALECT_SIGNING_KEY_B64`
secret. The private key is never committed or printed.
