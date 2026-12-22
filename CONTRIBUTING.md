# Help QueueSync support your player

Nobody can own every music player. If you have one QueueSync hasn't been
tested on, you can make it work better for everyone else who owns one. No
code needed: just your player and a short form.

| Your player | What to do |
| --- | --- |
| **Is in QueueSync's list** | **[Say how it works →](https://github.com/PaleoLabs/queuesync-players/issues/new?template=report-a-player.yml)** |
| **Isn't in the list** | **[Send it in →](https://github.com/PaleoLabs/queuesync-players/issues/new?template=submit-a-player.yml)** |

The forms need a free GitHub account, and what you write there is public,
next to your GitHub username.

**No GitHub account?** Email
[support@emediadesigns.com](mailto:support@emediadesigns.com) instead. Say
which player and firmware you have and what worked, and attach the exported
file if you have one.

## Your player is in the list

Sync some music, play it, then
[say how it went](https://github.com/PaleoLabs/queuesync-players/issues/new?template=report-a-player.yml).

"Everything works" is one of the most useful things you can send: it's how a
player goes from "should work" to "tested". If something's off, such as
missing covers or playlists that don't show up, that's just as useful.

## Your player isn't in the list

1. **Set it up.** In QueueSync, choose **Player › New Custom Player…** and
   answer the questions.
2. **Try it.** Sync a few albums and a playlist, then look for them on the
   player.
3. **Export it.** In **QueueSync › Settings › Players**, select it under
   **Custom Players** and click **Export…**.
4. **Send it.**
   [Open the form](https://github.com/PaleoLabs/queuesync-players/issues/new?template=submit-a-player.yml),
   drag the file in and submit it.

It doesn't have to be perfect. If playlists don't work yet, send it anyway
and say so.

**Stuck, or no file?** Use the same form and write what you know: which
folder the player reads music from, which file formats it plays, how it loads
playlists. A link to its manual helps too.

## What happens next

Each player is checked against what's already known about it. If something's
unclear, you'll get a question on your issue or by email. Once it's accepted,
it's built in for everyone: QueueSync picks up new players by itself, without
an app update. You're credited by your GitHub username, or not at all if
you'd rather. If you emailed, you're only credited if you ask.

## The small print

By sending something in, you confirm that it's your own work, or facts you
checked yourself, and you dedicate it to the public domain under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). That lets it
be used in QueueSync, in this list and anywhere else, without asking you
again.

Please don't send firmware files, copied manual pages (a link is fine) or
anyone's private details.

<details>
<summary><b>Prefer a pull request?</b></summary>

Add **one file** to `contributions/`, named after the player, such as
`contributions/fiio-jm21.json`. It can be:

- a file exported from QueueSync, as it is,
- a definition in the same shape as an entry in `players/v1/catalog.json`
  (copy the closest player and change it), or
- plain notes in a `.md` file: how the player connects, its music and
  playlist folders, and the playlist and audio formats it reads.

Say which firmware version you used, what worked, what didn't and what you
didn't try. If your player is built on the same platform as one already
listed, say which: it can then share that player's fixes.

Please don't edit `players/v1/catalog.json`. It's generated and signed, so
changes to it can't be merged.

</details>
