# What KAM is made with

KAM's own [licence](LICENSE) covers KAM. What it is made with keeps its own licences. This is a summary: the licence texts come with each part.

## In the app that is installed

| | Version | Licence |
| --- | ---: | --- |
| [Electron](https://www.electronjs.org), with Chromium and Node.js in it | 44.4.1 | MIT; the rest is in `LICENSES.chromium.html` beside KAM |
| [electron-updater](https://www.electron.build) | 6.8.11 | MIT |
| [Python](https://www.python.org) | 3.12 | PSF-2.0, in `resources\python\LICENSE.txt` |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | 2026.12.12 | Unlicense |
| yt-dlp-ejs | 0.9.0 | Unlicense, MIT and ISC |
| brotli | 1.2.1 | MIT |
| certifi | 2026.11.20 | MPL-2.0 |
| charset-normalizer | 3.5.3 | MIT |
| idna | 3.22 | BSD-3-Clause |
| pycryptodomex | 3.24.2 | BSD-2-Clause, and public domain |
| requests | 2.34.2 | Apache-2.0 |
| urllib3 | 2.8.1 | MIT |
| websockets | 17.4 | BSD-3-Clause |

The Python and what is below it are what `npm run bundle` found on 31 December 2026: it takes
the newest. They run as a program of their own that KAM starts. KAM fetches newer versions of
yt-dlp by itself. mutagen, which yt-dlp writes covers into files with, is left out: KAM keeps
no files.

## What ∞ and the dancing go by

Which songs go together, how many people know them, who is on them, where those are from and what
kind of music it is comes from [ListenBrainz](https://listenbrainz.org) and
[MusicBrainz](https://musicbrainz.org), by the MetaBrainz Foundation and everybody who gives their
evenings to it. The data is in the public domain (CC0), but for the words that people put to an
artist or a song, which are under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/).
None of it is in KAM: it asks. What it was told of an artist it keeps on your computer for 60 days, and
the rest until it is closed.

## On the server

| | Version | Licence |
| --- | ---: | --- |
| [Node.js](https://nodejs.org) | 22 | MIT |
| [discord.js](https://discord.js.org) | 14 | Apache-2.0 |
| [ws](https://github.com/websockets/ws) | 8 | MIT |
| Python with yt-dlp, as above | 3.13 | |
| [ffmpeg](https://ffmpeg.org/legal.html), from [static-ffmpeg](https://github.com/wader/static-ffmpeg) | 9.1 | GPL, as it is built there |
| Debian 13 | | Each package its own |

Whoever hands out an image or an installer they built has to pass on the notices of what is in
it.

## To build and test it

[electron-builder](https://www.electron.build) and [esbuild](https://esbuild.github.io), both
MIT. 

No music, videos, album covers or logos of the services are in KAM or on this page, other than the
small marks that say which site a song is from.
