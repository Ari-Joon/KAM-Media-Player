# The visualisations

Eighteen of them, plus a **None** entry for people who want the player without the light
show. Every one is Canvas 2D. There is no WebGL path, and reinstating one would reinstate the
failure modes that removing it fixed.

## What they all share

Every visualisation reads the same score of the song: its beats
and bars, every kick, snare and hi-hat with how hard it was, its sections, a mood, seven dense
lanes - energy, punch, brightness, flux, bass, mid, treble - and sixteen bands of its spectrum,
all looked up by how far into the song it is.

![From song to score](pipeline.svg)

**Motion comes from the score, never the clock on the wall.** Several people watch one song
together. Anything driven by `performance.now()` keeps running through a pause, ignores a seek,
and sits at a different point for everybody. The tests draw every visualisation twice over the
same seconds of a song with clocks hours apart, and fail if the two pictures differ. The one
exception is how long the last frame took, which is a fact about the computer and not about the
music.

**They are on the beat.** Not on a steady grid from the average tempo, which in 14 of 23 songs
left between 22 and 68% of the beats more than a fifth of a beat out, but on the beats as they
were heard. Those were still 23 to 34 ms late, and in 2 of 14 songs half a beat off, until
December 2026. Now each drum is found by itself, and what moves on a kick moves on that kick.
Measured from the pictures, every one of the eighteen answers within 40 ms.

**And it is the right beat.** A salsa, a samba or a reggaeton has its drums in threes across the bar, and the
beat is not where most of them are. So a song is asked what comes back after one beat, two, four and eight.
Of 1,242 songs made of 69 rhythms from everywhere, 140 were at a wrong speed until 2.10.0, and now it is nine.

**They look like the song.** Each section has a scheme of strong colours on near-black, and one
goes to the next round the colour wheel rather than through grey. Which colours is decided by
the song: how driven it is, how bright, and whether it is in a minor key. It is all worked out
from the position in the song, so somebody who has just joined sees the colours that everybody
else does.

**A score knows the whole song.** Where it helps, they look ahead: Tunnel and Terrain show the
music that is coming, and Stick Men crouch before the drop.

**Nothing flashes** more than broadcasters allow: three times a second over a quarter of the
picture, by ITU-R BT.1702. Every visualisation and every place was measured against that.

**They fit in a frame.** A computer that cannot keep up is noticed from its frames and drawn
with half the pixels, then a quarter, because slightly softer and smooth is a better picture
than sharp and stuttering.

---

## The track itself

### Now Playing
![Now Playing](img/nowplaying.webp)

The cover, held large and steady. The restraint is the point - a sleeve does not
need throwing around the screen to be worth looking at, so the artwork scales
gently with energy and lifts on a beat, and everything that moves is *behind* it:
a glow in the colours of the section, and a ring that fills as the track plays.

### Painter
![Painter](img/painter.webp)

The song rendered as an oil painting: a white canvas at 0:00 that fills with brushwork as the
track plays, every stroke laid down exactly where the tip of the brush is. The picture is
finished three quarters of the way through and the title and artist are lettered in after it,
so there is time to look at it.

The amount painted is a function of *position*, not elapsed time, so joining
midway shows a partly-finished canvas rather than a blank one. That means seeking
backwards has to erase, which is why the picture is rebuilt from a deterministic
stroke list rather than accumulated into the canvas.

### Stick Men
![Two people in helmets and a singer in a red jacket, in front of a setting sun](img/stickmen.webp)

What KAM opens with. A company of dancers, staged and filmed. The whole song is choreographed
before any of it is performed, the way a choreographer would: a dance for the chorus that the
audience will know again, something kept back for the last one, everybody down before the drop
so that landing on it means something, eight counts for the soloist, and a pose to finish on.

**They know who is singing.** 227 acts are dressed as themselves: helmets, a crown, an umbrella,
star-shaped glasses. Everybody else gets clothes of their own, the same ones every time. There
are as many of them as there are on the record, guests included. Whoever sings is in front with
a microphone, a band has its instruments, and the dancers are behind them, dimmed, so that
nobody takes one for the other.

**Everybody in their own skin.** Each of those acts, and 1,800 more, has the tone of whoever it is,
in ten even steps from fair to deep, and each member of a group has their own. That is all there
is of anybody: no features and no hair, and nobody is made lighter or darker for a part. Of whom
KAM does not know it, it does not guess from a name, a country or a kind of music. They are a
pale violet, which is nobody's. The dancers are in a colour of the stage, and never in one that
could be skin: it goes from pink to green by way of plum and blue, and not through brown.

![Nine acts, dressed as themselves](img/stickmen-acts.webp)

**372 dances**, from the Charleston to the shuffle, written as they are taught, in counts of eight,
and drawn exactly on the count. More than a hundred songs have a dance of their own and get it: the
Y.M.C.A., the Macarena, Thriller, Gangnam Style, Rasputin, Jerusalema. Otherwise the style comes
from what the artist is known for, then from where the song is from and what kind of music it is,
and failing all of that from what it is like to hear. Some are done upside down: a headspin, a
handstand, the worm, a back flip.

**Twelve are danced by two**, and as many by everybody in a line. A waltz, a tango and a jive are one
dance each and not two people who happen to be near each other: the dance says who has hold of what,
and both arms are worked out to meet there. In a conga everybody has hold of whoever is in front, and
in a dabke, a halay or a hora they go hand in hand.

![A tango, a hopak, a conga, a kick line, a hornpipe, cheerleaders, a swan, canes and the Y.M.C.A.](img/stickmen-dances.webp)

**Danced as it is at home.** A song from Dakar is not danced like one from Dublin. So KAM finds out
where a song is from: by who sings it, by what MusicBrainz knows of them and what people call their
music, and by the words and the letters of its title. 54 lands have dances and places of their own: a
bandari by the bridge in Isfahan, a sabar under the baobabs, a garba with sticks in Jaipur, a halay
among the balloons, a jig in the pub, gumboots in Soweto. And 62 kinds of music do, because heavy
metal from Finland is not danced like a polka from there.

Of 192 songs by singers from everywhere whom KAM has in a list it gets 188 right. Of 24 by singers
who are on none it was 17, and where it is not sure it says nothing and goes by ear. A land here is where
people dance alike. It has nothing to do with borders. Nor does it say what anybody looks like: where
somebody is from changes what is danced and where, and not what they wear or what colour they are.
Clothes go by the kind of music. What is holy to somebody is neither danced nor danced in.

![Twelve songs, each danced as at home: sabar, bandari, garba and a jig, bon odori, jarabe, gumboot and sirtaki, frevo, halay, a second line and hula](img/stickmen-world.webp)

**89 places**, each a stage in the same 3D space as the dancers, with lighting that
knows the song and a camera that cuts on the bar. Some of them know the song: a train
comes in on the drop, the arcade counts the steps, and the boxing ring goes into the next
round. The clock over London goes from eleven to twelve as the song does, the toy in the box is
wound up all through the build, and the roof of the train goes into a tunnel two bars before the
chorus and comes out of it on the first beat.

![Twenty-five of them](img/stickmen-stages.webp)

**Twenty ways from one place into the next.** A song goes to between three and seven places. It gets
from one to the other on the bar line: through a snowflake or a heart, in a cloud of coloured powder,
on a record that turns, by tiles as in Isfahan, or with a few strokes of a brush. Which one it is goes
by where the song is from, what it is called and what kind of music it is. A part that goes on for
long moves on in the middle of it.

![Eight of the ways: a snowflake, tiles, powder, a brush, a heart, a record, a wave and a fan](img/stickmen-ways.webp)

**They play with one another.** One calls and the others answer. Two sides dance against each other.
A move goes along the line from one to the next, or everybody joins in one after the other. Or there
is a lane, with the others clapping on both sides and somebody coming down the middle. Three songs in
four have something of this in them, for a few bars, and the camera has shots of its own for it.

![A lane, a battle, call and answer, and everybody joining in](img/stickmen-games.webp)

**And what only a camera can do**, once in a song and not in every song: everybody in a window of
their own, landing one after the other on the beat, with their names on them if there are guests;
everybody as a shape on a wall of colour, with a white wire; and whoever is on their own dancing
with who they were half a beat ago.

![A split screen, silhouettes with white earphones, and a singer with her own echoes](img/stickmen-camera.webp)

The little one on the timeline is whoever is singing, in the same clothes.

### Vinyl
![Vinyl](img/vinyl.webp)

The song as a record, turning under two coloured lamps. Real vinyl is almost
black. What makes it a record is how it takes the light: wedges that stay still
while the disc turns beneath them. So the music is in the light, and how far those
wedges reach and lean at each groove is the spectrum, low notes innermost.

The grooves are this song's own. Loud passages are cut rougher and catch more
light, which is how a DJ finds the breakdown by eye, and the needle is where the
music is. The label is the whole cover, whatever its shape, with the leftover
segments filled by mirroring it across the nearest edge.

---

## Spectrum and waveform

### Bars & Waves
![Bars & Waves](img/bars.webp)

The analyser on the front of a hi-fi: every column a stack of lamps, the unlit
ones faintly there, the peak held for a moment and then dropped. The wet floor is
what makes it read as a finished product rather than a debug readout.

### Scope
![Scope](img/scope.webp)

An oscilloscope with two channels: the singer in front, white-hot, and what is
under and over the voice behind it in the other colour. The score holds no
waveform - storing one would be enormous - so the trace is a sum of sine waves
weighted by the band levels. Not the literal signal, but it moves the way a scope
does.

### Kaleidoscope
![Kaleidoscope](img/kaleidoscope.webp)

One wedge of coloured glass, tumbling at different depths with a piece for each
band, and the mirrors that repeat it. Pieces that cross a mirror become the stars
and petals, and they form and come apart by themselves as the glass turns.

### Mosaic
![Mosaic](img/mosaic.webp)

A wall of glass tiles lit from behind by the spectrum. Each has a level of its own
at which it lights, so the wall lights in patterns rather than solid rows. The
beat crosses it as a line of light, once a bar some of the tiles turn over
together, and which way they go changes with the section.

---

## Places

### Galaxy
![Galaxy](img/galaxy.webp)

The solar system, sprawling outward. Eight planets in order, Mercury whipping
round while Neptune barely moves, each lit from the side that faces the sun.
Beyond them comets on long paths carry past the edge of the frame and back, their
tails blown away from the sun as real ones are. The sun never moves and never
changes colour: it is the fixed point everything else is legible against.

### Terrain
![Terrain](img/terrain.webp)

Flown low over the song, toward a sun on the horizon. Every row of ground is a
moment and its hills are the spectrum of that moment, and the ground ahead is the
music that has yet to play, so a chorus is a mountain range that can be seen a
long way off. Bass makes the hills along the valley and treble the far ridges.

### Aurora
![Aurora](img/aurora.webp)

Curtains of light over a frozen lake. A real aurora is a thin sheet seen from
below, brightest where it folds back on itself and there is more of it to look
through. So each curtain is a line across the sky that wanders and folds, and
every point of it adds one ray above itself. The folds, the bright edges and the
streaks are all just where those rays land.

### Rain
![Rain](img/rain.webp)

A street at night, seen through it: a lamp for each band, out of focus, each with
its long reflection in the wet ground. The bass is the weight of the downpour and
hits drive it down harder. The ring on the water is always under the drop that
made it.

### Tunnel
![Tunnel](img/tunnel.webp)

Flown through at the speed of the song, toward what comes next. The rings ahead
are the beats to come, lit by the sound they will have, and each one goes past on
its beat, so a drop can be seen coming down the tunnel. Every section has its own
cross-section and its own colours, and those arrive the same way.

### Fireflies
![Fireflies](img/fireflies.webp)

A meadow at night, and flocks of light that know the song. A flock is a path
through the air with the flies strung out along it and turning about it. In the
loud parts they gather for four bars at a time into a figure - a heart, a star, a
note - and blink together on the beat, as whole hillsides of real ones do.

### Pulse
![Pulse](img/pulse.webp)

Open sea, viewed from directly overhead. Every beat sends out a ring, and a field
of points is lifted and brightened as each one passes through, so the rhythm is
visible in the *interference* between waves rather than in a flash.

Under the rings run three swells at different angles and lengths, because open sea
is never flat. Where crests meet they stack, where a crest meets a trough they
cancel, and that is what the eye recognises as sea from the air.

---

## Colour and line

### Musical Colours
![Musical Colours](img/colours.webp)

Ink folding through water, filling the frame. Each band has a layer of ink, bass
at the bottom and treble at the top, and the music stirs the *water*: every point
asks where the ink now under it came from, by way of two rounds of swirl, and
takes the colour of that layer. That is what folds, curls and draws out into
threads.

### Ribbons
![Ribbons](img/ribbons.webp)

Silk, with the song running along it. Each ribbon is twenty-six threads laid
between two edges that turn round one another, and the light is only what falls
out of that: the threads crowd where the ribbon folds, and light added together is
brighter where it crowds. A sound enters at the left and travels down the ribbon
as a swelling.

### Alchemy
![Alchemy](img/alchemy.webp)

Matter falling into a black hole. Its gravity bends the light of the disc behind
it up over the top and round underneath, so a flat disc seen edge-on wears a halo.
Each grain goes through that sum here, and the arch over the top, the thin ring
beneath and the dark in the middle all come out of it; none of them is drawn. One
side is brighter because it is coming toward you.

---

## None

No visualisation at all, for when it would distract, or on a computer where it costs too much.
It still clears the canvas for every frame. The last picture left frozen on the screen would look
like a crash rather than a choice.

---

## When a song has no picture

Now Playing, Painter and Vinyl are made from the cover, and plenty of songs come
without one: a SoundCloud upload with no artwork, a picture that will not load. KAM
has twelve of its own for them, each a scene from one of the visualisations above.
A song always gets the same one, for everybody.

![KAM's own covers](img/covers.webp)
