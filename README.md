# QueueSync player catalog

The list of portable music players that QueueSync, a Mac app, can sync:
how to recognise each one, what it supports, and where its firmware comes
from. QueueSync downloads it about once a day, so new and corrected players
arrive without an app update.

## Own a player? You can help

- **It's in QueueSync's list:**
  [send a player report](https://github.com/PaleoLabs/queuesync-players/issues/new?template=report-a-player.yml)
- **It isn't:**
  [send it in](https://github.com/PaleoLabs/queuesync-players/issues/new?template=submit-a-player.yml)

Both are short forms. [How it works, step by step](CONTRIBUTING.md).

## How it works

**Served at:** `https://queuesync.emediadesigns.com/players/v1/catalog.json`
(and `catalog.json.sig`), from this repository by GitHub Pages.

- `players/v1/catalog.json` is generated from QueueSync's own source and
  published by a script. **Don't edit it, and don't open pull requests
  against it:** they can't be merged.
- `catalog.json.sig` is an Ed25519 signature of the file's exact bytes.
  QueueSync only uses a catalog whose signature verifies against a key
  built into the app, and only if it's newer than the one the app came
  with. A failed or missing download changes nothing.
- `v1` is the format. A format older copies of QueueSync can't read would
  go under `v2/`, and `v1/` would keep being served.

## License

Copyright © 2026 PaleoLabs and QueueSync contributors.

The player catalog is free and open source, like QueueSync itself, under the
[GNU General Public License v3.0](LICENSE).
