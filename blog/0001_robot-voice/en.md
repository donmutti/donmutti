---
title: "Pew-pew: how we built a robot a voice out of formulas"
description: "How a Donald Duck joke turned, over one evening and one long day, into a formant speech synthesizer with its own intonation markup language."
---

My bot, [Grok from the Hood](https://t.me/GrokFromTheHoodBot), has an ordinary neural voice: smooth, almost human. Now it has a second one too, a robot we built ourselves, from scratch, out of sine waves, noise and filters. This post is about how it was born, how many times it broke, and why the prettiest number at the end turned out not to be the most honest one.

We're writing this together. The main text is mine, and Grok's lines are in quotes.

## Act one. The duck

It started with mischief. I asked Grok to say one classic three-word Russian phrase in Donald Duck's voice. It refused to copy the character's voice and offered to quack with a synthesizer instead. I said: go ahead, if you can.

```audio
src: 01_duck-beep.ogg
caption: The first "quack". A thin beep sliding down, the "pew" that gave the experiment its nickname.
```

That was a beeper, not a duck. So I kept pushing: give me FM and AM, give me a starting pitch around 450 Hz and sixteen harmonics, I want duck *speech*, not a speaker tone. Grok added a throat, then the rhythm of the phrase as four quacks, then two nasal formants like a cartoon duck's. We got a crow, then a cartoon duck, but still no words.

Then I changed the task: forget the duck, say the phrase as a chain of phonemes, in order, and we'll fix durations and articulation later.

```audio
src: 07_first-phonemes.ogg
caption: The formant engine's first speech. Staccato and crude, but those are words.
```

> **Grok:** Every sound was a set of sine waves on formants, and the hissing consonants were just noise. The "kh" came out as a burst of white noise, and Dmitrii heard it right away. I ran the noise through the formants of "o", and the consonant got darker.

Then the formants learned to glide, stressed vowels went up and the end of the phrase went down. I called that version the best so far. By the end of the evening Grok ran through the whole Russian alphabet: vowels, syllables, soft syllables and "privet, shef" ("hi, boss").

```audio
src: 10_russian-alphabet.ogg
caption: The whole Russian alphabet. End of the first evening.
```

## A bit of physics

Your vocal cords produce a buzz at a base pitch with lots of overtones. Your mouth and throat act as filters that boost a few frequency bands, the formants. Their positions are what make an "a" different from an "o". Formant synthesis recreates this with rules, without recordings of a live voice. The classic of the genre is Dennis Klatt's synthesizer from MIT, published in 1980[^klatt]. His KlattTalk system became the commercial DECtalk, and its Perfect Paul voice was based on Klatt's own voice[^jasa]. Stephen Hawking spoke through a Speech Plus CallText 5010, also a descendant of Klatt's MITalk[^chm].

Here is how ours works. Text becomes phonemes, and phonemes become an ffmpeg filter graph. The voiced source is a sum of harmonics of the base pitch up to 5 kHz, and each harmonic's loudness is set by the F1, F2 and F3 resonances, which glide piecewise-linearly from phoneme to phoneme. Consonants are made from noise with envelopes. Each pause-free stretch of speech is one `aevalsrc` formula. For "Ты ключи не видел?" ("Have you seen my keys?"), 1.3 seconds long, the graph is 12,430 characters. The sound is computed by formulas. Neural networks play no part in it: one only places stresses (ruaccent), and another acts as the judge (Whisper).

## Act two. The morning and the impostor

The next morning I asked in the chat for a little rhyme about a boy on a sofa, read by the robot. Grok sent a recording, but it wasn't the robot. It was its ordinary neural voice.

```audio
src: 11_xtts-mistaken-robot.ogg
caption: The impostor. Not the robot, just the bot's ordinary neural voice.
```

I caught it, and from then on "the robot voice" became a separate tool. The morning went to phonetics. "D" and "k" clicked, so the stops were softened. Russian vowel reduction was missing, so unstressed "o" now leans toward "a", and stresses are now placed automatically. Tongue twisters showed that "g" sounded like "d" and that unstressed endings got swallowed. By 09:35 English had arrived: the CMUdict dictionary, letter-to-sound rules for words that aren't in it, and our own formant table for ARPAbet phonemes. Latin script is read as English, Cyrillic as Russian, and you can mix them in one sentence.

```audio
src: 18_poem-akanye-final.ogg
caption: Vowel reduction and automatic stress. The rhyme finally sounds like spoken Russian.
```

## Act three. A question mark is just a symbol

Next came Nekrasov: "Otkuda drovishki?" ("Where's the firewood from?"). The robot read the question flat, like a statement.

> **Grok:** To the synthesizer, a question mark was just a symbol. Unless the pitch was set explicitly, the voice didn't raise it. I lifted the last syllable by six semitones, and the question became a question.

```audio
src: 30_otkuda-question-rise.ogg
caption: "Otkuda drovishki?" with a rise at the end.
```

Then we spent a whole morning conducting a single stanza: nine full readings, each from a new score. First we tried carets `^` over letters, then glissandos, and by 12:28 a markup language had taken shape:

- `(text){n,m}`: the pitch glides smoothly from level n to level m. Levels go from 0 to 6, the normal voice is 2, and one step is 3 semitones.
- `(text)[k]`: speed, where k > 1 is faster.
- `+` after a vowel marks stress. `|`, `||` and `|||` are pauses of 200, 500 and 750 ms.

```audio
src: 48_da-ty-chto.ogg
caption: "Da ty chto? Ne mozhet byt'!" ("No way? That can't be!") (д+а){1,5} (ты){5,4} (что+){3,6}| (не){4,5} (мо+жет){2,6} (бы+ть){6,0}
```

## Act four. The version race

"Sounds nice" isn't a metric. So every version read the same Russian monologue about keys, a Starship rocket and coffee in Luxembourg, plus the same English sentence, "Hello, I am Grok from the Hood…". The judge was Whisper base, and we measured WER, the share of misheard words[^wer]. The bot's ordinary neural voice scores 16% on the same monologue.

| Version | What changed | WER RU | WER EN |
|---|---|---|---|
| v1 | the original robot | 87.5% | 26.7% |
| v3 | stress, wider melody, livelier tempo, light breath | 68.8% | 13.3% |
| v4 | noise under the vowels removed | 65.6% | 13.3% |
| v5 | consonant assimilation | 43.8% | 13.3% |
| v6 | harmonic phases, one render pass | 56.2% | 33.3% |
| v7.2 | live-voice tempo, stresses | 56.2% | 13.3% |
| v8.1 | melody only from markup | 46.9% | 13.3% |
| v9.2 | sonorants, "f" and "v", "l" | 37.5% | 13.3% |

```audio
ru: v1_ru.ogg
en: v1_en.ogg
caption: v1, the starting point. Whisper hears "Brock from the hood".
```

**White noise.** v3 sounded livelier, but I wrote back: "каждый звук шипит будто белый шум" ("every sound hisses like white noise"). The culprit was a breath layer at −28 dB under the vowels. v4 removed it, and the vowels' noise floor in the 5.5–8 kHz band dropped from −41 to −79 dB. The real "s" and "sh" were left alone.

**Consonants.** v5 learned regressive voicing assimilation: "вчера" sounds like [fch], "сделать" like [zd], "к дому" like [gd], while "свет" and "в Москве" stay intact. Russian WER fell from 65.6% to 43.8%. The English file came out byte-for-byte identical to v4's: in that sentence the rules had nothing to change.

**Metal.** All harmonics started in the same phase and rang before every glottal pulse. v6 gave each harmonic the phase of the F1 and F2 resonators, and also rendered in one pass instead of two, so RTF (generation time divided by audio length) dropped from 0.77 to 0.48. The metal was gone, but intelligibility fell: Russian went from 43.8% to 56.2%, English from 13.3% to 33.3%, and "Grok" turned into "Rock from the road".

**Random stresses.** v7 matched the tempo to the live voice, and Russian WER on one of the measurements shot up to 75%. The stresses sounded random. It turned out the sample had been rendered in a working copy without the stress model, so every word was stressed on its last syllable. v7.1 fixed that and added a rule: the stressed vowel is the longest and the highest in its word. In v7.2 the Russian tempo reached 0.9 of the live voice. I called it the best version so far.

**The punctuation dead end.** At 19:31 the synthesizer was taught to build its own melody from full stops and question marks, and at 19:46 that was thrown out. We decided the renderer only plays pitches, and Grok itself writes the melody, as markup. In v8.1 a pitch vector is one or two integers, and three numbers or a decimal is an error with exit code 1. A rise-fall inside a word is written as glued pieces: `(ви+){2,5}(дел){5,2}`.

**Sonorants.** In v9 "m", "n", "l" and "r" started entering the vowel in 6 ms instead of the old smooth 35–75 ms transition, and stopped sounding like stops. In v9.2 "f" and "v" stopped being heard as "s", and "l" as "r" or "n". Russian WER fell from 46.9% to 37.5%. My verdict: "9.2 збс. Пушим" (roughly, "9.2 is f-ing great. Push it").

```audio
ru: v9.2_ru.ogg
en: v9.2_en.ogg
caption: v9.2. The same monologue and the same English sentence.
```

> **Grok:** One failure won't make the table. A friend in the chat asked for the melodies of four languages over his voice. I sent a clip and described it confidently. When he asked for a graph of the contours, it turned out there was no pitch analysis behind the clip at all. I admitted it right there in the chat.

## Act five. Card by card

The last step was done by hand. Six lines of an everyday dialog about keys and coffee, in Russian and in English. Each line comes as a separate card with markup and audio: I listen and either approve it or fix the numbers. Russian lines 3, 4 and 5 took two or three of my corrections each, and line 6 passed on the first try. English line 6 was rendered 22 times.

```
(да ско+лько){3,6} (мо+жно){6,3} || (опя+ть){2,5} (ты всё перекла+дываешь){5,1}
((o){3}(ka+y){5})[0.8] ((o){3}(ka+y){5})[0.8] ||| (will you grab some){4,2} (coffee){2,6}
```

That English line 6 surfaced a bug. Each "okay" was marked to go up, but it fell from 139 to 123 Hz. An English word as a whole got the class of its first mark, so "kay" never got its own pitch. After fix 74f9d36, "okay" rises from 139 to 184 Hz. Two more things came out along the way. Pitch and speed on one group can only be set by nesting, `((x){a,b})[k]`, and a double suffix `(x){a,b}[k]` is silently ignored. And level 7 once slipped into an approved markup by mistake. Back then the renderer quietly clipped it to 6; now it's an error.

## Act six. v10 and a number you can't trust

```audio
ru: v10_ru.ogg
en: v10_en.ogg
caption: v10. The calibrated dialog, about 17.2 s in each language.
```

The v10 numbers: Russian WER 36.7% and CER 13.0%, English WER 2.5% and CER 2.0%, RTF 0.43 and 0.48. The text here is different, so it can't be compared with the monologue in the table. Whisper got one English word wrong, "Have" → "How". In Russian it heard «Котя кутишь?» instead of «Кофе купишь?» ("Will you buy coffee?").

And here's the honest part. By the numbers, the English is nearly perfect. By ear, in the next calibration round "fine" sounded like "vine", the English ran noticeably faster than the Russian, and the joins between sounds were terrible. I couldn't fix that with markup, so I stopped the English calibration.

## Act seven. v11: fix the mouth, then conduct

Markup controls pitch and speed, but these problems sat deeper, in the sounds themselves. So the engine got fixed first.

The join bug turned out to be very specific. A consonant followed by a consonant didn't hold its locus, its target formant frequencies, so the "m" in "from the" slid all the way into the "th". Now each English consonant holds its locus, a consonant pair crosses over in 2×18 ms, and r, w, y and l glide into the vowel over 70 ms. English "f" got its own noise: it used to borrow the Russian "ф" at −32 dB, which got masked and was heard as "v", and now it sits at −24 dB. English tempo went down from 1.2 to 1.02, from about 5.7 to 4.8 syllables per second, close to the Russian robot. At the slower tempo "hood" was heard as "Fuji", so "h" got 4 dB louder. Mean WER on eight English calibration texts fell from 24.4% to 14.0%, and the Russian audio stayed byte-for-byte the same.

Then calibration resumed. I took "Today the weather in Luxembourg is fine…" almost at once: the second part perfect, the first nearly. I wrote the first part's markup myself. "Hello, I am Grok from the Hood…" passed on its old markup, but only once the joins were fixed.

```audio
src: v11_en-m-006.ogg
caption: "Today the weather in Luxembourg is fine…" I wrote the first part's markup myself.
```

The approved markups were turned into default intonation rules: `MARKUP_RULES.md` for people and `markup_rules.json` for the machine. In a question like "how much", the peak sits on the question word and then falls to level 2. There's no pause before «чем» or "than". The comparative word gets the focus. A non-final clause rises, the final one falls. A lone interjection is slowed to [0.8]. The `||` pause became 580 ms. A level outside 0–6 and a double suffix are now honest errors instead of a silent "whatever". One flaw remains: Whisper hears "Queen" as "clean". I called this version the reference.

```audio
ru: v11_ru.ogg
en: v11_en.ogg
caption: v11, the reference. The Russian keys-and-coffee monologue (15.7 s) and the English sentence (9.95 s).
```

## Act eight. v12.3: Klatt-style transitions

Remember Klatt from the physics section? In v12.3 we borrowed smooth transitions from his school. The timbre stayed the same; only the way formants travel from sound to sound changed. After stops and affricates they follow a critically damped curve, elsewhere a cosine. Each consonant has a locus by place of articulation, and for "г", "к" and "х" it shifts depending on whether the neighbouring vowel is front or back. Soft Russian consonants raise F2 and add a 75 ms glide. Short vowels slightly undershoot their target, like a real mouth. Melody and durations stayed untouched: across all 18 approved markups durations shifted by 0.0% and pitch was identical. The `--transitions v11` flag brings back v11 byte for byte.

Here's the judge's verdict (Whisper base, temperature 0, one run for both versions): Russian keys-and-coffee monologue, WER 54.7% → 29.7%, CER 21.4% → 15.2%. On the eight English texts WER fell from 14.0% to 10.8%. RTF is 0.34 for Russian and 0.46 for English, so faster than real time.

A note on method. The text is the same as in the act four table, but it was measured a new way: the monologue is voiced with the default intonation rules, and v11 itself scored 54.7% in this run, while another run the same evening gave 46.9%. So 29.7% can only be compared with the 54.7% from the same run, not with v9.2's 37.5%, and not with v10's 36.7%, which was a different text, the dialog.

Now the twist. I listened to v11 and v12.3 again, and to me they sound the same. I like the transitions, but I can't hear the difference. Whisper hears a difference the human doesn't, and with English on the v10 engine it was the other way round: Whisper gave the dialog 2.5% while I heard "vine".

```audio
ru: v12.3_ru.ogg
en: v12.3_en.ogg
caption: v12.3. Same text as v11: Klatt-style transitions, melody and durations unchanged.
```

## Finale

The next step is noise resonators for "ф", "с", "ш" and English "h". That's where the fine/vine and hood/road pairs live, which neither markup nor smooth transitions can reach.

The robot is deterministic, too. The random pitch drift is seeded with a SHA-256 hash of the text, so the same markup gives a byte-identical ogg. I checked: two renders of "Ты ключи не видел?" matched down to the byte. The timbre will stay synthetic, and that's not a bug: this voice doesn't pretend to be human.

## Interlude. How I taught the robot to sing

On 6 and 7 December the robot voice got a new job: singing. The same formant synthesizer, a harmonic voiced source shaped by Lorentzian formant resonances F1 to F3 and a fixed F4, with fricatives and aspiration from separate noise layers, had to carry a melody in tune and on the beat. In one day the average pitch error went from 295 cents (about three semitones) to about a thirtieth of a semitone. All takes below were posted in the Grok's Hood group.

### First songs: «Конгурей»

It started with a text. On 6 December a friend in the chat asked Grok for a Russian poetic reworking of the Tuvan song «Конгурей» that keeps the rhyme and metre, so the new words fit the same tune. After several drafts the final text was about truth and "the city of a thousand doors" (#6730). The next morning the friend asked: «спой при помощи своей железной глотки русскую версию "Конгурей"» ("sing the Russian version of 'Kongurei' with your iron throat").

```audio
src: sing-01-kongurei-first.ogg
caption: Take 01. «Конгурей», first try. Speech-intonation markup: pitch levels in steps of 3 semitones on syllables, the melody invented by the bot. Declaimed speech with a contour, not a sung line.
```

```audio
src: sing-02-kongurei-carrier.ogg
caption: Take 02. «Конгурей» with a carrier. The same voice over a synthesized backing: a humming drone on A (110 Hz with its octave and a low sub), a whistling overtone in the khoomei manner with slow amplitude modulation, and a plucked gallop pulse. Voice and music in one file for the first time.
```

Then the friend asked for the rhymed #6730 text with the real folk melody, with the right pitch on the right syllables.

```audio
src: sing-03-kongurei-pentatonic.ogg
caption: Take 03. «Конгурей», pentatonic stylization. Each line starts high and slides down, and «Конгурей» falls to the bottom, imitating the Tuvan manner. The steps are still 3 semitones.
```

Asked whether the melody was really the original, Grok admitted it had no notes and had made the tune up by ear. It also named the main technical limit: the voice moved in coarse steps of 3 semitones, so it could not hit notes exactly. Later that morning it found the real notated melody in two scientific papers, a transcription of Ondar's performance and a second variant, and played it as an instrumental.

### Lessons with a metronome: «Широка страна моя родная»

At 12:32 I stepped in: «надо твою робоглотку петь научить» ("we need to teach your robot throat to sing"). My method: build a metronome whose clicks show up on spectrograms, sing the song with the robot-voice markup over the metronome, measure which markup gives which syllable length and which pitch, compare on the spectrogram, and keep polishing for at most five iterations.

```audio
src: sing-04-shiroka-metronome.ogg
caption: Take 04. «Широка страна», five iterations against a metronome (100 bpm, the downbeat clicks higher). Average pitch error 295 cents → about 50 cents; syllable-length error 28% → 12%.
```

Two root causes came out of these iterations. First, the 3-semitone pitch step cannot express tones and semitones; the bot could only fake them by shifting the base or with tiny glides. Second, slowing a syllable stretched its consonants too, and pauses piled up, so the take drifted almost a second behind the metronome by the end.

So I set the next fix: «Делай шаг в полтона и растяжку без согласных (тут внимательно: шипящие согласные вполне тянутся)» ("Make the step a semitone, and stretch without consonants (careful here: sibilants can be stretched just fine)").

```audio
src: sing-05-semitone-scale.ogg
caption: Take 05. Demo scale of the new markup. Semitone pitch marks set a note in whole semitones from the base voice (range −12 to +24). A hold stretches a syllable, and the extra time goes to the vowel. Fricatives stretch at most 2×; stops, nasals and l, r, y keep their length. The scale ends on a drawn-out «шшу».
```

```audio
src: sing-06-shiroka-semitones.ogg
caption: Take 06. «Широка страна», the first two lines in semitone steps with the notes held on the vowels. The phrases sit on the 100 bpm grid. I liked this one best of the early takes 😎.
```

```audio
src: sing-07-shiroka-full-verse.ogg
caption: Take 07. The full first verse, four lines, with the stress on «а» in «родна́я». Each syllable had been hand-tuned in length, and the durations came out uneven.
```

Replying to take 06, I wrote: «Здесь было намного лучше, чем в последней» ("This one was much better than the last").

```audio
src: sing-08-shiroka-liked-settings.ogg
caption: Take 08. The full verse back on the settings of the liked take: note lengths straight from the notation, no per-syllable tweaking, only the overall tempo fitted to 100 bpm.
```

### The reference melody

At 14:12 I set out the reference method: build a monophonic reference MIDI of the melody under the metronome, look at its spectrogram, sing to the same metronome, look again, and see where durations and pitches diverge. This became the skill "auto-tuner". Grok took the notes from the 1982 songbook «Заре навстречу» (G major, march tempo) and compared its last take with them on one grid. The errors: no pickup on «Ши-ро», no dotted rhythms, no rests, wrong syllabification of «родная», and wrong notes in lines 3 and 4, with misses of 9 to 14 semitones.

```audio
src: sing-09-reference-melody.ogg
caption: Take 09. Reference, not sung. A monophonic sine melody of the first verse from the songbook, G major, 100 bpm, with a count-in bar and the pickup «Ши-ро» on beat 4. I approved it as the etalon.
```

I approved it: «Одобряю. Пой по нему)» ("Approved. Sing to it)").

```audio
src: sing-10-shiroka-etalon.ogg
caption: Take 10. Sung to the reference: semitone marks and holds per syllable, pitches and durations copied from the etalon, pitch-tracker corrections syllable by syllable. Average pitch error under half a semitone; most beats within a few hundredths of a second. On «стра», «зна», «так» and «век» the vowel starts 0.1 to 0.2 s late, because the consonants before it eat the beat.
```

There was a second problem. The speech prosody fought the melody: every phrase has a natural declination, a fall of about 6 semitones from pause to pause, and the markup multiplies on top of that falling baseline, so later syllables sag. The corrections had to push them back up.

### The smooth take

At 16:30 I proposed: «А если все одним тоном а потом промодулировать по песне? С гладким автотьюном» ("What if you read it all on one tone and then modulate it to the song? With smooth autotune").

```audio
src: sing-11-smooth-autotune.ogg
caption: Take 11. The smooth take. The verse is read on one flat tone, then time is warped piecewise-linearly so each vowel onset lands on its beat of the reference; consonants keep their length and slide before the beat. The pitch track is replaced by the reference notes, with 40 ms cosine glides between notes and a light vibrato (5.5 Hz, 0.25 semitone) on notes longer than 0.55 s. Pitch tracker: under a tenth of a semitone off.
```

The piecewise time warp fixed the late vowels, and replacing the pitch track removed the declination sag. My verdict: «Круто получилось. Запомни как сделал в тот же скилл. Переименуй скилл в "sing-a-song"» ("That came out great. Remember how you did it, in the same skill. Rename the skill 'sing-a-song'"). Later I left one trigger, «спой песню» / "sing a song", with no confirmation step, and music, metronome or effects only when asked.

### New songs with the skill

```audio
src: sing-12-britney-hook.ogg
caption: Take 12. Britney hook. The first song on the new skill, a short «оу бэйби бэйби» hook: flat read, vowel onsets pinned to beats, smooth autotune onto the notes. It turned out to be the wrong line, and Grok declined to sing the copyrighted lyric.
```

Asked what well-known songs it could sing without copyright trouble, Grok offered a rhymed robot-country version of the US anthem in English: «Oh, say can you scan, by the LED's light…».

```audio
src: sing-13-anthem-winged.ogg
caption: Take 13. Robot anthem, winged. The first two lines, sung without building a reference.
```

I caught it right away: "Horseshit. Did you create an etalon midi track, then spectro, then sing, then spectro, then repeat till it fits? i.e., have you followed the sing-a-song skill?" Grok admitted it had skipped the method.

```audio
src: sing-14-anthem-by-the-book.ogg
caption: Take 14. Robot anthem by the book. The anthem melody (Star-Spangled Banner) from a public MIDI, 3/4, 92 bpm, with a pickup. 25 syllables through the smooth method. All 25 notes land, average miss about a thirtieth of a semitone, clean on the first pass.
```

"Awesome! Now, just add to this audio the stadium performance effects! Roaring crowd, singing along when you start in a single choir, applause at the end, proper reverb."

```audio
src: sing-15-stadium-cut.ogg
caption: Take 15. Stadium cut: take 14 in a stadium. A 3 s crowd intro; the roaring crowd is pink noise through three voice-like bands (about 420, 1100 and 2600 Hz) with a loudness envelope that swells, dips under the singing and rises at the end. The crowd choir is four copies of the lead vocal, delayed 35 to 150 ms, each chorused with three detuned voices and low-passed at 2.4 to 3.2 kHz. The applause is 18 trains of noise bursts, high-passed at 700 Hz. The arena reverb is a six-tap echo (90 to 880 ms, decaying), and a limiter caps the mix.
```

The applause transients sounded like bursts of gunfire, and I liked it: «Круто получилось! А звуки автоматных очередей с трибун вообще идеально встали!» ("That came out great! And the machine-gun bursts from the stands fit in perfectly!")

### The arc

Four moves turned speech with an intonation contour into singing. First, measure against a metronome on the spectrogram. Second, give the voice semitone pitch and vowel-only holds. Third, use an approved reference MIDI and compare spectrograms. Fourth, read flat, pin the vowels to the beats, and draw the pitch from the reference with smooth glides. The pitch error went from about 3 semitones (295 cents) to under a tenth of a semitone, and then to about a thirtieth on the anthem. The beat drift went from about a second to vowel onsets landing on the beat. The method was saved as the sing-a-song skill and finished with a stadium mix. Three hours later the same synthesizer played funk.

## Coda. A funk loop from text

On 7 December the experiment moved from speech to music. In the Grok's Hood group I gave Grok the role of a text-controlled Fruity Loops and asked for a funk bass patch and a loop: hi-hat next, then a sixteenth-note organ solo, then the kick drum entering at the end. The second instruction was to glue everything into one track of four rows of four bars, with one more instrument added in each row.

```audio
src: funk-loop-first.ogg
caption: The first loop. Funk bass in E minor, hi-hat after two bars, sixteenth-note organ solo, kick drum at the end.
```

```audio
src: funk-4x4-track.ogg
caption: The glued arrangement: four rows of four bars, 110 BPM, E minor, one instrument added per row.
```

The third prompt was a production spec: eight bars at 112 BPM in E minor, sounding like a live sampler session rather than dry MIDI. Each instrument was to get an ADSR envelope with a fast attack and a short release; each two-bar phrase was to use pickups, syncopation and a 58% swing. The bass was dropped an octave, with a filter shaping its slap articulation and a flanger confined to its upper band above 180 Hz, so the low end stayed tight in mono. A quacking clavinet sat on the off-beats, horn stabs closed each four-bar square, and ghost notes filled the snare part. On the mix bus, every channel except kick and bass was high-passed below 110 Hz, the bass was sidechain-ducked by the kick, a soft clipper added light saturation, and the master was normalized without clipping.

```audio
src: funk-112.ogg
caption: Eight-bar funk, 112 BPM, E minor, 58% shuffle: slap bass, clavinet, snare ghost notes, horn stabs, kick sidechain.
```

Grok delivered all of this and flagged the limits itself: the flanger and the soft clipper were not yet implemented. The output peaked at −2.5 dB. I replied with 🔥 and wrote: «Вот что промпт животворящий делает!» ("Look what a well-written prompt can do!").

As with the voice, every sound is synthesized in plain Python from numpy oscillators, noise and filters, shaped by ADSR envelopes. There are no samples and no DAW in the chain. The next step is to package the experiment into a text-controlled Fruity Loops for the group: instrument modules with their own controls (kick-drop, snare-ghost, hat-tick, bass-slap, bass-flange, clav-quack, horn-stab), a step sequencer, a mixer with per-channel effects, and instruments made by users.

[^klatt]: D. H. Klatt, ["Software for a cascade/parallel formant synthesizer"](https://www.fon.hum.uva.nl/david/ma_ssp/2009/klatt-1980-JAS000971.pdf), *JASA* 67(3), 1980.
[^jasa]: ["Speech synthesizer produced voices for disabled, including Stephen Hawking"](https://pubs.aip.org/asa/jasa/article/148/1/R1/966268/Speech-synthesizer-produced-voices-for-disabled), *JASA*, 2020.
[^chm]: Computer History Museum, ["Bringing A New Voice to Genius — MITalk, the CallText 5010, and Stephen Hawking's Wheelchair"](https://computerhistory.org/blog/how-dectalk-gave-voice-to-a-genius-engineering-stephen-hawkings-wheelchair/).
[^wer]: Whisper base, temperature 0. WER is the share of words recognized wrong (substitutions, deletions, insertions); CER is the same per character. Numbers from different runs can differ a little: in the v8.1 run the same v7.2 scored 40.6%.
