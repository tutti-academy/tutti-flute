<img src="docs/icon.png" alt="" width="120" align="right">

# Tutti Flute

<img src="teacher/hold.webp" alt="Aurelia, with her flute" width="190" align="left">

This is the home of **Aurelia**, who teaches the transverse flute in [Tutti Academy](https://tutti-academy.github.io/), a free app to learn an instrument with a teacher, reading the score while the accompaniment plays.

Here is all that is hers: her face, what she says, her course of five years, her lessons, her exercises, and the music that is only for the flute, from the first studies to Bach’s partita. The app only knows how to listen, to play along and to turn the page.

It is also the living example of [how to make a library](#make-your-own), with or without a teacher: everything is done as anybody can do it, and nothing in it is a program.

<br clear="left">

## Her lessons

Three hundred and two, in fifty-four units and five years, from the first sound with the head alone to the highest C. They are done, not read: each page asks for one small thing, with the flute, with the fingers on the drawing, with the ears or by tapping, and nearly all of them end in music.

What the signs of a score mean is not explained here: that is the course of reading and theory of the academy, which goes side by side with this one, year by year. Each unit says which topics it rests on. Here one works on what belongs to the flute, and each unit has its classes, its practice, something for home, and exercises for every day: sound, fingers, keys, tongue and reading. Each year is closed by an exam that is played.


- **To begin**: the head alone and its two sounds, putting the flute together, holding it on three points, each finger on its key, the first note, drying it, long and short, the tongue, reading.
- **The notes**: each one in the unit that needs it, with its fingers, the mistake that everybody makes with it, and tunes to use it in.
- **The sound**: long notes, the two octaves with the same fingers, low notes that ring, harmonics, soft high notes, colours.
- **The craft**: breathing, leaks, tuning, rhythm and metre, slurs, staccato, trills and appoggiaturas, vibrato, double and triple tongue, the three B flats, every key in its year.
- **Being a musician**: practising one bar, learning by heart, reading at sight, giving shape to a phrase, playing for others, nerves, making a plan of one’s own.

## Play it

1. Open [Tutti Academy](https://tutti-academy.github.io/) on your phone, tablet or computer. There is nothing to install and no account.
2. Tell Maestro Tutti, at the door, that you play the flute. Aurelia will be waiting for you.

That is all: this library comes with the app. You can switch it off in *Settings*, *Libraries*, and its pieces work without a connection once you have played them.

## What is in it

| | | Level (1–5) |
|---|---|---|
| **Studies** | *Gariboldi*, the thirty easy and progressive studies and the twenty *Études mignonnes*, op. 131. *Popp*, four for the first year. *Köhler*, op. 33, the three books. *Andersen*, the eighteen small studies, op. 41 | 1–5 |
| **Sonatas** | *Handel*, in C. *Marcello*, op. 2 no. 10. *Philidor*, in D minor. *Boismortier*, op. 44 no. 2. *Valentine*, op. 12 nos. 3 and 5 | 2–5 |
| **Solo flute** | *Telemann*, the twelve fantasias. *Bach*, the partita. *Quantz*, a capriccio | 3–5 |
| **Repertoire** | *Bach*, a sonata and a concerto; the solo from Gluck’s *Orphée*, Fauré’s *Sicilienne*, the entr’acte from *Carmen*, Mozart’s *Andante*, Gaubert, Köhler, Nielsen, Pattápio Silva… with their accompaniment | 3–5 |
| **Arrangements** | Famous works written for the piano, the violin, the voice or the orchestra: the flute has the tune, and the piano all the rest of the original. *Chopin*, thirteen; *Bach*, *Mozart*, *Beethoven*, *Schubert*, *Schumann*, *Mendelssohn*, *Liszt*, *Brahms*, *Tchaikovsky*, *Grieg*, *Rachmaninoff*, *Debussy*, *Satie*, *Ravel*, *Fauré*, *Saint-Saëns*, *Elgar*, *Bellini*, *Donizetti* and *Mascagni* from the opera, *Joplin*’s ragtime and the Brazilian choro… Each card says what it was written for and what has changed | 3–5 |
| **Duets** | *Devienne*, the eighteen of his method (1794). *Telemann*, the six canonic sonatas (1738). *Boismortier*, the twelve suites of op. 11 and op. 17 (1727). *La Barre*, three suites. Three from *Davidson’s* collection, to begin with. *Köhler*, *Mozart*, *Chopin* | 1–5 |
| **The Water of Tyne** | A song with its band: the example of the guide | 1 |

In a duet you choose a voice, and the app plays the other.

The complete list, with what each piece says of itself, is at <https://tutti-academy.github.io/tutti-flute/>.

## How it is made

```
library.txt          who makes the library, its name and its licence
teacher/             Aurelia
   teacher.json      her instrument, her course, her lessons, her exercises and what she says
   es.json           the same in Spanish
   ….webp            her drawings; those of the lessons are called lesson-….webp
   voice.mp3         a few notes of a flute, for the guide of the app
pieces/              the music: this is what people write
   ….musicxml        the score
   ….2.musicxml      the second voice of a duet
   ….txt             title, composer, advice for the player, and where the music comes from
   ….mp3             the accompaniment, if there is one
   ….sample.mp3      a few seconds, to know what it is about
   ….more.json       for programs only: how it is played, note by note
library.py           checks the pieces and turns them into what the app reads
docs/                the guides
.github/workflows/   publishes the library by itself after each change
```

Everything about a piece is in files with the same name. Have a look at one: [the score](pieces/devienne-duos-1-1.musicxml), [its second voice](pieces/devienne-duos-1-1.2.musicxml) and [its page](pieces/devienne-duos-1-1.txt).

To build it on your computer you only need Python 3.10 or later:

```
python library.py build     checks everything and leaves the library in the folder site
python library.py try       lends it to the app, on this computer, before publishing it
```

When a change reaches the branch `main`, [GitHub builds the library and publishes it](.github/workflows/publish.yml). If something is wrong, it says in which piece and why, and what was published stays as it was.

## Help us

We are not flute teachers, and it shows in places. **[What is missing](TODO.md)** says where somebody who is can do the most good.

## Make your own

You have scores and want other people to play them with Tutti Academy: your arrangements, the pieces of your music school, the tunes of your region… Put them on a web page of yours, and tell people the address. You do not need permission from anybody, nor to know how to program.

**[Make a library of pieces, step by step](docs/make-a-library.md)**

**[Make a teacher](docs/make-a-teacher.md)**: do you teach an instrument? A library can bring somebody who teaches it.

In short: download [library.py](library.py), run `python library.py new my-library`, put your scores in, run `python library.py build` and upload the result to a repository of yours. If you know how to use git, copy also [publish.yml](.github/workflows/publish.yml), and it will publish itself like this one.

Please do not copy this whole repository to begin yours: its `id` belongs to it, and the app would take one for the other. `new` gives you one that nobody has.

Each library answers for what it publishes. Tutti Academy does not host them, nor review them, nor choose who may make one.

## Is there a wrong note?

[Tell us](https://github.com/tutti-academy/tutti-flute/issues/new/choose) which piece, which bar, and what it should say. If you can correct the `.musicxml` or the `.txt` yourself, send a pull request: GitHub will check it like the rest.

New pieces are welcome too if they are **whole works** (not the famous bit), worth playing, and free to publish: the author has been dead for more than eighty years, and the edition is an old one or your own copy of it. Say where it comes from.

## Licence

- **The music** is in the public domain unless its page says otherwise. Each piece says where its score comes from and its licence, and the app shows it.
- **Our arrangements, recordings, drawings, texts and `library.py`** are under the [GPL-3.0](LICENSE).
- **The flute in three dimensions** (`teacher/model.glb`) is [Flute](https://blendswap.com/blend/12915), by gnotev, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We gave it other materials and fewer triangles, and hinges to its keys.
- **Sounds:** Piano in 162 (Ivy Audio), Cams Flute (Campbell Barton) and VSCO 2 Community Edition (Versilian Studios, CC0).

The app and its code are at <https://github.com/tutti-academy/tutti-academy.github.io>.
