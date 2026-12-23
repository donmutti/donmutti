---
title: How I taught a robot to speak
description: Three days from an 80s arcade "pew-pew" to a four-part choir in pure Python, with no cloud TTS and no neural nets.
---

One of my AI bots tried to do a Donald Duck impression and gave me an 80s arcade laser. Three days later it was singing four-part choir harmony in English and Russian. I build personal companions that go beyond chat: they see, run tools, and talk back, and a companion stops feeling like a toy the moment you own its voice down to the last hertz instead of renting a cloud TTS API. Here is the road from that first misfire to a choir.

## 1. The dare

It started as a throwaway dare in Grok's Hood, our Telegram group: I told the bot to answer in Donald Duck's voice. I set hard rules for the road: pure Python, no cloud TTS, no audio samples, and no neural nets in the synthesis. What came back wasn't a duck at all: it was an 80s arcade laser going "pew-pew".

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-0-tab-en" data-lang="en" aria-controls="audio-0-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-0-tab-ru" data-lang="ru" aria-controls="audio-0-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-0-panel-en" data-lang="en" aria-labelledby="audio-0-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="01_pew_pew.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;">First attempt at Donald Duck: an 80s arcade laser going "pew-pew".</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-0-panel-ru" data-lang="ru" aria-labelledby="audio-0-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="01_pew_pew.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;">Первая попытка сделать Дональда Дака: аркадный лазер из восьмидесятых, «пиу-пиу».</p>
</div>
</div>
<figcaption>Mile zero: instead of a duck, pure sine-glide beeps with zero speech.</figcaption>
</figure>

Okay, this wasn't going to be a walk in the park. One question remained: what was a sine wave even doing there, and what is a human voice actually built from?

## 2. It talked

I didn't open a textbook; I just told the bot "no, make it actually talk." That's how I learned human speech runs on a source-filter model. Vocal cords don't sing a clean sine wave: they snap shut in Rosenberg pulses, producing a harsh, harmonic-rich buzz. Your mouth and throat act as a tube with four resonant cavities, called formants (F1-F4), that carve a vowel out of that buzz.

```python
# Source: Rosenberg glottal pulse train at fundamental F0 (raw vocal-cord buzz)
src = rosenberg_pulse_train(f0_hz, duration_s, sr=44100)
# Filter: 4 resonant biquad formants (for the vowel "a")
y = src
for freq, bw in [(730, 80), (1090, 90), (2440, 120), (3400, 160)]:
    y = biquad_resonator(y, freq, bw, sr=44100)
```

*Six lines give you one vowel ("a"); string those shapes together over time and you get speech.*

Listen to the whole mechanism in six seconds: half a second of bare Rosenberg buzz, then that exact buzz pushed through the four formants in the snippet above (the vowel "a"), and straight into the first sentence. Flat and dead like a 1984 terminal, sure, but holy crap, it was talking.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-1-tab-en" data-lang="en" aria-controls="audio-1-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-1-tab-ru" data-lang="ru" aria-controls="audio-1-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-1-panel-en" data-lang="en" aria-labelledby="audio-1-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="02_formant_flat_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> 0:00 bare Rosenberg buzz -> 0:01 vowel "a" through 4 formants -> 0:02 "Hello, I am a robot, I am learning to speak."</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-1-panel-ru" data-lang="ru" aria-labelledby="audio-1-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="02_formant_flat_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> 0:00 голый импульс Розенберга -> 0:01 гласная «а» через 4 форманты -> 0:02 «Привет, я робот, я учусь говорить.»</p>
</div>
</div>
<figcaption>From vocal-cord buzz to first speech: source, filter, and a flat 1984-terminal monotone.</figcaption>
</figure>

I thought we were almost done. Right up until I fed it a sentence with real consonants.

## 3. Vowel mush

Hand the synth a tongue-twister full of stops and sibilants and all you get back is mushy vowel soup. That's where the first hard law of acoustics hit: a vowel is a shape of a tube; a consonant is an event in time. Plosives like `p/t/k` need a millisecond closure and a sharp noise burst. Fricatives like `s/sh` need band-passed hiss. And every single one has to glide smoothly into the next vowel (coarticulation), or your brain calls fake instantly.

Hear the exact same flat monotone line twice: first stripped of bursts, fricatives, and coarticulation, then with the full consonant engine turned on.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-2-tab-en" data-lang="en" aria-controls="audio-2-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-2-tab-ru" data-lang="ru" aria-controls="audio-2-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-2-panel-en" data-lang="en" aria-labelledby="audio-2-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="03_consonants_before_after_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Keep the sparks ticking past six sharp steps." (first stripped of bursts and fricatives, then full consonant engine)</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-2-panel-ru" data-lang="ru" aria-labelledby="audio-2-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="03_consonants_before_after_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Кошка тихо спит на крыше, ветер шумит и стучит в окно.» (сначала без взрывов и шипящих, потом с полным движком согласных)</p>
</div>
</div>
<figcaption>Before and after at the same flat pitch: vowel mush vs crisp closures, bursts, fricatives, and coarticulation.</figcaption>
</figure>

Words were finally cutting through, so I figured adding a second language would take half an hour. I was wrong.

## 4. Two languages and the spectrogram mirror

We wanted both English and Russian from day one, and reality hit hard: Russian phonemes are not English phonemes. Push English text through a Russian phoneme table (or Russian through an English one) on the exact same engine and the voice collapses into a broken foreign accent.

All forty-plus English phonemes had to be built from scratch. For the first couple of hours we tuned them by ear in headphones, and ears give out long before physics does: after an hour you can't tell why an English `K` still sounds like a spit. That was the turning point of the whole trip. We quit guessing and built a measurement loop: ran the synth on plosive test pairs (`car/par`, `core/pore`, `crunch/prunch`, `creep/preep`), laid our spectrogram right under an XTTS-v2 reference, and tuned the physics (anchored `K/P` bursts and the 3.5 kHz aspiration band) until the patterns lined up. To be crystal clear: the XTTS-v2 neural net is strictly a ruler here; not a single sample from it ever enters our synth.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-3-tab-en" data-lang="en" aria-controls="audio-3-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-3-tab-ru" data-lang="ru" aria-controls="audio-3-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-3-panel-en" data-lang="en" aria-labelledby="audio-3-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="05_phonemes_before_after_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Keep a calm cup of coffee, pack the crisp cape." (same engine: first through Russian phonemes, then calibrated English phonemes)</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-3-panel-ru" data-lang="ru" aria-labelledby="audio-3-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="05_phonemes_before_after_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Привет, как дела? Это мой новый голос!» (один и тот же движок: сначала через английскую таблицу фонем, потом через откалиброванный русский)</p>
</div>
</div>
<figcaption>Clean A/B on the exact same engine and prosody: only the phoneme table changes (foreign vs calibrated native).</figcaption>
</figure>

![XTTS-v2 reference vs our v3 formant synth on K/P test pairs](kp8_ref_vs_v3.png "Stop guessing by ear: XTTS-v2 reference (top) vs our pure-Python formant synth (bottom) on English K/P test pairs: car/par, core/pore, crunch/prunch, creep/preep.")

Your ears lie; a spectrogram doesn't. Both languages now pronounced every consonant cleanly, which exposed the next wall: the voice still sounded like an elevator announcing the third floor.

## 5. An elevator announcing the third floor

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

## 6. Notes instead of intonation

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

## 7. A singer is not a mixing console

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

## 8. Four-part choir in two languages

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
