# Privacy

Effective: 2 January 2027

KAM has no accounts, no advertising and no telemetry. Nothing about you, or what you listen
to, is sent to the people who wrote it. What follows is everything it keeps and everybody it
asks.

## KAM Media Player, on your computer

### What it keeps

In `%APPDATA%\KAM Media Player`, and nowhere else:

| | |
|---|---|
| `library.json` | Favourites, playlists, also those you brought over and the links to those that play elsewhere, the last 300 songs played, what ∞ has learned, your settings, the name you chose for sessions, what was on when you closed it, and where its window was |
| `pictures` | The pictures that you gave your playlists, as the square that you see there and not as the photo that it came from. One that is on no playlist any more is deleted when KAM is opened |
| `artists.json` | Of whoever you have played: how many they are, where they are from and what people call their music, for 60 days |
| `visuals` | What was worked out about the songs you heard last, for their visualisations: numbers, not sound, and never more than 25MB |
| `tv.json` | Once KAM is on a television: what that Roku is called and where it is on your network, the address that it finds KAM at, and how large a picture your computer can make. Not its password |
| `finder` | A newer yt-dlp than the one it came with, when there is one |
| `log.txt` | What it did since it was opened, and what went wrong, with the names of songs. How often other music apps said where they are in a song, and not which one it was. Empty again at the next start |

The rest of that folder is Chromium's own: compiled code, and covers it has shown.

A song has a file only while it is on, next, or was just on, in a folder called
`kam-playing-` and eight letters among Windows' temporary files. Closing KAM deletes them,
and if it did not get to, the next start does.

Uninstalling KAM leaves its folder, so that your playlists are there if you come back.
Delete the folder and everything is gone. **Look before you share it**: it is a record of
what you listen to.

### What ∞ learns

Your thumbs, your hearts, and of the last 600 songs which you heard to the end and which you
skipped. KAM works out from that what to play next, on your computer, and it goes nowhere. It
learns nothing from what the others do in a session. **Start again** in the settings forgets
all of it at once.

### What your other apps play

Windows knows what each app on your computer is playing, and shows it beside the volume. KAM
reads the same: what the song is called, who it is by, its album and cover, and where in it you
are. In a browser it takes only what has a square cover, as music does and videos do not. You can
switch this off in the settings, and then KAM does not ask Windows at all.

Nobody learns of it, with one exception. A visualisation needs the sound of a song, and KAM does
not touch the sound of another app. So while you are looking at one, KAM finds that song by its
name at YouTube or SoundCloud, as it does with every other. With the visualisation set to *None*
or the window out of sight it does not.

### What is on your television

KAM looks for a Roku only when you press the button for it, and it asks your home network and nobody
else. The picture and the sound go from your computer to the Roku over your own Wi-Fi, a few seconds
at a time, and are kept by neither. What you press there and search for goes to your computer. The
Roku itself may tell Roku that an app is open on it, and for how long: that is in their notice.

Media Assistant is somebody else's app. KAM tells it an address in your own network and that what is
there comes from KAM Media Player, and not what a song is called. Its [source](https://github.com/MedievalApple/Media-Assistant) is
public, and the version that was read for this, 1.3.1, asks nobody but that address for anything.

### What you bring over

A file from Spotify, Apple or anywhere else is read on your computer and goes nowhere. Such a
file can have your address in it, what you paid and everything you ever listened to. KAM opens
only the parts that hold playlists, and keeps the names of the songs, who they are by and how
long they are. It keeps no copy of the file and does not change it.

KAM has no way into your account there: you ask for the file on Spotify's or Apple's own page,
in your own browser.

Of a playlist that you give it as a link, KAM keeps that link and the name you gave it. It opens
in the app it is from. What is in a list at Apple Music is also shown in KAM, by Apple's own
player in a frame of its own, as on any page that has one. KAM does not look into it.

### Whom it asks

| | What for | What they learn |
|---|---|---|
| YouTube | Search, what to finish your words with, songs, covers, songs like this one. A song out of a list you brought over is looked for by its name when it is its turn, or when you come to it while you choose the recordings, and not before | What you search for and play, from your internet address, as if you visited |
| SoundCloud | Search, songs, covers, songs like this one | The same |
| ListenBrainz | Who is on a song that you play, if KAM has not asked about them in the last 60 days. And which songs go together, for ∞, each time fewer than three are still to come | The name of that song and who it is by. For ∞ the names of at most twelve songs: the one that is on, some from your queue, and a few that you love. Where it knows too little, also of those that YouTube or SoundCloud suggest. Nothing that says who you are, but your internet address |
| MusicBrainz | How many people are in a band, where they are from and what people call their music, just as seldom | The names of artists |
| Spotify, Apple Music, Deezer, Tidal | The name of a song, when you paste a link to one. Not for a playlist or an album | That link |
| Apple Music | The songs of a list there, while you have it open or it stands beside the visualisation | Which list you look at, from your internet address. Its player keeps its own cookies, in KAM and nowhere else |
| KAM's own server | Whether there is a new version of KAM, when it is opened and every four hours, and what is new in it | That somebody at your address has KAM, which is not written down |
| PyPI | Whether there is a new yt-dlp, once a day | That somebody at your address looked |
| Your session server | Only while you listen together | See below |

Each has its own privacy notice, and each sees your internet address, as every website does.

ListenBrainz and MusicBrainz ask every app to say which one it is and where its makers can be
reached. So those two learn that it is KAM, which version, and the address of its page on GitHub.
That is the same for everybody who has that version.

## Listening together

A session goes through a small server that whoever gave you KAM is running. While you are in
one it knows the name you typed, the queue, who added which song, and who pressed what, and
tells the others in the session. It knows your internet address, to count how many codes one
address tries in a minute. No sound goes through it.

It keeps all of that in memory only. A session is forgotten three minutes after the last
person leaves, and nothing is written to a disk or to a log.

Whoever was given the address of the installer fetches it from the same server. Its log says then
that KAM was fetched, and not by whom.

Anybody who has the code can join. Leave, start another, and the old code leads nowhere.

## KAM Links, on Discord

With Message Content Intent switched on, the bot is sent the messages in the channels it can
see. It looks for links to the sites it knows, and does nothing with any others. For a message
with such a link it fetches what is in the post and answers. It remembers which answer belongs
to which message, for the last 500 and in memory, so that deleting yours deletes its own.

- It keeps no messages, no names and nobody's history.
- Its log says which site, how large and how long it took. Not who asked, where, or for what.
- A video or a picture is a file on the server for the seconds it takes to fetch and send.
- After that only Discord has it, in the message. What people see comes from an address on the
  server, which hands the file on from Discord when Discord's own servers ask for it, and keeps
  no copy. They ask for everybody, so the server never learns who is looking. Delete the message
  and the address leads nowhere.
- It counts links for each person for five minutes, so that nobody can keep it busy.

The site a link leads to sees a request from the server, without who posted it: the parts of
a link that say who shared it are taken off first.

## Whoever runs a server

Every server is somebody's own, with their own accounts at Fly and Discord. They are the one
to ask about it, and they are responsible for it. This project runs none for the public and
receives nothing from any of them. The company whose computers it runs on sees connections as
any host does.
