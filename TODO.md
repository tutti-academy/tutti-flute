# What is missing

Aurelia was made by people who love the flute and are not flute teachers. If you teach it, or play it well, here is where you can help most. Nothing here needs a program: everything is in text files, and [Make a teacher](docs/make-a-teacher.md) explains them.

Open an [issue](https://github.com/tutti-academy/tutti-flute/issues) and tell it in your own words, in English or in Spanish, or send the change yourself. One corrected sentence is already a great help.

## To be checked by somebody who teaches

- [ ] **Fingerings** (`teacher/teacher.json`, `positions`): the thirty-seven notes from low C to the highest one. They come from the usual tables. Would you teach another one first, above all in the third octave?
- [ ] **Advice on each note** (`says`, beside each position): is it what you would say to a student?
- [ ] **The lessons** (`lessons`): three hundred and two, in five years, written from old methods, from the syllabuses of conservatoires and from what teachers publish. Each one was gone over by somebody who had not written it, and none has been tried yet with students. Is something said too early, too late or badly? Above all:
  - [ ] The first week: is the head alone enough for one lesson, or for three? Does a child of eight get through a page alone?
  - [ ] The base of the left index finger, and the right thumb below the first finger or between the first and the second: schools differ
  - [ ] Vibrato (`vibrato-first`, year 4): the order of its steps, and whether two waves in a beat is right for the first class
  - [ ] High E without the right little finger, how many minutes a day in the third octave, and the high B flat and B in year 4
  - [ ] Staccato that begins from “ha”, before the tongue (`short-and-ringing`); the syllables and the speeds of double and triple tongue
  - [ ] Trills: B–C with the thumb, D–E with the right ring finger alone, E–F sharp with the index finger, and which finger works the first trill key
  - [ ] The long lever for B flat with small hands, and bending a note a quarter of a tone
  - [ ] Harmonics as the way to the high F and G, and to find colours
  - [ ] Where one breathes in the long tunes: the commas were put at the ends of phrases, on paper
  - [ ] The marks of the exam of playing that closes each year (`trial`)
  - [ ] Turning the flute, the lips or the jaw, to put a note in tune
- [ ] **The order of the course** (`course`): fifty-four units, from the head joint alone to a whole partita, each one resting on the course of reading and theory of the same year (`needs`). Is any step too high?
- [ ] **Advice on each piece** (`notes`): one sentence before playing it. Is that what one trips over?
- [ ] **The questions of the exams** (`exams`): is each answer the right one, and are the others clearly wrong? Would you ask it?

## Arrangements to be compared with a printed edition

They were made from open transcriptions, compared with each other and read twice, but some places rest on one copy or on what the parallel passage does. If you have the music at home, look at:

- [ ] Chopin, nocturne in C sharp minor: bars 9, 31 and 47, where the copies differ
- [ ] Chopin, “Raindrop” prelude: the last chord of bar 64
- [ ] Marcello, Adagio: the piano in bars 24, 29–32 and 38–40
- [ ] Massenet, Élégie: the piano in bars 1–2, 18 and 22–26
- [ ] Rameau, Les Sauvages: the left hand, put together from two copies
- [ ] Rachmaninoff, Vocalise: the harmony of bars 47–48 and 60–61
- [ ] Monti, Csárdás: the piano, rebuilt from versions for more instruments
- [ ] Puccini, O mio babbino caro: it is not here, because no open copy has his accompaniment

## Pictures for the lessons

A drawing says in a moment what a sentence cannot. They go in `teacher/` as `lesson-….webp`:

- [x] The three parts of the flute
- [x] How they line up, and each part by itself
- [x] Which finger goes on which key of the real flute
- [x] The lips on the plate, very near
- [x] The same from the side: the air on the far edge, and the air of the low and of the high octave
- [x] Both hands
- [x] The three points where the flute rests
- [x] Drying it with the rod and a cloth
- [x] A still sound and a sound with waves

Those that are missing need somebody who draws. Each of these is one picture, in the style of the ones there are (Aurelia in her green jacket and coral blouse, soft painted lines, plain cream background, nothing written on it, 900 pixels wide at most):

- [ ] **Standing.** Aurelia from head to feet, playing, turned a little to our left. Feet a little apart, shoulders low, elbows away from the body, the flute nearly level.
- [ ] **Sitting.** Aurelia on the front half of a chair without arms, turned a little to her right, with her head towards a music stand and her back long.
- [ ] **A hand like an orange.** A right hand, palm up, holding an orange; beside it, the same hand, with the same curve, on the keys of a flute.
- [ ] **The right thumb, from below.** The flute seen from underneath: the right thumb rests on its side under the tube, below the index finger, and does not stick out.
- [ ] **The left thumb and its two keys, from below.** The thumb on the key farther from the head; the B flat one, nearer the head, free beside it.
- [ ] **Breathing low down.** A child lying on a rug, seen from the side, with a book on the belly, and the book up.
- [ ] **The paper strip.** Aurelia from the side, without a flute, blowing on a strip of paper that she holds before her lips; the strip stays level.
- [ ] **The little finger on the foot.** Close up, the right little finger sliding over the roller between the keys of C sharp and C.

The flute drawn with keys, where one touches the positions, has no first little key beside the head end (the one the left index finger must leave alone). It belongs there, unlit.

## Not there yet

- [ ] **More questions** in the exams (`exams`): they need no drawing and no music, only asking only what somebody needs to play or to read better, in words that are understood without having seen the lesson (“What is worth asking”, in [the design of the exams](https://github.com/tutti-academy/tutti-academy.github.io/blob/master/docs/design/exams.md)). Nothing about composers, dates or other instruments. What is asked nowhere yet: checking the cork with the mark of the rod, greasing the joints or not, leaving the flute in the sun or in a car, a pad that sticks
- [ ] Low B, for flutes with a B foot, and the notes above high C
- [ ] The fingerings of trills and of harmonics, drawn: the lessons say them in words, and the drawing shows the everyday ones
- [ ] Curved heads and small flutes, for children
- [ ] The studies written for the course (`pieces/study-…` and others) have been checked by a program and by eye. Is each one worth playing, and does it train what it says?
- [ ] Lessons on what comes after: the piccolo, playing in an orchestra, looking after one’s body
- [ ] A recording of a real flute, played well and played badly, to check how the app listens
- [ ] More languages: `teacher/es.json` is the Spanish one, and another is a file like it

## Music that we look for

Only what is free to share: the composer, and whoever prepared the edition, died long enough ago, or have given their permission.

- [ ] Gariboldi, op. 132: we only know a modern edition that may not be changed
- [ ] Soussmann, the first part of his method, for the first weeks
- [ ] Altès, the studies of his method
