---
title: How I gave a bot a voice
description: From the sounds of an 8-bit speaker to a choir performing the anthem, in three days of work. Only Python and ffmpeg, no text-to-speech engines or neural networks.
---

## 1. Pew-pew, boss!

My bot lives in [a public Telegram group](https://t.me/+-owVziYvSYk1Yjky) and can modify himself. When he bolted voice messages onto his system, I [commanded](https://t.me/c/3930642897/5574): "Send me a note in your own voice!" He couldn't speak yet, but knowing his capabilities, I couldn't wait to hear what he'd whip up. As usual, I expected plain Python: no text-to-speech, audio samples, or neural nets. But what came back was far from speech:

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="01_pew_pew.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;">The bot's first words were the beeps of a 1980s PC speaker. Ontogeny recapitulates phylogeny.</p>
</div>
</figure>

When I checked his code, I found three sine waves stacked on top of each other:

```python
sig = sum(np.sin(2 * np.pi * f * t) for f in [440, 880, 1320])
save_ogg("01_pew_pew.ogg", sig)
```

A real voice needed some architecture. But what is speech actually made of?

## 2. We are tubes!

I skipped the textbook and told the bot to stop beeping and explain how speech actually works. Turns out a human voice is a source-filter model.

<figure class="video-figure">
<div class="video-wrap">
<iframe src="https://www.youtube.com/embed/TbWDuLH5f20" title="WT-7RII talking robot, Waseda University / Takanishi Lab (2009)" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>
<figcaption>WT-7RII talking robot, Waseda University / Takanishi Lab (2009)</figcaption>
</figure>

Our vocal cords don't produce a clean sine wave. They snap shut hundreds of times a second, making a harsh, harmonic-rich buzz called the Rosenberg pulse:

```python
def rosenberg_pulse(f0=130, duration=0.8, sr=24000):
    phase = (np.arange(int(duration * sr)) / sr * f0) % 1.0
    p = np.where(phase < 0.40, 0.5 * (1 - np.cos(np.pi * phase / 0.40)),
        np.where(phase < 0.56, np.cos(np.pi * (phase - 0.40) / 0.32), 0.0))
    return np.diff(p, prepend=p[0])

save_ogg("02_rosenberg_buzz.ogg", rosenberg_pulse())
```

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="02_rosenberg_buzz.ogg">Your browser does not support audio playback.</audio>
</div>
<figcaption>Raw Rosenberg pulse.</figcaption>
</figure>

Next, that buzz travels through one continuous tube from your vocal cords to your lips. Four cavities along that tube shape four resonant peaks, called formants:

1. **F1** – throat and jaw opening (opens wider for "aaah", closes for "eee").
2. **F2** – mouth cavity and tongue body (moves forward for "eee", back for "ooo").
3. **F3** – lip rounding and tongue tip.
4. **F4** – larynx and head size (gives a voice its timbre).

In code, that's a few lines: push the Rosenberg buzz through four biquad filters tuned to "A".

```python
def biquad_bandpass(x, f, bw, sr=24000):
    r = np.exp(-np.pi * bw / sr)
    b = [(1 - r) * np.sqrt(1 - 2 * r * np.cos(4 * np.pi * f / sr) + r * r)]
    a = [1, -2 * r * np.cos(2 * np.pi * f / sr), r * r]
    return lfilter(b, a, x)

sig = rosenberg_pulse(f0=130, duration=0.8)
for f, bw in [(730, 80), (1090, 90), (2440, 120), (3400, 150)]:
    sig = biquad_bandpass(sig, f, bw)
save_ogg("02a_rosenberg_to_a.ogg", sig)
```

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="02a_rosenberg_to_a.ogg">Your browser does not support audio playback.</audio>
</div>
<figcaption>Rosenberg buzz shaped into "A" by 4 biquad filters.</figcaption>
</figure>

Real synthesizers flip the math: instead of filtering a buzz, they sum the harmonics directly and weight each one by the four formant curves.

```python
formants = [(730, 80), (1090, 90), (2440, 120), (3400, 150)]
gain = lambda f: np.prod([1 / np.sqrt(1 + ((f - fc) / (bw / 2)) ** 2) for fc, bw in formants])
sig = sum(
    (1 / k**1.5) * gain(k * 130) * np.sin(2 * np.pi * k * 130 * t)
    for k in range(1, 35)
)
save_ogg("02b_harmonics_to_a.ogg", sig)
```

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="02b_harmonics_to_a.ogg">Your browser does not support audio playback.</audio>
</div>
<figcaption>Same "A", built by summing weighted harmonics.</figcaption>
</figure>

Why four, and why those frequencies? They match the size of a human throat and mouth, all sitting below 4 kHz. Above that, higher resonances only add air, not vowel identity. Two formants separate "ee" from "oo". Four make it sound human. A fifth buys you nothing.

Try it yourself: say "AAAH", then slide into "OOO". Feel your tongue pull back and watch your lips round. You just tuned F2 and F3 by hand.

No samples, no neural net, just sine waves added together. Hearing an actual "AAAH" come out of six lines of Python made the whole thing stop feeling like magic.

## 3. Vowels

Great, I had a robot that could say "AAAH" at the doctor's office. Now, what would it take to say "Hello, world"?

Turns out linguists measured every vowel's formant frequencies decades ago. My bot pulled the standard tables (Peterson & Barney and Hillenbrand for English, Fant and Bondarko for Russian) and turned them into a plain Python dictionary:

```python
EN_VOWELS = {
    "AA": dict(F=(730, 1100, 2450), dur=0.16),
    "OW": dict(F=(520, 950, 2400), dur=0.17, F_end=(380, 820, 2300)),
    ...
}

RU_VOWELS = {
    "а": dict(F=(700, 1250, 2500), dur=0.17),
    "и": dict(F=(270, 2250, 2950), dur=0.15),
    ...
}

F4 = 3400  # larynx and head size, fixed for the whole voice
```

Three formant frequencies and a duration per vowel, plus an end target for English diphthongs that glide between two shapes. That was enough to chain vowels into a phrase, except a phrase made only of vowels sounds like someone talking underwater:

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-3a-tab-en" data-lang="en" aria-controls="audio-3a-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-3a-tab-ru" data-lang="ru" aria-controls="audio-3a-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-3a-panel-en" data-lang="en" aria-labelledby="audio-3a-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="03a_vowels_only_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Hello, world!" (vowels only)</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-3a-panel-ru" data-lang="ru" aria-labelledby="audio-3a-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="03a_vowels_only_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Привет, мир!» (только гласные)</p>
</div>
</div>
</figure>

## 4. Consonants

I needed consonants. A vowel is a shape of a tube, and you can hold it as long as you have breath. A consonant is an event in time.

Consonants come in two flavors:

1. **Stops** (`p`, `t`, `k`): you block the tube completely for a split second, build air pressure behind your lips or tongue, and pop it open in a 20-millisecond burst.
2. **Fricatives** (`s`, `sh`, `f`, `h`): you pinch the tube into a narrow gap so air hisses through it like filtered white noise.

Listen to one steady vowel followed by five bare syllables (`apa, ata, aka, asa, asha`). On the spectrogram right below it, you can literally see the three shapes: horizontal bars for the vowel, a blank gap with a vertical spike for `p / t / k`, and a high-frequency cloud for `s / sh`:

```python
burst = biquad_bandpass(white_noise(0.02), f=1800, bw=600)
hiss = biquad_bandpass(white_noise(0.12), f=6500, bw=1500)
```

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="03_vowels_and_consonants.ogg">Your browser does not support audio playback.</audio>
</div>
<figcaption>aaaa, apa, ata, aka, asa, asha</figcaption>
</figure>

<figure>
<img src="03_vowels_consonants_spec.png" alt="Spectrogram of aaaa, apa, ata, aka, asa, asha">
<figcaption>Spectrogram of aaaa, apa, ata, aka, asa, asha</figcaption>
</figure>

Drop those stops and hisses back between the vowels, and the underwater mumble snaps into actual words:

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-3b-tab-en" data-lang="en" aria-controls="audio-3b-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-3b-tab-ru" data-lang="ru" aria-controls="audio-3b-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-3b-panel-en" data-lang="en" aria-labelledby="audio-3b-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="03b_hello_world_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Hello, world!"</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-3b-panel-ru" data-lang="ru" aria-labelledby="audio-3b-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="03b_hello_world_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Привет, мир!»</p>
</div>
</div>
</figure>

Try it yourself: hold two fingers on your throat and say "sss", then flip to "zzz". Your mouth stays frozen; only your vocal cords switch on. Now say "apa" slowly and catch the tiny silence right before your lips pop open.

## 5. Two languages: robot ≠ робот

I wanted both English and Russian from day one, and that's how I learned each language needs its own phoneme table from scratch: `robot` and `робот` look like the same word, yet share almost no sounds. The engine underneath stays the same, only the phoneme table changes: run English through Russian phonemes and you get a heavy foreign accent, not English.

Russian has six stressed vowels and hard-soft consonant pairs; English has seventeen vowels and diphthongs, puffed `p/t/k` stops, and a curled-back `r`. Here are both phoneme tables side by side on the exact same engine:

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-4a-tab-en" data-lang="en" aria-controls="audio-4a-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-4a-tab-ru" data-lang="ru" aria-controls="audio-4a-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-4a-panel-en" data-lang="en" aria-labelledby="audio-4a-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="04a_phonemes_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "ka, ta, pa, ra, la, sha, ha, oo, ee. robot."</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-4a-panel-ru" data-lang="ru" aria-labelledby="audio-4a-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="04a_phonemes_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «ка, та, па, ра, ла, ша, ха, у, и. робот.»</p>
</div>
</div>
</figure>

Building both tables was the easy part. Tuning forty-plus English phonemes so they stopped sounding like a broken accent was where ears stopped being enough.

## 6. The spectrogram mirror

All forty-plus English phonemes had to be built from scratch. For the first couple of hours we tuned them by ear in headphones, and ears give out long before physics does: after an hour you can't tell why an English `K` still sounds like a spit. That was the turning point of the whole trip. We quit guessing and built a measurement loop: ran the synth on plosive test pairs (`car/par`, `core/pore`, `crunch/prunch`, `creep/preep`), laid our spectrogram right under an XTTS-v2 reference, and tuned the physics (anchored `K/P` bursts and the 3.5 kHz aspiration band) until the patterns lined up. To be crystal clear: the XTTS-v2 neural net is strictly a ruler here; not a single sample from it ever enters our synth.

![XTTS-v2 reference vs our v3 formant synth on K/P test pairs](kp8_ref_vs_v3.png "Stop guessing by ear: XTTS-v2 reference (top) vs our pure-Python formant synth (bottom) on English K/P test pairs: car/par, core/pore, crunch/prunch, creep/preep.")

Your ears lie; a spectrogram doesn't. Both languages now pronounced every consonant cleanly, which exposed the next wall: the voice still sounded like an elevator announcing the third floor.

## 7. An elevator announcing the third floor

That's when I discovered prosody. Natural speech isn't just phonemes; it rides on a separate pitch track (`F0`), phrase-final declination, word stresses, and micro-pauses. We bolted on a tiny intonation markup, and the robot stopped reciting text: it got attitude. Hear the exact same sentence first deadpan flat, then with a live `F0` curve.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-4-tab-en" data-lang="en" aria-controls="audio-4-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-4-tab-ru" data-lang="ru" aria-controls="audio-4-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-4-panel-en" data-lang="en" aria-labelledby="audio-4-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="04_prosody_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Well now, it is not just reading text anymore, it actually has attitude!" (first deadpan monotone, then expressive prosody)</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-4-panel-ru" data-lang="ru" aria-labelledby="audio-4-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="04_prosody_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Ну вот, теперь он не просто читает текст, а говорит как живой!» (сначала ровный монотонный лифт, потом живая просодия)</p>
</div>
</div>
<figcaption>Before and after on the same phonemes: deadpan elevator monotone vs F0 contour, stresses, phrasing, and micro-pauses.</figcaption>
</figure>

And right there, a ridiculously obvious thought hit me.

## 8. Notes instead of intonation

If speech intonation `F0` is just a separate pitch curve over time, what happens when you feed it musical notes instead of speech melody? We locked syllables to note durations, added subtle portamento between pitches and singing vibrato, and the robot stopped talking: it sang dead in tune, with zero samples and zero Auto-Tune.

To hear that leap directly, listen to the same line on the same baritone engine: spoken first, then sung a second later (the soprano melody lowered into baritone range).

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-5-tab-en" data-lang="en" aria-controls="audio-5-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-5-tab-ru" data-lang="ru" aria-controls="audio-5-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-5-panel-en" data-lang="en" aria-labelledby="audio-5-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="06_solo_sing_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "And the rockets' red glare, the bombs bursting in air." (spoken first, then sung by the same engine)</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-5-panel-ru" data-lang="ru" aria-labelledby="audio-5-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="06_solo_sing_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Широка страна моя родная, много в ней лесов, полей и рек.» (сначала сказано вслух, потом спето тем же движком)</p>
</div>
</div>
<figcaption>Same line, same engine: spoken aloud first, then sung straight off a musical score (dry solo baritone).</figcaption>
</figure>

One singing robot is fun. If one can hold a tune, why not put three more next to it?

## 9. A singer is not a mixing console

My first instinct was a monolithic `choir.py` that both sings all four parts and mixes them in one script. Halfway through I killed it. Sum four dry synthesized voices straight down the middle with no panning, no EQ, and no room, and you don't get a choir: you get four robots locked in a closet. Hear it for yourself: first a dry mono bass stem straight out of `sing.py`, then after the pause all four dry SATB stems piled into dead-center mono with zero mixing.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-6-tab-en" data-lang="en" aria-controls="audio-6-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-6-tab-ru" data-lang="ru" aria-controls="audio-6-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-6-panel-en" data-lang="en" aria-labelledby="audio-6-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="07_dry_bass_stem_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> 0:00 dry mono bass stem ("And the rockets' red glare...") -> 0:06 all 4 dry SATB stems summed raw in mono center</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-6-panel-ru" data-lang="ru" aria-labelledby="audio-6-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="07_dry_bass_stem_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> 0:00 сухой моно-стем баса («Много в ней лесов, полей и рек...») -> 0:06 все 4 сухих голоса SATB в моно-центре без сведения</p>
</div>
</div>
<figcaption>Before mixing: a dry solo bass stem from sing.py vs all four dry SATB stems summed raw in mono center.</figcaption>
</figure>

The architectural call was obvious: a singer should only sing, not pretend to be a mixing console. I moved `soprano`, `alto`, `tenor`, and `bass` into `sing.py` to output clean dry WAV stems, and handed the mixing to a separate project I'm building right now: my own audio studio (definitely a post of its own).

## 10. Four-part choir in two languages

Everything finally clicked together. I arranged the second half of verse one of *The Star-Spangled Banner* for four choir voices, rendered four dry stems, and mixed them in the studio like a real concert hall: soprano and alto panned slightly left and right, tenor and bass closer to center, chest warmth on the bass, harsh top end tamed on the soprano, glue compression on the choir bus, and a 2.2-second hall reverb.

Then I ran the exact same pipeline and the exact same studio mix on the Russian classic *Shiroka Strana Moya Rodnaya*, and the same physical model held up in both languages. Hear the jump from "four robots in a closet" above, and flip the tab to compare languages.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-7-tab-en" data-lang="en" aria-controls="audio-7-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-7-tab-ru" data-lang="ru" aria-controls="audio-7-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-7-panel-en" data-lang="en" aria-labelledby="audio-7-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="08_star_spangled_choir.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "And the rockets' red glare, the bombs bursting in air, gave proof through the night that our flag was still there. O say does that star-spangled banner yet wave o'er the land of the free and the home of the brave."</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-7-panel-ru" data-lang="ru" aria-labelledby="audio-7-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="09_shiroka_strana_choir.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Широка страна моя родная, много в ней лесов, полей и рек! Я другой такой страны не знаю, где так вольно дышит человек.»</p>
</div>
</div>
<figcaption>Four-part SATB choir, same pipeline and studio mix: EN The Star-Spangled Banner (second half of verse one), RU Широка страна моя родная.</figcaption>
</figure>

I never did get my Donald Duck. In three days, a synthesizer that speaks and sings four-part choir in two languages grew in its place. Turned out the best way to understand a black box is to refuse to rent one and build every hertz yourself.

---

P.S. Remember that mixing console and audio studio from step seven? Next post is about how we built it. Here's a quick taste of what it sounds like when it's not mixing a choir.

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="10_funk_112_teaser.ogg">Your browser does not support audio playback.</audio>
</div>
<figcaption>Teaser for the next post: funk at 112 BPM straight out of the audio studio.</figcaption>
</figure>
