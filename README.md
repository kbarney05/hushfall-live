# Hushfall, live updates

These files are fetched by installed copies of the game Hushfall. There is nothing here to install by hand.

- `latest.txt` is a signed list: the newest version and the update files that lead to it.
- `packs/` holds the update files. Each one contains only what changed.
- `chronicle.json` holds what is going on in the world at the moment: events, visitors, errands.

The game checks the signature on the list and the fingerprint of every file before it uses anything from here. A file that somebody has changed is ignored.

All rights reserved by the owner of this repository. The files are here so that the game can fetch them, not to be reused.
