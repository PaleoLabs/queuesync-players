# QueueSync player catalog

This repository publishes the list of portable music players that
QueueSync knows about: how to
recognise each one, what it supports, and where its firmware comes from.
QueueSync downloads it about once a day, so new and corrected players
arrive without an app update.

**Served at:** `https://queuesync.emediadesigns.com/players/v1/catalog.json`
(and `catalog.json.sig`), from this repository by GitHub Pages.

## How it works

- `players/v1/catalog.json` is generated from QueueSync's own source and
  published by a script. **Don't edit it, and don't open pull requests
  against it:** they can't be merged.
- `catalog.json.sig` is an Ed25519 signature of the file's exact bytes.
  QueueSync only uses a catalog whose signature verifies against a key
  built into the app, and only if it's newer than the one the app came
  with. A failed or missing download changes nothing.
- `v1` is the format. A format older copies of QueueSync can't read would
  go under `v2/`, and `v1/` would keep being served.

## Adding or correcting a player

Yes please: see [CONTRIBUTING.md](CONTRIBUTING.md). Submissions go in
`contributions/`, are reviewed, and ship in the next published catalog.

## License

The compiled catalog is © PaleoLabs, all rights reserved (see
[LICENSE](LICENSE)). Contributions are dedicated to the public domain
(CC0 1.0).
