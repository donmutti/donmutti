---
title: How I taught a robot to speak
description: Three days from an 80s arcade "pew-pew" to a four-part choir in pure Python, with no cloud TTS and no neural nets.
---

I'm building personal AI companions that go beyond text: they see, draw, run tools, and talk back. A companion stops feeling like a toy the moment it has a voice of its own, one you own down to the waveform instead of renting a cloud TTS API. Here is how my bot began that journey and, in three days, went from Donald Duck to a four-part choir.

## The dare

It started as a throwaway dare in Grok's Hood, our Telegram group: I told the bot to answer in Donald Duck's voice using pure Python, no cloud TTS and no neural nets. What came back wasn't a duck at all: it was an 80s arcade laser going "pew-pew".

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
<figcaption>Non-speech: the first "duck" was pure sine-glide beeps.</figcaption>
</figure>

Okay, looks like this won't be trivial.

## Source and filter

Honestly, I didn't even know what a sine wave was doing there. I just told the bot "no, make it actually talk", and that's how I learned human speech runs on a source-filter model: a glottal pulse (Rosenberg) pushed through a chain of resonant filters called formants (F1-F4). The bot wired it up while I watched, and suddenly actual vowels came out: flat and dead like a 1984 terminal, sure, but holy crap, it was talking.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-1-tab-en" data-lang="en" aria-controls="audio-1-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-1-tab-ru" data-lang="ru" aria-controls="audio-1-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-1-panel-en" data-lang="en" aria-labelledby="audio-1-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="02_formant_flat_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Hello, I am a robot, I am learning to speak."</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-1-panel-ru" data-lang="ru" aria-labelledby="audio-1-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="02_formant_flat_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Привет, я робот, я учусь говорить.»</p>
</div>
</div>
<figcaption>First real speech out of the formant synth: flat, constant pitch like a 1984 terminal, yet unmistakably talking. (EN: "Hello, I am a robot, I am learning to speak." / RU: «Привет, я робот, я учусь говорить.»)</figcaption>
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

We were playing with both English and Russian from the start, and I thought we were basically done, until I tried a consonant-heavy sentence and it came out as pure vowel mush. That's how I learned vowels are the easy part: consonants are pure physics chaos. Plosives like `p/t/k` need a tiny silence gap and a sharp noise burst, fricatives like `sh/s` need band-passed hiss, and everything has to glide into the next vowel (coarticulation) or your brain immediately calls bullshit. Listen to the same flat monotone line first with consonant bursts, fricative noise, and coarticulation turned off, then with the full consonant engine turned on.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-2-tab-en" data-lang="en" aria-controls="audio-2-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-2-tab-ru" data-lang="ru" aria-controls="audio-2-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-2-panel-en" data-lang="en" aria-labelledby="audio-2-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="03_consonants_before_after_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (no consonant physics -> full consonant engine, both flat pitch):</strong> "Keep the sparks ticking past six sharp steps."</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-2-panel-ru" data-lang="ru" aria-labelledby="audio-2-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="03_consonants_before_after_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (без физики согласных -> полный движок согласных, оба на ровном тоне):</strong> «Кошка тихо спит на крыше, ветер шумит и стучит в окно.»</p>
</div>
</div>
<figcaption>Before and after on the same flat pitch: vowel-formant mush with consonant bursts and fricatives stripped vs. crisp plosives, fricatives, and coarticulation. (EN: "Keep the sparks ticking past six sharp steps." / RU: «Кошка тихо спит на крыше, ветер шумит и стучит в окно.»)</figcaption>
</figure>

## Giving the voice attitude

Okay, now it could pronounce crisp words, and it still sounded like an elevator announcing floor three. That's when I learned about prosody: the pitch curve (`F0`), phrase declination, stress bumps, micro-pauses, and a hint of vibrato. We added a simple markup for stress and pitch accents, and suddenly the robot wasn't just reading text, it had attitude. Listen to the exact same sentence first on a dead-flat pitch, then with live prosody markup.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-3-tab-en" data-lang="en" aria-controls="audio-3-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-3-tab-ru" data-lang="ru" aria-controls="audio-3-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-3-panel-en" data-lang="en" aria-labelledby="audio-3-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="04_prosody_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (flat elevator -> live prosody):</strong> "Well now, it is not just reading text anymore, it actually has attitude!"</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-3-panel-ru" data-lang="ru" aria-labelledby="audio-3-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="04_prosody_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (ровный лифт -> живая просодия):</strong> «Ну вот, теперь он не просто читает текст, а говорит как живой!»</p>
</div>
</div>
<figcaption>Before and after: flat monotone elevator delivery vs. live intonation, stress bumps, phrasing, and micro-pauses. (EN: "Well now, it is not just reading text anymore, it actually has attitude!" / RU: «Ну вот, теперь он не просто читает текст, а говорит как живой!»)</figcaption>
</figure>

## Two languages, two phoneme tables, and the spectrogram loop

We had been playing with both Russian and English from the start, and that's when reality hit: Russian phonemes are not English phonemes. Feed English words through Russian phonemes (or Russian words through English phonemes) and the voice immediately falls apart. All forty-something English phonemes had to be built from scratch, and tuning dozens of them by ear was hopeless. That's what forced us to build a real measurement loop: render a clip, lay its spectrogram side by side against XTTS-v2, and tune the physics (like English `K/P` burst anchors and the 3.5 kHz aspiration band) until the shapes actually matched.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-4-tab-en" data-lang="en" aria-controls="audio-4-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-4-tab-ru" data-lang="ru" aria-controls="audio-4-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-4-panel-en" data-lang="en" aria-labelledby="audio-4-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="05_phonemes_before_after_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (Russian phonemes -> calibrated English phonemes):</strong> "Keep a calm cup of coffee, pack the crisp cape."</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-4-panel-ru" data-lang="ru" aria-labelledby="audio-4-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="05_phonemes_before_after_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (английские фонемы -> откалиброванные русские фонемы):</strong> «Привет, как дела? Это мой новый голос!»</p>
</div>
</div>
<figcaption>Wrong-language phoneme table vs. calibrated native phonemes: EN pushed through Russian phonemes vs. tuned English v3; RU pushed through English phonemes vs. tuned Russian. (EN: "Keep a calm cup of coffee, pack the crisp cape." / RU: «Привет, как дела? Это мой новый голос!»)</figcaption>
</figure>

![XTTS-v2 reference vs. our pure-Python formant synth v3 on English K/P bursts](kp8_ref_vs_v3.png "Stopping the guesswork: XTTS-v2 reference (top) vs. our pure-Python formant synth v3 (bottom) on English K/P bursts.")

## Singing by note

And then a stupidly obvious thought hit me: if speech pitch `F0` is just a curve over time, what happens if I feed it musical notes instead of speech intonation? We mapped syllables to note durations, added a bit of portamento and singing vibrato, and suddenly the robot wasn't talking anymore, it was singing in tune, with zero samples and zero Auto-Tune.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-5-tab-en" data-lang="en" aria-controls="audio-5-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-5-tab-ru" data-lang="ru" aria-controls="audio-5-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-5-panel-en" data-lang="en" aria-labelledby="audio-5-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="06_solo_sing_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (solo baritone):</strong> "And the rockets' red glare, the bombs bursting in air..."</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-5-panel-ru" data-lang="ru" aria-labelledby="audio-5-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="06_solo_sing_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (соло баритон):</strong> «Широка страна моя родная, много в ней лесов, полей и рек...»</p>
</div>
</div>
<figcaption>Short solo verses sung in tune by one dry baritone voice directly from a note score. (EN: "And the rockets' red glare, the bombs bursting in air..." / RU: «Широка страна моя родная, много в ней лесов, полей и рек...»)</figcaption>
</figure>

## Splitting the singer from the console

Naturally, the next idea was a four-part choir, and my first instinct was to hack a monolithic `choir.py` that sang and mixed everything in one script. Halfway through I killed it: a singer should only sing, not pretend to be a mixing console. So I moved `soprano`, `alto`, `tenor`, and `bass` into `sing.py` to output raw dry WAV stems, and handed the mixing to a separate project I'm building right now: my own professional audio studio (that one deserves its own post).

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Audio"><button type="button" role="tab" class="audio-tab" id="audio-6-tab-en" data-lang="en" aria-controls="audio-6-panel-en" aria-selected="true" tabindex="0">EN</button><button type="button" role="tab" class="audio-tab" id="audio-6-tab-ru" data-lang="ru" aria-controls="audio-6-panel-ru" aria-selected="false" tabindex="-1">RU</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-6-panel-en" data-lang="en" aria-labelledby="audio-6-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="07_dry_bass_stem_en.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (dry bass stem):</strong> "And the rockets' red glare, the bombs bursting in air..."</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-6-panel-ru" data-lang="ru" aria-labelledby="audio-6-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="07_dry_bass_stem_ru.ogg">Your browser does not support audio playback.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (сухая партия баса):</strong> «Много в ней лесов, полей и рек! Я другой такой страны не знаю...»</p>
</div>
</div>
<figcaption>Raw, unmixed dry mono bass stems straight out of sing.py before hitting the studio mixer. (EN: "And the rockets' red glare..." / RU: «Много в ней лесов, полей и рек! Я другой такой страны не знаю...»)</figcaption>
</figure>

## Four-part choir in two languages

I arranged *The Star-Spangled Banner* into four voice parts, rendered four dry stems, and mixed them in the studio like a real concert hall: soprano and alto slightly left and right, tenor and bass anchored toward the center, chest warmth boosted on the bass, upper-mid squeal carved out of soprano, glue compression on the choir bus, and a 2.2-second hall reverb.

Then I ran the exact same pipeline and the exact same studio mix on *Широка страна моя родная* in Russian, and the same physical model held both languages together. Here are both anthems side by side: switch the tab to hear the other language.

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
<figcaption>Four-part SATB choir, same pipeline and studio mix: EN The Star-Spangled Banner, RU Широка страна моя родная.</figcaption>
</figure>

Three days earlier I asked a bot for Donald Duck and got "pew-pew". Turns out the best way to understand a black box is to refuse to rent one and build every hertz yourself.

---

P.S. Remember that audio studio I mentioned? Next post is about how we built it. Here's a quick taste of what it sounds like when it's not mixing a choir.

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="10_funk_112_teaser.ogg">Your browser does not support audio playback.</audio>
</div>
<figcaption>Teaser for the next post: funk at 112 BPM straight out of the audio studio.</figcaption>
</figure>
