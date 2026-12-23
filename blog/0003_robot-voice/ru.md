---
title: "Как я научил робота говорить"
description: "Три дня от аркадного «пиу-пиу» из восьмидесятых до четырёхголосого хора на чистом Python, без облачных TTS и нейросетей."
---

Я строю персональных ИИ-компаньонов, которые умеют больше, чем просто переписываться: они видят, рисуют, запускают инструменты и отвечают вслух. Компаньон перестаёт ощущаться игрушкой в тот момент, когда у него появляется собственный голос, которым ты владеешь до последней звуковой волны, а не арендуешь по API у облачного TTS. Вот как мой бот начал этот путь и за три дня прошёл от Дональда Дака до четырёхголосого хора.

## На слабо

Всё началось с шутки в нашем Telegram-чате «Грок со Двора»: я подначил бота ответить голосом Дональда Дака на чистом Python, без облачных TTS и без нейросетей. В ответ прилетела никакая не утка, а аркадный лазер из восьмидесятых, делающий «пиу-пиу».

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-0-tab-ru" data-lang="ru" aria-controls="audio-0-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-0-tab-en" data-lang="en" aria-controls="audio-0-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-0-panel-ru" data-lang="ru" aria-labelledby="audio-0-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="01_pew_pew.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;">Первая попытка сделать Дональда Дака: аркадный лазер из восьмидесятых, «пиу-пиу».</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-0-panel-en" data-lang="en" aria-labelledby="audio-0-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="01_pew_pew.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;">First attempt at Donald Duck: an 80s arcade laser going "pew-pew".</p>
</div>
</div>
<figcaption>Без речи: первая «утка» оказалась чистыми синусоидальными писками.</figcaption>
</figure>

Ладно, похоже, лёгкой прогулки не будет.

## Источник и фильтр

Честно говоря, я тогда даже не понимал, что там вообще забыла синусоида. Я просто сказал боту: «нет, заставь его говорить по-настоящему». Так я узнал, что человеческая речь устроена по модели «источник + фильтр»: голосовой импульс связок (Розенберга) прогоняется через каскад резонансных фильтров, которые называются формантами (F1-F4). Бот собрал это прямо у меня на глазах, и наружу вдруг полезли настоящие гласные: плоские и мёртвые, как терминал 1984 года, но, чёрт возьми, он заговорил.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-1-tab-ru" data-lang="ru" aria-controls="audio-1-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-1-tab-en" data-lang="en" aria-controls="audio-1-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-1-panel-ru" data-lang="ru" aria-labelledby="audio-1-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="02_formant_flat_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Привет, я робот, я учусь говорить.»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-1-panel-en" data-lang="en" aria-labelledby="audio-1-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="02_formant_flat_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Hello, I am a robot, I am learning to speak."</p>
</div>
</div>
<figcaption>Первая настоящая речь формантного синтезатора: плоская, как терминал 1984 года, но это уже голос. (RU: «Привет, я робот, я учусь говорить.» / EN: "Hello, I am a robot, I am learning to speak.")</figcaption>
</figure>

```python
# Источник: последовательность импульсов Розенберга на основной частоте F0
src = rosenberg_pulse_train(f0_hz, duration_s, sr=44100)
# Фильтр: каскад резонансных биквадратных формант (F1, F2, F3, F4)
y = src
for freq, bw in [(730, 80), (1090, 90), (2440, 120), (3400, 160)]:
    y = biquad_resonator(y, freq, bw, sr=44100)
```

*Весь момент озарения в шести строчках: жужжание голосовых связок, пропущенное через четыре резонансные полости.*

## Согласные как чистый физический хаос

Мы с самого начала гоняли и английский, и русский, и мне уже показалось, что задача почти решена, пока я не скормил ему обычную фразу и не получил сплошную кашу. Так до меня дошло, что гласные были разминкой: настоящая физическая дичь начинается на согласных. Взрывным вроде `p/t/k` нужны микропауза и резкий шумовой щелчок, щелевым вроде `sh/s` нужно полосовое шипение, и всё это обязано плавно перетекать в следующую гласную (коартикуляция), иначе мозг мгновенно чует фальшь.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-2-tab-ru" data-lang="ru" aria-controls="audio-2-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-2-tab-en" data-lang="en" aria-controls="audio-2-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-2-panel-ru" data-lang="ru" aria-labelledby="audio-2-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="03_consonants_before_after_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (до -> после):</strong> «Кошка тихо крадётся по крыше, шумно шипит и стучит когтями.»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-2-panel-en" data-lang="en" aria-labelledby="audio-2-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="03_consonants_before_after_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (before -> after):</strong> "Keep the sparks ticking past six sharp steps."</p>
</div>
</div>
<figcaption>До и после: размазанная ранняя попытка против собранных взрывных, шипящих и коартикуляции. (RU: «Кошка тихо крадётся по крыше, шумно шипит и стучит когтями.» / EN: "Keep the sparks ticking past six sharp steps.")</figcaption>
</figure>

## Характер вместо лифта

Окей, слова он выговаривать научился, но звучал всё ещё как лифт, объявляющий третий этаж. Тут я познакомился с просодией: кривой основного тона (`F0`), спадом интонации к концу фразы, ударными горбами, микропаузами и лёгким вибрато. Мы прикрутили простую разметку для ударений и интонационных акцентов, и робот перестал просто зачитывать текст: у него появился характер.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-3-tab-ru" data-lang="ru" aria-controls="audio-3-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-3-tab-en" data-lang="en" aria-controls="audio-3-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-3-panel-ru" data-lang="ru" aria-labelledby="audio-3-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="04_prosody_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Ну вот, теперь он не просто читает текст, у него появился характер!»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-3-panel-en" data-lang="en" aria-labelledby="audio-3-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="04_prosody_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Well now, it is not just reading text anymore, it actually has attitude!"</p>
</div>
</div>
<figcaption>Живая интонация, ударные акценты, фразировка и микропаузы. (RU: «Ну вот, теперь он не просто читает текст, у него появился характер!» / EN: "Well now, it is not just reading text anymore, it actually has attitude!")</figcaption>
</figure>

## Английские фонемы и конвейер по спектрограммам

Мы с самого старта играли и с русским, и с английским, и тут реальность дала сдачи: русские фонемы не равны английским, так что все сорок с лишним английских пришлось проектировать с нуля. Погоди, их десятки, намного больше, чем букв в алфавите: как мне вообще настраивать всё это руками? Именно это заставило нас бросить угадывания на слух и собрать нормальный инженерный конвейер: рендерим клип, кладём его спектрограмму рядом с XTTS-v2 и крутим физику (вроде привязки взрыва на английских `K/P` и полосы придыхания на 3.5 кГц), пока картинки реально не совпадут.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-4-tab-ru" data-lang="ru" aria-controls="audio-4-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-4-tab-en" data-lang="en" aria-controls="audio-4-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-4-panel-ru" data-lang="ru" aria-labelledby="audio-4-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="05_phonemes_before_after_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (до -> после):</strong> «Капитан купил крепкий кофе, потом пошёл пешком по парку.»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-4-panel-en" data-lang="en" aria-labelledby="audio-4-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="05_phonemes_before_after_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (before -> after):</strong> "Keep a calm cup of coffee, pack the crisp cape."</p>
</div>
</div>
<figcaption>Калибровка взрывных K/P: ранний проход против настроенного движка. (RU: «Капитан купил крепкий кофе, потом пошёл пешком по парку.» / EN: "Keep a calm cup of coffee, pack the crisp cape.")</figcaption>
</figure>

![Сравнение спектрограмм XTTS-v2 и нашего формантного синтезатора v3 на английских взрывных K/P](kp8_ref_vs_v3.png "Конец гаданию на слух: эталон XTTS-v2 (сверху) против нашего формантного синтезатора v3 на чистом Python (снизу) на английских K/P.")

## Пение по нотам

А потом в голову пришла до смешного очевидная мысль: если речевой тон `F0` это просто кривая во времени, что будет, если скормить туда музыкальные ноты вместо речевой интонации? Мы привязали слоги к длительностям нот, добавили немного портаменто и певческого вибрато, и робот вдруг перестал говорить: он запел в ноты, с нулём сэмплов и без всякого автотюна.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-5-tab-ru" data-lang="ru" aria-controls="audio-5-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-5-tab-en" data-lang="en" aria-controls="audio-5-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-5-panel-ru" data-lang="ru" aria-labelledby="audio-5-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="06_solo_sing_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Широка страна моя родная, много в ней лесов, полей и рек...»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-5-panel-en" data-lang="en" aria-labelledby="audio-5-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="06_solo_sing_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "And the rockets' red glare, the bombs bursting in air..."</p>
</div>
</div>
<figcaption>Короткие сольные куплеты, спетые одним голосом прямо по нотной партитуре. (RU: «Широка страна моя родная, много в ней лесов, полей и рек...» / EN: "And the rockets' red glare, the bombs bursting in air...")</figcaption>
</figure>

## Отделяем певца от пульта

Разумеется, следующей идеей стал четырёхголосый хор, и первым порывом было слепить монолитный `choir.py`, который и поёт, и сводит всё в одном скрипте. На полпути я его прибил: певец должен только петь, а не притворяться микшерным пультом. Я перенёс партии `soprano`, `alto`, `tenor` и `bass` в `sing.py`, чтобы на выходе были сухие необработанные WAV-дорожки, а сведение отдал в отдельный проект, который строю прямо сейчас: свою собственную профессиональную аудиостудию (она заслуживает отдельной статьи).

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-6-tab-ru" data-lang="ru" aria-controls="audio-6-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-6-tab-en" data-lang="en" aria-controls="audio-6-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-6-panel-ru" data-lang="ru" aria-labelledby="audio-6-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="07_dry_bass_stem_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (партия баса):</strong> «Широка страна моя родная, много в ней лесов, полей и рек...»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-6-panel-en" data-lang="en" aria-labelledby="audio-6-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="07_dry_bass_stem_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (bass stem):</strong> "And the rockets' red glare, the bombs bursting in air..."</p>
</div>
</div>
<figcaption>Сырые необработанные моно-стемы партии баса прямо из sing.py до студийного микшера. (RU: «Широка страна моя родная...» / EN: "And the rockets' red glare...")</figcaption>
</figure>

## Четырёхголосый хор на двух языках

Я разложил *The Star-Spangled Banner* на четыре голосовые партии, отрендерил четыре сухих стема и свёл их в студии как в настоящем концертном зале: сопрано и альт чуть левее и правее, тенор и бас ближе к центру, басу добавил грудного тепла, у сопрано вырезал резкий верх середины, на хоровую шину повесил склеивающую компрессию, а сверху положил 2.2-секундную реверберацию зала.

Потом я прогнал точно такой же пайплайн и точно такой же студийный микс на *«Широка страна моя родная»* на русском, и одна и та же физическая модель удержала оба языка. Вот оба гимна рядом: переключай вкладку, чтобы услышать другой язык.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-7-tab-ru" data-lang="ru" aria-controls="audio-7-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-7-tab-en" data-lang="en" aria-controls="audio-7-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-7-panel-ru" data-lang="ru" aria-labelledby="audio-7-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="09_shiroka_strana_choir.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Широка страна моя родная, много в ней лесов, полей и рек! Я другой такой страны не знаю, где так вольно дышит человек.»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-7-panel-en" data-lang="en" aria-labelledby="audio-7-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="08_star_spangled_choir.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "And the rockets' red glare, the bombs bursting in air, gave proof through the night that our flag was still there. O say does that star-spangled banner yet wave o'er the land of the free and the home of the brave."</p>
</div>
</div>
<figcaption>Четырёхголосый хор SATB, один пайплайн и один студийный микс: EN The Star-Spangled Banner, RU «Широка страна моя родная».</figcaption>
</figure>

За три дня до этого я попросил у бота Дональда Дака и получил «пиу-пиу». Оказалось, лучший способ разобраться в чёрном ящике это отказаться его арендовать и собрать каждый герц самому.

---

P.S. Помнишь ту аудиостудию, про которую я упоминал? Следующий пост будет о том, как мы её построили. Вот короткий тизер того, как она звучит, когда не сводит хор.

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="10_funk_112_teaser.ogg">Your browser does not support audio playback.</audio>
</div>
<figcaption>Тизер следующей статьи: фанк на 112 BPM прямо из аудиостудии.</figcaption>
</figure>
