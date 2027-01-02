# Where the sound, the videos and the pictures come from

This describes the software accurately. It is not legal advice.

## The short version

| What | How | Allowed by their terms? |
|---|---|---|
| The sound of a song from YouTube | yt-dlp | **No** |
| The sound of a song from SoundCloud | yt-dlp | **No** |
| Search on both, covers, songs like this one | The same way their own pages ask | Not offered for this |
| Spotify, Apple Music, Deezer, Tidal | The name of a pasted song, from the address each offers for that | Yes. No sound is taken from them |
| What their apps play on your computer | They play it themselves, with your subscription. Windows tells every program what it is called and passes on play, pause and next | KAM asks neither of them for anything |
| Playlists and albums there, by link | The link is kept and opens in their own app. KAM does not read them: both forbid that | Yes |
| What is in a list at Apple Music | Shown by the small player that Apple hands out for other people's pages, as it is, in a frame of its own. Spotify's is not used: its terms leave out apps that also play from elsewhere | Yes. Apple says nothing of apps |
| Playlists there, as a list of KAM's own | You play your list in its own app, Windows says what each song is called, and KAM looks for a recording on YouTube or SoundCloud. Beside Apple Music KAM presses next by itself for as long as you have it go through the list. Beside Spotify every next is a press of yours, and nothing is written down while you are not on that page | **Not clear** for Apple Music, see below. For the recordings, see above |
| Playlists there, by file | The copy of their own data that both give to whoever asks for it, read on your computer | Yes |
| Which songs go together, for ∞ | The open data of ListenBrainz, which is in the public domain, one question a second | Yes |
| KAM on a Roku, in Media Assistant | That app, out of Roku's store, plays the address that it is told. KAM tells it one of your own computer, over your own network | That is what it is there for. For the music in it, see above |
| KAM's own app on a Roku | It shows the same film, and is put on your own Roku in its developer mode. It takes nothing from YouTube or SoundCloud itself | Roku's agreement lets people try out their own apps on their own Roku, not for money and not for others. They may not infringe anybody's rights, Roku can end it at any time, and whoever made the app answers for it. KAM is not in Roku's store, for the reason below |
| Who is on a song, how many they are, where they are from and what people call their music | The public doors of MusicBrainz and ListenBrainz, one question a second | Yes, for as long as nobody is paid. See below |
| Videos and pictures in KAM Links | yt-dlp, and then sent to the channel as files | **No**, on most of the sites |

So this is software for private use, by its maker and their friends. It is not offered for
download, not in an app store and not for sale, and that is the reason. Courts have decided
against sites that offered the public such tools, in
[England in 2021](https://www.scl.org/12206-high-court-orders-isps-to-block-streamrippers-and-cyberlockers/)
and in [Germany in 2024](https://heise.de/-10179284). **Not charging for it does not change it.** No money
involved makes trouble much less likely, but the terms are about how the sound is obtained,
not about who profits.

There is no free licensed way to do the same. YouTube offers none for sound by itself.
SoundCloud gives keys to its official API only to people with a paid Artist Pro
subscription. Anybody who means to offer KAM to the public needs a licensed source first,
and the place for it is `app/worker/songs.py`, the one file that knows where songs come from.

### Going through your own list

Spotify's rules name "any automated means (including bots, scrapers, and spiders)" for collecting
information, so KAM does not do that there. Apple's terms are against an "automated process" that
copies or analyses its content. They say nothing of Windows' media keys, or of what the songs in your
own list are called, and only their names and lengths are written down: no sound, no cover, nothing of
anybody else's. Whether pressing next by itself falls under it nobody has decided. Who does not want to find
out presses next in Apple Music by hand: KAM writes the songs down just the same.

### What people call their music

Names, and who was in which band, are in the public domain at MusicBrainz. The words that people put to
an artist, "mbalax" or "synth-pop", are [theirs under CC BY-NC-SA 3.0](https://musicbrainz.org/doc/About/Data_License):
with their name on it, and not for money. KAM is not for money. **A version that is sold would have to
become a [supporter of the MetaBrainz Foundation](https://metabrainz.org/supporters/account-type), or do
without them.** The same goes for asking their server at all.

## What KAM Media Player does

It runs on your computer, and your computer asks the sites. A song that is on, or next, is
fetched into a temporary folder, played from there, listened to once for the visualisations,
and deleted when it is no longer on, next or just before. What remains of it is numbers:
beats, sections and levels, from which no sound can be made again.

In a session every listener's own KAM does this for itself. No sound passes from one to
another, or through the server.

On a television your computer plays the song: it fetches it as it always does, draws the
visualisation for it, and sends both to your own Roku as a film, two seconds at a time. Neither of
them keeps it. What Spotify or Apple Music plays is never sent there.

While another app plays, its sound is its own, from beginning to end. KAM does not record it,
listen to it or change it. To draw such a song, KAM fetches its own copy of it from YouTube or
SoundCloud, as in the first lines of the table, and listens to that.

## What KAM Links does

Somebody posts a link to a post. The server fetches its video or its pictures, makes them
small enough for Discord if it has to, sends them to that channel, and deletes them. It knows
a fixed list of sites and opens nothing else. YouTube, Twitch, Streamable, Vimeo and Medal are
not on it, because Discord has their own players. Deleting the message with the link deletes
what came with it.

## What it does not do

KAM does not get round a refusal.

- No accounts, no cookies and no signing in.
- No proxies, and nothing else that disguises where a request comes from.
- No answering of a "check that you are not a robot", by machine or otherwise. The site is
  left alone until it passes.
- Songs that are locked, or sold and not streamed, are not unlocked.

YouTube opens some songs only once the time of an advertisement has gone by. KAM waits that
long.

## What the licence does not grant

KAM's licence is about KAM. It grants nothing in music, videos, artwork,
trademarks or anybody else's service.

- https://www.youtube.com/t/terms
- https://soundcloud.com/terms-of-use
- https://developers.soundcloud.com/docs/api/terms-of-use
- https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service

Whoever runs a copy is responsible for the terms of the sites it asks, for copyright and
related rights, and for taking down what they are asked to take down, where they live.
