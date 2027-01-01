# KAM Media Player

**A music player that you watch, not just listen to.** A Windows app: search for a
song, press it, and it plays, with eighteen visualisations that run off a real
analysis of the track. Friends can join in, and everybody hears the same second and
sees the same picture.

![KAM playing, with the stick men on a stage](docs/img/player.webp)

I built this for the jam sessions. Putting music on with friends should feel like
everyone is in the same room around the same speaker, and instead it is a queue with a
progress bar and a text channel to stare at. The song is shared but the experience is
not.

What I kept coming back to was Windows Media Player. Not the player, the
visualisers - you would put an album on, go full screen, and watch it. The music
was doing something to the screen and you would just sit there with it. Nobody
makes that any more, and nothing makes it for a room of people at once.

The catch with doing that together is that everyone is watching at the same time.
Drive the animation from each person's own clock and everybody sees a different
picture, it carries on moving while the track is paused, and one seek puts the whole
room out. So nothing here reads the clock on the wall. KAM listens to the whole song
once, writes down its beats, its drums, its sections, its mood and sixteen bands of its
spectrum, and every visualisation looks that up by how far into the song it is. Same
song, same second, same picture, on every screen.

That is the whole idea: press play, go full screen, and everyone is watching the
same thing.

## What it does

| | |
|:--:|:--:|
| ![Home](docs/img/home.webp) | ![Search](docs/img/search.webp) |
| **Carry on** from the second you closed it | **Search** your own music, YouTube and SoundCloud, press a song, hear it |
| ![Playlists out of a file from Spotify](docs/img/bring.webp) | ![One of them](docs/img/playlist.webp) |
| **Bring your playlists over** from Spotify and Apple Music | **All of it in one place**: play them, shuffle them, mix them with anything else |
| ![Listening together](docs/img/together.webp) | ![Pocket size](docs/img/pocket.webp) |
| **Listen together**: send a code, and anybody can add songs | **Pocket size**: a wheel, a click, and always on top |

- **Search and press**, or paste a link: a song or a whole playlist from YouTube or
  SoundCloud, or a song from Spotify, Apple Music, Deezer or Tidal, whose name is read
  and looked for.
- **Your playlists from Spotify and Apple Music.** Both give you a copy of your own playlists
  when you ask for it. Drop that file on KAM and they are here, liked songs as well, and the
  search looks in them too. KAM finds each song when it is its turn, and you sign in to
  nothing. A library out of iTunes, a table, or a text with a song on every line works too.
- **A queue, favourites, playlists, shuffle and loop**, one song blended into the next,
  every song at the same loudness, and more songs like these when the queue runs out.
- **Pocket size** is an iPod that stays on top of everything else. Turn the wheel for the
  volume, press the middle for the next visualisation, hold it for your music.
- **Listen together** with up to 24 people. Everybody's own KAM plays the song and a small
  server keeps them in step: 4 to 17 milliseconds apart, measured.
- **Nothing is stored.** A song has a file while it is on, next, or was just on. What stays
  is yours, on your computer: favourites, playlists and what you played.
- **No account, no advertising, no telemetry.** [PRIVACY.md](PRIVACY.md) says who is asked
  what.
- The media keys, Windows' own media panel, and a button at the top when there is a new
  version.

## The stick men know who is singing

![Nine acts, dressed as themselves](docs/img/stickmen-acts.webp)

227 acts are dressed as themselves and everybody else gets clothes of their own. Whoever
sings is in front with a microphone, a band has its instruments, and the dancers are
behind them and dimmed. There are 289 dances in 20 styles, and every song is choreographed
before it starts: a dance for the chorus that comes back every time, everybody down before
the drop, and a pose to finish on. More than a hundred songs have a dance of
their own, and get it.

![Nine of the dances: a tango, a hopak, a conga, a kick line, a hornpipe, cheerleaders, a swan, canes and the Y.M.C.A.](docs/img/stickmen-dances.webp)

![Twenty-five of the fifty places they dance in](docs/img/stickmen-stages.webp)

The other seventeen, with what each one does and why, are in
**[the gallery](docs/VISUALS.md)**. Here are six:

| | |
|:--:|:--:|
| ![Vinyl](docs/img/vinyl.webp) | ![Terrain](docs/img/terrain.webp) |
| **Vinyl** - the song as a record, its own loudness cut into the grooves | **Terrain** - the song as a landscape, flown over as it is heard |
| ![Alchemy](docs/img/alchemy.webp) | ![Kaleidoscope](docs/img/kaleidoscope.webp) |
| **Alchemy** - matter falling into a black hole | **Kaleidoscope** - coloured glass, a piece for each band |
| ![Fireflies](docs/img/fireflies.webp) | ![Aurora](docs/img/aurora.webp) |
| **Fireflies** - they gather into figures when the song gets loud | **Aurora** - curtains of light over a frozen lake |

Every song and cover in these pictures is made up or KAM's own.

## KAM Links, the Discord half

KAM began as an Activity inside Discord. Playing music there needed a server, and
YouTube refuses servers, so the music moved to the app. What stayed is a small bot with one
job: **paste a link to a post, and its video or its pictures are there in the chat.** TikTok,
Instagram, Threads, X, Bluesky and Pinterest by themselves, and Facebook's videos. Snapchat,
Tumblr and Reddit when asked with `/kam`, and with less luck. Delete your message and what it
brought goes too.

It runs beside the sessions, on the same small server.

## Get it

**[Download the installer](https://github.com/Ari-Joon/KAM-Media-Player/releases/latest)**
for Windows 10 and 11: the file that ends in `setup.exe`, 122 MB. It installs KAM for you
alone, with a shortcut on the desktop.

Windows warns you the first time that it does not know this app, because it is not signed,
which costs money every year. Press **More info** and then **Run anyway**. From then on a
button at the top of KAM says when there is a new version.

This page is for getting KAM and reading about it. Its code is not public, and the app does not
open when somebody has changed it. If you have it from anywhere else, it is not KAM.

## Before you use it

KAM is free of charge and for private use. It is not in any app store, and there is a
reason: **there is no free licensed way to the sound of a song.** KAM fetches it with
yt-dlp, which YouTube's and SoundCloud's terms do not allow. Not charging for it does not
change that. [MEDIA_POLICY.md](MEDIA_POLICY.md) says exactly what is done and what is not:
no accounts, no cookies, no proxies, and nothing that pretends to be somebody else.

## When something is wrong

**A song takes several seconds to start.** YouTube says where some songs are and opens
them only after as long as an advertisement would have taken. KAM waits for that, and looks
for the same recording on SoundCloud meanwhile. Whichever comes first is played.

**YouTube asks to check that you are not a robot.** That is about your internet connection
and wears off by itself. KAM leaves YouTube alone for a while and plays from SoundCloud.
It does not try to get round it.

**A song cannot be had.** KAM says why and goes on with the next one. If that happens with
every song, the sites have changed: KAM looks for a newer yt-dlp by itself, and uses it the
next time it is opened.

**It plays the wrong recording of a song you brought over.** Only its name came with it, and KAM
takes what fits that name best. *Try another recording*, in the song's menu, takes the next
best, in every list that the song is in.

**It says that a part of it is missing, or is not as it was made.** Install it again. Your
songs and playlists stay.

**Anything else** is in `%APPDATA%\KAM Media Player\log.txt`, which starts empty each
time KAM is opened. It has the names of songs in it, so look before you share it. Then
[say what happened](https://github.com/Ari-Joon/KAM-Media-Player/issues).

## More to read

- [docs/VISUALS.md](docs/VISUALS.md): the eighteen visualisations
- [MEDIA_POLICY.md](MEDIA_POLICY.md): where the sound, the videos and the pictures come from
- [PRIVACY.md](PRIVACY.md): what is kept, and who is asked what
- [SECURITY.md](SECURITY.md): what is guarded against, and how to report a hole
- [APP_TERMS.md](APP_TERMS.md): terms for whoever runs a server for others
- [CHANGELOG.md](CHANGELOG.md): what changed when
- [LICENSE](LICENSE): what you may do with it, and what needs asking first
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md): what KAM is made with

Discord, YouTube, SoundCloud, Apple Music, iTunes, Spotify, Deezer, Tidal, TikTok, Instagram,
iPod, Windows and Windows Media Player are trademarks of their respective owners. KAM is
not affiliated with or endorsed by any of them, nor by any artist whose clothes a stick man
wears.
