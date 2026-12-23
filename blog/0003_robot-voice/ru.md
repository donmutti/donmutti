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
<figcaption>Первая настоящая речь формантного синтезатора: ровный постоянный тон, как у терминала 1984 года, но это уже голос. (RU: «Привет, я робот, я учусь говорить.» / EN: "Hello, I am a robot, I am learning to speak.")</figcaption>
</figure>

```python
# Источник: последовательность импульсов Розенберга на основной частоте F0
src = rosenberg_pulse_train(f0_hz, duration_s, sr=44100)
# Фильтр: каскад резонансных биквадратных формант (F1, F2, F3, F4)
y = src
for freq, bw in [(730, 80), (1090, 90), (2440, 120), (3400, 160)]:
    y = biquad_resonator(y, freq, bw, sr=44100)
```

*Весь момент «эврика» в шести строках: гул голосовых связок, который формируют четыре резонансные полости.*

## Согласные это чистый хаос

Мы с самого начала игрались и с русским, и с английским, и мне уже казалось, что дело почти в шляпе, пока я не скормил боту фразу с кучей согласных и не получил сплошную гласную кашу. Так я узнал, что гласные это лёгкая часть, а согласные это чистый физический хаос. Взрывным вроде `п/т/к` нужна микропауза смычки и резкий шумовой всплеск, фрикативным вроде `ш/с` нужен полосовой шип, и всё это обязано плавно въезжать в следующую гласную (коартикуляция), иначе мозг мгновенно чувствует фальшь. Послушай одну и ту же ровную фразу сначала с выключенными взрывами, шипящими и коартикуляцией, а потом с полным движком согласных.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-2-tab-ru" data-lang="ru" aria-controls="audio-2-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-2-tab-en" data-lang="en" aria-controls="audio-2-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-2-panel-ru" data-lang="ru" aria-labelledby="audio-2-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="03_consonants_before_after_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (без физики согласных -> полный движок согласных, оба на ровном тоне):</strong> «Кошка тихо спит на крыше, ветер шумит и стучит в окно.»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-2-panel-en" data-lang="en" aria-labelledby="audio-2-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="03_consonants_before_after_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (no consonant physics -> full consonant engine, both flat pitch):</strong> "Keep the sparks ticking past six sharp steps."</p>
</div>
</div>
<figcaption>До и после на одном и том же ровном тоне: гласная каша без взрывов и шипящих против чётких взрывных, фрикативных и коартикуляции. (RU: «Кошка тихо спит на крыше, ветер шумит и стучит в окно.» / EN: "Keep the sparks ticking past six sharp steps.")</figcaption>
</figure>

## Даём голосу характер

Окей, слова он теперь выговаривал чётко, но всё равно звучал как лифт, объявляющий третий этаж. Тут я и узнал про просодию: кривую основного тона (`F0`), спад интонации к концу фразы, ударения, микропаузы и лёгкое вибрато. Мы прикрутили простую разметку для ударений и интонационных акцентов, и робот вдруг перестал просто зачитывать текст: у него появился характер. Послушай одну и ту же фразу сначала на мёртво-ровном тоне, а потом с живой просодией.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-3-tab-ru" data-lang="ru" aria-controls="audio-3-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-3-tab-en" data-lang="en" aria-controls="audio-3-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-3-panel-ru" data-lang="ru" aria-labelledby="audio-3-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="04_prosody_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (ровный лифт -> живая просодия):</strong> «Ну вот, теперь он не просто читает текст, а говорит как живой!»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-3-panel-en" data-lang="en" aria-labelledby="audio-3-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="04_prosody_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (flat elevator -> live prosody):</strong> "Well now, it is not just reading text anymore, it actually has attitude!"</p>
</div>
</div>
<figcaption>До и после: ровный монотонный лифт против живой интонации, ударений, фразировки и микропауз. (RU: «Ну вот, теперь он не просто читает текст, а говорит как живой!» / EN: "Well now, it is not just reading text anymore, it actually has attitude!")</figcaption>
</figure>

## Два языка, две таблицы фонем и цикл со спектрограммой

Мы с самого начала крутили и русский, и английский, и вот тут прилетела реальность: русские фонемы это не английские фонемы. Прогони английский текст через русские фонемы (или русский через английские), и голос мгновенно разваливается. Все сорок с лишним английских фонем пришлось собирать с нуля, а настраивать десятки звуков на слух оказалось безнадёжно. Именно это заставило нас бросить угадайку и построить нормальный измерительный цикл: рендерим фразу, кладём её спектрограмму рядом с эталоном XTTS-v2 и крутим физику (например, опорные всплески английских `K/P` и полосу придыхания на 3.5 кГц), пока рисунки не начнут совпадать.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-4-tab-ru" data-lang="ru" aria-controls="audio-4-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-4-tab-en" data-lang="en" aria-controls="audio-4-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-4-panel-ru" data-lang="ru" aria-labelledby="audio-4-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="05_phonemes_before_after_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (английские фонемы -> откалиброванные русские фонемы):</strong> «Привет, как дела? Это мой новый голос!»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-4-panel-en" data-lang="en" aria-labelledby="audio-4-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="05_phonemes_before_after_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (Russian phonemes -> calibrated English phonemes):</strong> "Keep a calm cup of coffee, pack the crisp cape."</p>
</div>
</div>
<figcaption>Чужая таблица фонем против откалиброванных родных фонем: RU через английские фонемы против настроенного русского; EN через русские фонемы против откалиброванного английского v3. (RU: «Привет, как дела? Это мой новый голос!» / EN: "Keep a calm cup of coffee, pack the crisp cape.")</figcaption>
</figure>

![Эталон XTTS-v2 против нашего формантного синтезатора v3 на английских взрывных K/P](kp8_ref_vs_v3.png "Хватит гадать на слух: эталон XTTS-v2 (сверху) против нашего формантного синтезатора v3 на чистом Python (снизу) на английских взрывных K/P.")

## Пение по нотам

А потом меня ударила до смешного очевидная мысль: если интонация речи `F0` это просто кривая высоты тона во времени, что будет, если скормить ей музыкальные ноты вместо речевой мелодики? Мы привязали слоги к длительностям нот, добавили лёгкое портаменто и певческое вибрато, и робот вдруг перестал говорить: он запел чисто в ноты, без единого сэмпла и без Auto-Tune.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-5-tab-ru" data-lang="ru" aria-controls="audio-5-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-5-tab-en" data-lang="en" aria-controls="audio-5-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-5-panel-ru" data-lang="ru" aria-labelledby="audio-5-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="06_solo_sing_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (соло баритон):</strong> «Широка страна моя родная, много в ней лесов, полей и рек...»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-5-panel-en" data-lang="en" aria-labelledby="audio-5-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="06_solo_sing_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (solo baritone):</strong> "And the rockets' red glare, the bombs bursting in air..."</p>
</div>
</div>
<figcaption>Короткие сольные фрагменты: один сухой баритон поёт прямо по нотной партитуре. (RU: «Широка страна моя родная, много в ней лесов, полей и рек...» / EN: "And the rockets' red glare, the bombs bursting in air...")</figcaption>
</figure>

## Отделяем певца от микшерного пульта

Дальше сама собой напрашивалась идея четырёхголосого хора, и первым порывом было слепить монолитный `choir.py`, который и поёт, и сводит всё в одном скрипте. На полпути я его прибил: певец должен только петь, а не притворяться микшерным пультом. Поэтому я перенёс партии `soprano`, `alto`, `tenor` и `bass` в `sing.py`, чтобы на выходе были сырые сухие WAV-стемы, а сведение отдал отдельному проекту, который строю прямо сейчас: собственной профессиональной аудиостудии (она точно заслуживает отдельного поста).

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-6-tab-ru" data-lang="ru" aria-controls="audio-6-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-6-tab-en" data-lang="en" aria-controls="audio-6-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-6-panel-ru" data-lang="ru" aria-labelledby="audio-6-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="07_dry_bass_stem_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU (сухая партия баса):</strong> «Много в ней лесов, полей и рек! Я другой такой страны не знаю...»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-6-panel-en" data-lang="en" aria-labelledby="audio-6-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="07_dry_bass_stem_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN (dry bass stem):</strong> "And the rockets' red glare, the bombs bursting in air..."</p>
</div>
</div>
<figcaption>Сырые необработанные моно-стемы баса напрямую из sing.py до попадания в студийный микшер. (RU: «Много в ней лесов, полей и рек! Я другой такой страны не знаю...» / EN: "And the rockets' red glare...")</figcaption>
</figure>

## Четырёхголосый хор на двух языках

Я разложил *The Star-Spangled Banner* на четыре хоровых голоса, отрендерил четыре сухих стема и свёл их в студии как настоящий концертный зал: сопрано и альт чуть левее и правее, тенор и бас ближе к центру, басу добавил грудного тепла, у сопрано прибрал резкий верх, на хоровую шину повесил склеивающую компрессию и 2.2-секундную реверберацию зала.

Потом я прогнал ровно тот же пайплайн и ровно тот же студийный микс на русской *«Широка страна моя родная»*, и одна и та же физическая модель удержала оба языка. Вот оба гимна рядом: переключи вкладку, чтобы послушать второй язык.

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
<figcaption>Четырёхголосый хор SATB, один пайплайн и один студийный микс: RU «Широка страна моя родная», EN The Star-Spangled Banner.</figcaption>
</figure>

За три дня до этого я попросил у бота Дональда Дака и получил «пиу-пиу». Оказалось, лучший способ разобраться в чёрном ящике это отказаться его арендовать и собрать каждый герц самому.

---

P.S. Помнишь ту аудиостудию, про которую я упоминал? Следующий пост будет о том, как мы её построили. Вот короткий тизер того, как она звучит, когда не сводит хор.

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="10_funk_112_teaser.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
</div>
<figcaption>Тизер следующей статьи: фанк на 112 BPM прямо из аудиостудии.</figcaption>
</figure>
