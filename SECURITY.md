# Security

## Which version

Only the newest release is looked after.

## Reporting a hole

Please do not open a public issue for one. Use **Security → Report a vulnerability** on this
repository, which only its owner sees, and leave out tokens and other people's data.

## What is guarded against

### KAM Media Player

It shows titles, names and pictures that strangers wrote, and plays files that strangers
uploaded.

- The window is a web page that can do nothing by itself. It is sandboxed, has no Node.js,
  is refused every permission it asks for, and never goes anywhere else. It may ask the rest
  of KAM for 24 named things and no others.
- Its Content Security Policy runs only KAM's own code. Words from outside are put on the
  page as text and never as HTML.
- What is in a list at Apple Music is shown by Apple's own player, in a frame that has nothing to
  do with the rest. It can ask KAM for nothing, it cannot take the window anywhere, and no other
  address may be in a frame at all.
- Pictures come from three hosts, YouTube's, SoundCloud's and Google's, by way of KAM.
- Songs are found by yt-dlp in a process of its own, with a Python that comes with KAM and
  takes no notice of any other on the computer.
- What Spotify, Apple Music and the others play comes from Windows, by way of a small program
  that comes with KAM. It reads what Windows itself shows beside the volume, and it can press
  play, pause, next and back there, move to another place, mix, repeat, and turn that app up or
  down. It has no connection to anything and no other orders. KAM itself can also bring such an
  app to the front, if it came out of Microsoft's store and plays something.
- A link opens in your browser, and only if it is `https`. One to a playlist opens Spotify or
  Apple Music, with an address that KAM writes itself out of what kind of list it is and its
  number.
- **On your home network KAM can be reached only once you have put it on a television.** Then it waits
  at one port, 47800 if that is free, for whoever knows an address with 128 random bits in it. KAM
  writes that address into the app that it gives the Roku, or tells it to Media Assistant there, and
  everybody else gets the same answer as if nothing were there. Other addresses than those of a home network are not let in at all. Who has
  that address can do what the remote can: play, search, look at your lists, and watch. It is not
  encrypted, as a Roku app and a computer at home have no way to prove to each other who they are.
  Whoever can listen in on your Wi-Fi can see what you see.
- Media Assistant needs *Control by mobile apps* on the Roku to be *Enabled*. Everything in your Wi-Fi can
  then open apps on that Roku and press its buttons, and nothing outside of it can. Set it back to
  *Limited* when you do not play KAM there.
- The password that you chose on the Roku goes to that Roku, hashed as its page asks for it, and is
  not kept.
- `kam://join/…` does one thing: it takes the code out of the link, letters and digits only.

**The installed app is sealed.** The program knows the checksum of its own archive, and does not
open if a byte of it is another one or if something is put in its place. KAM's own Python and the
small program that asks Windows have to lie beside that archive, and are checked against it at
the start. There are no developer tools in
it, and the ways in that Chromium and Node.js have for another program are shut. On 1 January 2027
a copy was tried with one byte changed, with the archive taken apart and packed again, with its
Python changed, and with an app folder planted beside it: the first three did not open, and the
fourth was ignored.

**New versions.** KAM looks for them on its own server, fetches them by itself and puts them in
when it is closed. So nothing may be taken that only claims to be one. What the server says about a
version, its SHA-512 above all, is signed (Ed25519) with a key that is on its maker's computer and
not on the server, and the other half of that key is in every copy of KAM. Whoever broke into the
server could keep a new version from coming, and could not put another program in its place. Who
had that key could. An older version is never taken for a new one, signed or not. To Windows the
installer is **not signed**, which is why it warns the first time.

**yt-dlp.** Sites change every few weeks, so once a day KAM looks for a newer yt-dlp on PyPI,
where it is published, and uses it from the next start. It has to match the SHA-256 that PyPI
gives. That trusts PyPI and yt-dlp's authors, as installing it by hand does.

### The server

- **Sessions** have no accounts. The code is the key: six letters and digits, 887 million
  of them, and one address may try 20 a minute. Anybody inside may do anything to the queue, and
  that is what a session is. Send the code to people you would hand the remote control.
- Every action is taken apart and only what is known is passed on. Names are cut to 24
  letters and lose their markup. A room has at most 24 people, and one person 120 messages in
  five seconds.
- Nobody can have the server, or anybody's KAM, open an address of their choosing: a song in
  the queue is its number at YouTube or its page at SoundCloud, and its cover comes from
  theirs.
- **KAM Links** opens a fixed list of sites and only the pages on them that are posts. A short
  link is followed by hand, a step at a time, and each step has to be on the list as well.
  What it fetches is opened by ffmpeg, as a user without rights who can write only to a
  temporary folder.
- It never mentions anybody, whatever a caption says, and takes its answers back when the
  message is deleted.
- **The page for friends** is at an address with 24 random characters, which are in no project, and
  which the server never writes down. Any other address gets the same answer as a page that is not
  there. Whoever has it can
  fetch the installer and nothing else, and a new address makes the old one lead nowhere.
- Nothing is kept, so there is nothing to steal but the bot's token, which is a secret at the
  host and in no file of the image.

## What is not

- Somebody on your computer, as you. Everything KAM keeps is in plain files, and as the
  program is not signed, whoever changes the program itself can take the seal off.
- A site that means harm to the people whose songs it plays, beyond what Chromium's own
  sandbox does. Electron is updated with KAM.
- A session with somebody in it who wants to spoil it. Start another one.

Never commit `.env`, `server.json`, tokens or anything out of `%APPDATA%\KAM Media Player`. A
token that has been seen anywhere, Git history and logs included, has to be reset at once.
