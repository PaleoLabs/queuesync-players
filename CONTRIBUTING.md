# Contributing a player

Thank you. Reports from people who own a player are how QueueSync learns
about devices nobody here has.

## The easy way: export from QueueSync

If you set up your player in QueueSync (**Settings › Players › Custom
Players**), select it and click **Export…**. Write in **Notes** which
firmware it runs and what you tested, and save the file. Then
[open a "Submit a player" issue](https://github.com/PaleoLabs/queuesync-players/issues/new?template=submit-a-player.yml)
and attach the file. No pull request needed.

## Or by pull request

Open a pull request that adds **one file** under `contributions/`, named
after the player, for example `contributions/fiio-jm21.json` or
`contributions/fiio-jm21.md`. Either:

- **A file exported from QueueSync** (above), as it is, or
- **A player definition** in the same shape as an entry in
  `players/v1/catalog.json` (copy the closest player and change it), or
- **Plain notes**, if JSON isn't your thing: the make and model, how it
  connects (a card, USB storage, or MTP), the folders it reads music and
  playlists from, the playlist format it accepts, the file formats it
  plays, and anything that surprised you.

Either way, say **what you tested and how**: the firmware version, what
you copied onto it, and what worked and what didn't. Anything you didn't
try yourself, mark as not tested.

If your player is like one already listed (the same maker's platform or
chip, such as HiBy's other players on the R1's platform), say which. It
may then be added on that family's shared base, so it gets the family's
fixes too. What you found that differs stays with your player alone.

Please don't edit `players/v1/catalog.json`: it's generated, and changes
there can't be merged.

## What happens next

Submissions are reviewed and checked against what's already known. What's
accepted goes into QueueSync's catalog with your name credited as a
source (or anonymously, if you ask), marked as reported by users until it
can be checked on a device. Your pull request is then merged for the
record, and the next published catalog includes it.

## The rights you give

By submitting, you confirm that the contribution is your own work (or
facts you checked yourself), that you have the right to give it, and you
dedicate it to the public domain under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). That lets
it be used in QueueSync, in this catalog, and anywhere else, now and
later, without asking you again.

Don't include anything you don't have the right to share, such as
firmware files, manuals copied word for word, or other people's private
details.
