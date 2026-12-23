---
title: "Как я научил робота говорить"
description: "Три дня от аркадного «пиу-пиу» из восьмидесятых до четырёхголосого хора на чистом Python, без облачных TTS и нейросетей."
---

Один из моих ИИ-ботов попытался изобразить Дональда Дака и выдал аркадный лазер из восьмидесятых. Через три дня он пел четырёхголосым хором на русском и английском. Я строю персональных компаньонов, которые не просто переписываются, а видят, запускают инструменты и отвечают вслух, и компаньон перестаёт ощущаться игрушкой в тот момент, когда его голос принадлежит тебе до последнего герца, а не арендован по API у облачного TTS. Вот дорога от первой осечки до хора.

## 1. На слабо

Всё началось с шутки в нашем Telegram-чате «Грок со Двора»: я подначил бота ответить голосом Дональда Дака. Правила дороги поставил жёсткие: чистый Python, никаких облачных TTS, никаких сэмплов и никаких нейросетей в синтезе. В ответ прилетела никакая не утка, а аркадный лазер, делающий «пиу-пиу».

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
<figcaption>Точка ноль: вместо утки вышли чистые синусоидальные писки без намёка на речь.</figcaption>
</figure>

Ладно, лёгкой прогулки не будет. Вопрос только один: что там вообще забыла синусоида и из чего на самом деле собирается человеческий голос?

## 2. Он заговорил

Я не стал лезть в учебники, а просто сказал боту: «нет, заставь его говорить по-настоящему». Так я узнал про модель «источник + фильтр», на которой держится вся человеческая речь. Голосовые связки не поют чистую синусоиду: они хлопают импульсами Розенберга, давая резкий, богатый гармониками гул. А рот и глотка работают как труба с четырьмя резонансными полостями, формантами (F1-F4), которые вырезают из этого гула нужную гласную.

```python
# Источник: импульсы Розенберга на основной частоте F0 (голый гул связок)
src = rosenberg_pulse_train(f0_hz, duration_s, sr=44100)
# Фильтр: 4 резонансных биквадратных форманты (для гласной «а»)
y = src
for freq, bw in [(730, 80), (1090, 90), (2440, 120), (3400, 160)]:
    y = biquad_resonator(y, freq, bw, sr=44100)
```

*Шесть строк дают ровно одну гласную «а», а связывая такие наборы во времени, получаем речь.*

Послушай всю механику в одном клипе за шесть секунд: сначала полсекунды голого жужжания импульсов Розенберга, потом ровно то же жужжание через четыре форманты из кода выше (гласная «а»), и сразу первая фраза. Плоская и мёртвая, как терминал 1984 года, но, чёрт возьми, он заговорил.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-1-tab-ru" data-lang="ru" aria-controls="audio-1-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-1-tab-en" data-lang="en" aria-controls="audio-1-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-1-panel-ru" data-lang="ru" aria-labelledby="audio-1-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="02_formant_flat_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> 0:00 голый импульс Розенберга -> 0:01 гласная «а» через 4 форманты -> 0:02 «Привет, я робот, я учусь говорить.»</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-1-panel-en" data-lang="en" aria-labelledby="audio-1-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="02_formant_flat_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> 0:00 bare Rosenberg buzz -> 0:01 vowel "a" through 4 formants -> 0:02 "Hello, I am a robot, I am learning to speak."</p>
</div>
</div>
<figcaption>От жужжания связок к первой речи: источник, фильтр и ровный постоянный тон терминала 1984 года.</figcaption>
</figure>

Мне показалось, что дело почти в шляпе. Ровно до первой фразы, в которой оказались нормальные согласные.

## 3. Каша вместо согласных

Стоило скормить боту скороговорку с кучей глухих и шипящих, как вместо слов полилась сплошная гласная каша. Тут открылся первый жёсткий закон акустики: гласная это форма трубы, а согласная это событие во времени. Взрывным вроде `п/т/к` нужна миллисекундная пауза смычки и резкий шумовой всплеск. Фрикативным вроде `ш/с` нужен полосовой шип. И всё это обязано плавно въезжать в следующую гласную (коартикуляция), иначе мозг мгновенно чувствует фальшь.

Послушай одну и ту же фразу на том же ровном тоне: сначала с выключенными взрывами, шипящими и коартикуляцией, потом с полным движком согласных.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-2-tab-ru" data-lang="ru" aria-controls="audio-2-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-2-tab-en" data-lang="en" aria-controls="audio-2-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-2-panel-ru" data-lang="ru" aria-labelledby="audio-2-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="03_consonants_before_after_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Кошка тихо спит на крыше, ветер шумит и стучит в окно.» (сначала без взрывов и шипящих, потом с полным движком согласных)</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-2-panel-en" data-lang="en" aria-labelledby="audio-2-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="03_consonants_before_after_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Keep the sparks ticking past six sharp steps." (first stripped of bursts and fricatives, then full consonant engine)</p>
</div>
</div>
<figcaption>До и после на одном и том же ровном тоне: гласная каша против чётких смычек, взрывов, шипящих и коартикуляции.</figcaption>
</figure>

Слова наконец прорезались, и я решил, что второй язык прикрутится за полчаса. Ошибся.

## 4. Два языка и зеркало спектрограммы

Мы с самого начала хотели, чтобы робот говорил и по-русски, и по-английски, и тут прилетела реальность: русские фонемы это не английские фонемы. Прогони английскую фразу через русскую таблицу звуков (или русскую через английскую) на том же самом движке, и речь мгновенно разваливается в чужой акцент и грязь.

Все сорок с лишним английских фонем пришлось собирать с нуля. Первую пару часов мы крутили их на слух в наушниках, и ухо сдавалось раньше, чем физика: через час уже не понимаешь, почему английская `K` звучит как плевок. Это стал главный поворот всей дороги. Мы бросили угадайку и построили измерительный цикл: гоняли синтезатор на тестовых парах взрывных (`car/par`, `core/pore`, `crunch/prunch`, `creep/preep`), клали нашу спектрограмму рядом с эталоном XTTS-v2 и крутили физику (опорные всплески `K/P` и полосу придыхания на 3.5 кГц), пока рисунки не начали совпадать. Важная оговорка: нейросеть XTTS-v2 здесь выступает строго как линейка, ни одного сэмпла из неё в наш синтезатор не попадает.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-3-tab-ru" data-lang="ru" aria-controls="audio-3-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-3-tab-en" data-lang="en" aria-controls="audio-3-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-3-panel-ru" data-lang="ru" aria-labelledby="audio-3-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="05_phonemes_before_after_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Привет, как дела? Это мой новый голос!» (один и тот же движок: сначала через английскую таблицу фонем, потом через откалиброванный русский)</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-3-panel-en" data-lang="en" aria-labelledby="audio-3-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="05_phonemes_before_after_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Keep a calm cup of coffee, pack the crisp cape." (same engine: first through Russian phonemes, then calibrated English phonemes)</p>
</div>
</div>
<figcaption>Честный A/B на одном движке и одной интонации: меняется только таблица фонем (чужая против откалиброванной родной).</figcaption>
</figure>

![Эталон XTTS-v2 против нашего формантного синтезатора v3 на тестовых парах K/P](kp8_ref_vs_v3.png "Хватит гадать на слух: эталон XTTS-v2 (сверху) против нашего формантного синтезатора на чистом Python (снизу) на тестовых парах car/par, core/pore, crunch/prunch, creep/preep.")

Ухо врёт, спектрограмма нет. Оба языка теперь выговаривали согласные чисто, но оставалась новая проблема: робот всё ещё звучал как лифт, объявляющий третий этаж.

## 5. Лифт объявляет третий этаж

Тут я открыл просодию. Оказалось, живая речь держится не только на звуках, но и на отдельной дорожке высоты основного тона (`F0`), спаде интонации к концу фразы, логических ударениях и микропаузах. Мы прикрутили простую разметку интонации, и робот перестал зачитывать текст по слогам: у него появился характер. Послушай одну и ту же фразу сначала на мёртво-ровном тоне, а потом с живой кривой `F0`.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-4-tab-ru" data-lang="ru" aria-controls="audio-4-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-4-tab-en" data-lang="en" aria-controls="audio-4-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-4-panel-ru" data-lang="ru" aria-labelledby="audio-4-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="04_prosody_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Ну вот, теперь он не просто читает текст, а говорит как живой!» (сначала ровный монотонный лифт, потом живая просодия)</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-4-panel-en" data-lang="en" aria-labelledby="audio-4-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="04_prosody_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Well now, it is not just reading text anymore, it actually has attitude!" (first deadpan monotone, then expressive prosody)</p>
</div>
</div>
<figcaption>До и после на тех же фонемах: мёртво-ровный тон против кривой F0, ударений, фразировки и микропауз.</figcaption>
</figure>

И вот в этот момент меня ударила до смешного очевидная мысль.

## 6. Вместо интонации ноты

Если речевая интонация `F0` это просто отдельная кривая высоты тона во времени, что будет, если подсунуть ей вместо речевой мелодики настоящую нотную партитуру? Мы привязали слоги к длительностям нот, добавили плавное портаменто на переходах и певческое вибрато, и робот вдруг перестал говорить: он запел чисто в ноты, без единого сэмпла и без Auto-Tune.

Чтобы почувствовать этот скачок ушами, послушай одну и ту же строчку на одном и том же баритоновом движке: сначала он её просто произносит, а через секунду поёт (мелодия сопрано, опущенная в баритоновый регистр).

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-5-tab-ru" data-lang="ru" aria-controls="audio-5-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-5-tab-en" data-lang="en" aria-controls="audio-5-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-5-panel-ru" data-lang="ru" aria-labelledby="audio-5-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="06_solo_sing_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Широка страна моя родная, много в ней лесов, полей и рек.» (сначала сказано вслух, потом спето тем же движком)</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-5-panel-en" data-lang="en" aria-labelledby="audio-5-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="06_solo_sing_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "And the rockets' red glare, the bombs bursting in air." (spoken first, then sung by the same engine)</p>
</div>
</div>
<figcaption>Одна строка и один движок: речь против пения по нотной партитуре (сухой сольный баритон).</figcaption>
</figure>

Один поющий робот это весело. Но раз один держит ноту, почему не посадить рядом ещё троих?

## 7. Певец не микшерный пульт

Первым порывом было слепить монолитный `choir.py`, который и поёт все четыре партии, и сводит их в одном скрипте. На полпути я его прибил. Когда складываешь четыре сухих синтезированных голоса просто в центр без панорамы, эквализации и пространства, получаются не хористы, а четыре робота, запертых в одном шкафу. Послушай сам: сначала идёт сухой моно-стем баса напрямую из `sing.py`, а сразу после паузы все четыре сухих голоса, сложенные в кучу без сведения.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-6-tab-ru" data-lang="ru" aria-controls="audio-6-panel-ru" aria-selected="true" tabindex="0">RU</button><button type="button" role="tab" class="audio-tab" id="audio-6-tab-en" data-lang="en" aria-controls="audio-6-panel-en" aria-selected="false" tabindex="-1">EN</button></div></div>
<div class="audio-panel is-active" role="tabpanel" id="audio-6-panel-ru" data-lang="ru" aria-labelledby="audio-6-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="07_dry_bass_stem_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> 0:00 сухой моно-стем баса («Много в ней лесов, полей и рек...») -> 0:06 все 4 сухих голоса SATB в моно-центре без сведения</p>
</div>
<div class="audio-panel" role="tabpanel" id="audio-6-panel-en" data-lang="en" aria-labelledby="audio-6-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="07_dry_bass_stem_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> 0:00 dry mono bass stem ("And the rockets' red glare...") -> 0:06 all 4 dry SATB stems summed raw in mono center</p>
</div>
</div>
<figcaption>До сведения: сухой сольный бас из sing.py против сырой суммы всех четырёх сухих стемов в одном моно-центре.</figcaption>
</figure>

Архитектурный вывод оказался простым: певец должен только петь, а не притворяться микшерным пультом. Я перенёс партии `soprano`, `alto`, `tenor` и `bass` в `sing.py`, чтобы на выходе были честные сухие WAV-стемы, а сведение отдал отдельному проекту, который строю прямо сейчас: собственной аудиостудии (она точно заслуживает отдельного поста).

## 8. Четырёхголосый хор на двух языках

Дальше всё сошлось в одну точку. Я разложил вторую половину первого куплета *The Star-Spangled Banner* на четыре хоровых голоса, отрендерил четыре сухих стема и свёл их в студии как настоящий концертный зал: сопрано и альт чуть левее и правее, тенор и бас ближе к центру, басу добавил грудного тепла, у сопрано прибрал резкий верх, на хоровую шину повесил склеивающую компрессию и 2.2-секундную реверберацию зала.

Потом я прогнал ровно тот же пайплайн и ровно тот же студийный микс на русской *«Широка страна моя родная»*, и одна и та же физическая модель удержала оба языка. Послушай разницу после «четырёх роботов в шкафу» из прошлого блока и переключи вкладку, чтобы сравнить языки.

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
<figcaption>Четырёхголосый хор SATB, один пайплайн и один студийный микс: RU «Широка страна моя родная», EN The Star-Spangled Banner (вторая половина первого куплета).</figcaption>
</figure>

Утку Дональда Дака я так и не получил. За три дня вместо неё вырос синтезатор, который говорит и поёт хором на двух языках. Оказалось, лучший способ разобраться в чёрном ящике это отказаться его арендовать и собрать каждый герц самому.

---

P.S. Помнишь тот самый микшерный пульт и аудиостудию из седьмого блока? Следующий пост будет о том, как мы её построили. Вот короткий тизер того, как она звучит, когда не сводит хор.

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="10_funk_112_teaser.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
</div>
<figcaption>Тизер следующей статьи: фанк на 112 BPM прямо из аудиостудии.</figcaption>
</figure>
