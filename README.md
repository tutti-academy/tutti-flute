<img src="docs/icon.png" alt="" width="120" align="right">

# BackingTrainer Music

Sheet music that plays along with you. This is a **library** for [BackingTrainer](https://spheras.github.io/backingtrainer/v2/), a free app to practise the flute from the score while the accompaniment sounds.

The pieces that come with the app are to play. **Here go the whole books, to study**: methods, studies, duets and works for flute alone, copied note by note from old editions, and compared with them.

It is also the living example of [how to make a library of your own](#make-your-own-library): everything is done as anybody can do it.

## Play it

1. Open [BackingTrainer](https://spheras.github.io/backingtrainer/v2/) on your phone, tablet or computer. There is nothing to install and no account.
2. Look for *Studies* or *Flute duets* in the library.

That is all: this library comes with the app. You can switch it off in *Settings*, *Libraries*, and its pieces work without a connection once you have played them.

## What is in it

| | | Level (1–5) |
|---|---|---|
| **Gariboldi** | *Thirty easy and progressive studies*: the first book of studies after the method | 2–4 |
| **Gariboldi** | The twenty *Études mignonnes*, op. 131 | 2–3 |
| **Köhler** | *The Progress in Flute Playing*, op. 33: the fifteen easy exercises of book I and the twelve of book II | 3–5 |
| **Devienne** | The eighteen duets of his *Nouvelle méthode théorique et pratique pour la flûte* (1794), in twelve keys | 2–4 |
| **Telemann** | The six canonic sonatas, *XIIX Canons mélodieux* (Paris, 1738): both flutes read the same line, a bar or two apart | 4–5 |
| **Boismortier** | The twelve suites for two flutes, op. 11 and op. 17 (Paris, 1727): 77 dances, preludes and rondeaux | 2–4 |
| **La Barre** | Three suites for two flutes without bass (1711 and 1713), by the flautist of Louis XIV | 3–4 |
| **The Water of Tyne** | A song with its band, to see how a piece with a recording is made | 1 |

In a duet you choose a voice, and the app plays the other. More books are on their way.

The complete list, with what each piece says of itself, is at <https://spheras.github.io/backingtrainer-music/>.

## How it is made

```
library.txt          who makes the library, its name and its licence
pieces/              the music: this is what people write
   ….musicxml        the score
   ….2.musicxml      the second voice of a duet
   ….txt             title, composer, advice for the player, and where the music comes from
   ….mp3             the accompaniment, if there is one
   ….sample.mp3      a few seconds, to know what it is about
   ….more.json       for programs only: how it is played, note by note
library.py           checks the pieces and turns them into what the app reads
docs/                the guide
.github/workflows/   publishes the library by itself after each change
```

Everything about a piece is in files with the same name. Have a look at one: [the score](pieces/devienne-duos-1-1.musicxml), [its second voice](pieces/devienne-duos-1-1.2.musicxml) and [its page](pieces/devienne-duos-1-1.txt).

To build it on your computer you only need Python 3.10 or later:

```
python library.py build     checks everything and leaves the library in the folder site
python library.py try       lends it to the app, on this computer, before publishing it
```

When a change reaches the branch `main`, [GitHub builds the library and publishes it](.github/workflows/publish.yml). If something is wrong, it says in which piece and why, and what was published stays as it was.

## Make your own library

You have scores and want other people to play them with BackingTrainer: your arrangements, the pieces of your music school, the tunes of your region… Put them on a web page of yours, and tell people the address. You do not need permission from anybody, nor to know how to program.

**[Make a library of pieces, step by step](docs/make-a-library.md)**

In short: download [library.py](library.py), run `python library.py new my-library`, put your scores in, run `python library.py build` and upload the result to a repository of yours. If you know how to use git, copy also [publish.yml](.github/workflows/publish.yml), and it will publish itself like this one.

Please do not copy this whole repository to begin yours: its `id` belongs to it, and the app would take one for the other. `new` gives you one that nobody has.

Each library answers for what it publishes. BackingTrainer does not host them, nor review them, nor choose who may make one.

## Is there a wrong note?

[Tell us](https://github.com/spheras/backingtrainer-music/issues/new/choose) which piece, which bar, and what it should say. If you can correct the `.musicxml` or the `.txt` yourself, send a pull request: GitHub will check it like the rest.

New pieces are welcome too if they are **whole works** (not the famous bit), worth playing, and free to publish: the author has been dead for more than eighty years, and the edition is an old one or your own copy of it. Say where it comes from.

## Licence

- **The music** is in the public domain unless its page says otherwise. Each piece says where its score comes from and its licence, and the app shows it.
- **Our arrangements, recordings, texts and `library.py`** are under the [GPL-3.0](LICENSE).
- **Sounds:** Piano in 162 (Ivy Audio), Cams Flute (Campbell Barton) and VSCO 2 Community Edition (Versilian Studios, CC0).

The app and its code are at <https://github.com/spheras/backingtrainer>.
