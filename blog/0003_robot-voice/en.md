---
title: How I taught a robot to speak
description: Three days from an 80s arcade "pew-pew" to a four-part choir in pure Python, with no cloud TTS and no neural nets.
---

I'm building personal AI companions that go beyond text: they see, draw, run tools, and talk back. A companion stops feeling like a toy the moment it has a voice of its own, one you own down to the waveform instead of renting a cloud TTS API. Here is how my bot began that journey and, in three days, went from Donald Duck to a four-part choir.

## The dare

It started as a throwaway dare in Grok's Hood, our Telegram group: I told the bot to answer in Donald Duck's voice using pure Python, no cloud TTS and no neural nets. What came back wasn't a duck at all: it was an 80s arcade laser going "pew-pew".

<figure>
<audio controls preload="metadata" src="01_pew_pew.ogg"></audio>
<figcaption>First attempt at Donald Duck: an 80s arcade laser going "pew-pew".</figcaption>
</figure>

Okay, looks like this won't be trivial.

## Source and filter

Honestly, I didn't even know what a sine wave was doing there. I just told the bot "no, make it actually talk", and that's how I learned human speech runs on a source-filter model: a glottal pulse (Rosenberg) pushed through a chain of resonant filters called formants (F1-F4). The bot wired it up while I watched, and suddenly actual Russian vowels came out: flat and dead like a 1984 terminal, sure, but holy crap, it was talking.

<figure>
<audio controls preload="metadata" src="02_formant_flat.ogg"></audio>
<figcaption>First real speech out of the formant synth: flat and dead like a 1984 terminal, yet unmistakably talking.</figcaption>
</figure>

```python
# Source: Rosenberg glottal pulse train at fundamental frequency F0
src = rosenberg_pulse_train(f0_hz, duration_s, sr=44100)
# Filter: cascade of resonant biquad formants (F1, F2, F3, F4)
y = src
for freq, bw in [(730, 80), (1090, 90), (2440, 120), (3400, 160)]:
    y = biquad_resonator(y, freq, bw, sr=44100)
```

*The whole "Aha" moment in six lines: a buzz from the vocal cords shaped by four resonant cavities.*

## Consonants are pure chaos

We were playing with both English and Russian from the start, and I thought we were basically done, until I tried a normal sentence and it came out as total mush. That's how I learned vowels are the easy part: consonants are pure physics chaos. Plosives like `p/t/k` need a tiny silence gap and a sharp noise burst, fricatives like `sh/s` need band-passed hiss, and everything has to glide into the next vowel (coarticulation) or your brain immediately calls bullshit.

<figure>
<audio controls preload="metadata" src="03_consonants_before_after.ogg"></audio>
<figcaption>Same sentence, before and after: mushy early pass vs. fixed plosives, fricatives, and coarticulation.</figcaption>
</figure>

## Giving the voice attitude

Okay, now it could pronounce words, and it still sounded like an elevator announcing floor three. That's when I learned about prosody: the pitch curve (`F0`), phrase declination, stress bumps, micro-pauses, and a hint of vibrato. We added a simple markup for stress and pitch accents, and suddenly the robot wasn't just reading text, it had attitude.

<figure>
<audio controls preload="metadata" src="04_prosody_ru.ogg"></audio>
<figcaption>Live Russian intonation, stress bumps, phrasing, and micro-pauses.</figcaption>
</figure>

## English phonemes and the spectrogram loop

We had been playing with both Russian and English from the start, and that's when reality hit: Russian phonemes are not English phonemes, so all forty-something English ones had to be designed from scratch. Wait, dozens of them, way more than letters in the alphabet: how am I supposed to tune all of that by hand? That's what forced us to stop guessing by ear and build a real pipeline: render a clip, lay its spectrogram side by side against XTTS-v2, and tune the physics (like English `K/P` burst anchors and the 3.5 kHz aspiration band) until the shapes actually matched.

<figure>
<audio controls preload="metadata" src="05_en_before_after.ogg"></audio>
<figcaption>English test phrase: broken early pass vs. calibrated v3 engine.</figcaption>
</figure>

![XTTS-v2 reference vs. our pure-Python formant synth v3 on English K/P bursts](kp8_ref_vs_v3.png "Stopping the guesswork: XTTS-v2 reference (top) vs. our pure-Python formant synth v3 (bottom) on English K/P bursts.")

## Singing by note

And then a stupidly obvious thought hit me: if speech pitch `F0` is just a curve over time, what happens if I feed it musical notes instead of speech intonation? We mapped syllables to note durations, added a bit of portamento and singing vibrato, and suddenly the robot wasn't talking anymore, it was singing in tune, with zero samples and zero Auto-Tune.

<figure>
<audio controls preload="metadata" src="06_solo_sing_ru.ogg"></audio>
<figcaption>Short solo Russian verse sung by one voice directly from a note score.</figcaption>
</figure>

## Splitting the singer from the console

Naturally, the next idea was a four-part choir, and my first instinct was to hack a monolithic `choir.py` that sang and mixed everything in one script. Halfway through I killed it: a singer should only sing, not pretend to be a mixing console. So I moved `soprano`, `alto`, `tenor`, and `bass` into `sing.py` to output raw dry WAV stems, and handed the mixing to a separate project I'm building right now: my own professional audio studio (that one deserves its own post).

<figure>
<audio controls preload="metadata" src="07_dry_bass_stem.ogg"></audio>
<figcaption>Raw, unmixed dry mono stem of a single voice part (bass) straight out of sing.py.</figcaption>
</figure>

## Four-part choir in two languages

I arranged *The Star-Spangled Banner* into four voice parts, rendered four dry stems, and mixed them in the studio like a real concert hall: soprano and alto slightly left and right, tenor and bass anchored toward the center, chest warmth boosted on the bass, upper-mid squeal carved out of soprano, glue compression on the choir bus, and a 2.2-second hall reverb.

<figure>
<audio controls preload="metadata" src="08_star_spangled_choir.ogg"></audio>
<figcaption>Four-part SATB English choir mixed in the studio.</figcaption>
</figure>

Then I ran the exact same pipeline and the exact same studio mix on *Широка страна моя родная* in Russian, and the same physical model held both languages together.

<figure>
<audio controls preload="metadata" src="09_shiroka_strana_choir.ogg"></audio>
<figcaption>Four-part SATB Russian choir through the exact same pipeline and studio mix.</figcaption>
</figure>

Three days earlier I asked a bot for Donald Duck and got "pew-pew". Turns out the best way to understand a black box is to refuse to rent one and build every hertz yourself.

---

P.S. Remember that audio studio I mentioned? Next post is about how we built it. Here's a quick taste of what it sounds like when it's not mixing a choir.

<figure>
<audio controls preload="metadata" src="10_funk_112_teaser.ogg"></audio>
<figcaption>Teaser for the next post: funk at 112 BPM straight out of the audio studio.</figcaption>
</figure>
