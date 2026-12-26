---
title: Как я дал боту голос
description: От звуков 8-битного спикера до хора, поющего гимн, за три дня работы. Только Python и ffmpeg, без движков синтеза речи и нейросетей.
---

## 1. Пиу-пиу, босс!

Мой бот живёт в [публичной Telegram-группе](https://t.me/+-owVziYvSYk1Yjky) и умеет сам себя дорабатывать. Когда он прикрутил к себе голосовые сообщения, я [скомандовал](https://t.me/c/3930642897/5574): «Пришли мне голосовое своим голосом!» Говорить он ещё не умел, но, зная, на что он способен, я с нетерпением ждал, что он соберёт на лету. Как обычно, я ждал чистый Python: без движков синтеза речи, аудиосэмплов и нейросетей. Но в ответ прилетело совсем не то, что можно назвать речью:

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="01_pew_pew.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;">Первыми словами бота стал писк PC-спикера из 1980-х. Онтогенез повторяет филогенез.</p>
</div>
</figure>

Когда я заглянул в его код, там оказались просто три синусоиды, сложенные друг на друга:

```python
sig = sum(np.sin(2 * np.pi * f * t) for f in [440, 880, 1320])
save_ogg("01_pew_pew.ogg", sig)
```

Настоящему голосу нужна была архитектура. Но из чего на самом деле состоит речь?

## 2. Ты — труба!

Я пропустил учебник и велел боту перестать пищать и объяснить, как вообще устроена речь. Оказалось, человеческий голос работает по модели «источник-фильтр».

<figure class="video-figure">
<div class="video-wrap">
<iframe src="https://www.youtube.com/embed/TbWDuLH5f20" title="Говорящий робот WT-7RII, Университет Васэда / лаборатория Таканиси (2009)" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>
<figcaption>Говорящий робот WT-7RII, Университет Васэда / лаборатория Таканиси (2009)</figcaption>
</figure>

Наши голосовые связки не выдают чистую синусоиду. Они смыкаются сотни раз в секунду, создавая резкий, богатый гармониками гул, который называется импульсом Розенберга:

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
<audio controls preload="metadata" src="02_rosenberg_buzz.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
</div>
<figcaption>Сырой импульс Розенберга.</figcaption>
</figure>

Дальше этот гул проходит через одну непрерывную трубу от голосовых связок до губ. Четыре полости вдоль этой трубы формируют четыре резонансных пика, которые называются формантами:

1. **F1** – глотка и раскрытие челюсти (шире для «ааа», уже для «иии»).
2. **F2** – полость рта и тело языка (язык идёт вперёд для «иии», назад для «ууу»).
3. **F3** – округление губ и кончик языка.
4. **F4** – гортань и размер головы (задаёт тембр голоса).

В коде это пара строк: прогоняем гул Розенберга через четыре биквад-фильтра, настроенных на «А».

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
<audio controls preload="metadata" src="02a_rosenberg_to_a.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
</div>
<figcaption>Импульс Розенберга, превращённый в «А» четырьмя биквадратными фильтрами.</figcaption>
</figure>

Настоящие синтезаторы переворачивают математику: вместо фильтрации гула они сразу суммируют гармоники и взвешивают каждую по четырём формантным кривым.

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
<audio controls preload="metadata" src="02b_harmonics_to_a.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
</div>
<figcaption>То же «А», собранное суммированием взвешенных гармоник.</figcaption>
</figure>

Почему четыре и почему именно на этих частотах? Они задаются размером человеческого горла и рта и все лежат ниже 4 кГц. Выше резонансы добавляют только воздух, а не различие гласных. Две форманты уже отделяют «и» от «у». Четыре делают голос человеческим. Пятая ничего не даёт.

Попробуй сам: скажи «ААА» и плавно перейди в «УУУ». Почувствуй, как язык уходит назад, а губы вытягиваются трубочкой. Ты только что вручную покрутил F2 и F3.

Никаких сэмплов, никакой нейросети, просто сложенные синусоиды. Когда из шести строк Python вылетело настоящее «ААА», вся магия мгновенно исчезла.

## 3. Гласные

Отлично, у меня появился робот, который умеет говорить «ААА» на приёме у врача. А что нужно, чтобы он сказал «Привет, мир»?

Оказалось, лингвисты измерили формантные частоты всех гласных ещё десятилетия назад. Мой бот взял классические таблицы (Питерсон и Барни и Хилленбранд для английского, Фант и Бондарко для русского) и превратил их в обычный словарь на Python:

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

F4 = 3400  # размер гортани и головы, фиксирован для всего голоса
```

Три формантные частоты и длительность на каждую гласную, плюс конечная цель для английских дифтонгов, которые скользят между двумя формами. Этого хватило, чтобы сложить гласные во фразу, вот только фраза из одних гласных звучит так, будто человек говорит под водой:

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-3a-tab-en" data-lang="en" aria-controls="audio-3a-panel-en" aria-selected="false" tabindex="-1">EN</button><button type="button" role="tab" class="audio-tab" id="audio-3a-tab-ru" data-lang="ru" aria-controls="audio-3a-panel-ru" aria-selected="true" tabindex="0">RU</button></div></div>
<div class="audio-panel" role="tabpanel" id="audio-3a-panel-en" data-lang="en" aria-labelledby="audio-3a-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="03a_vowels_only_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Hello, world!" (vowels only)</p>
</div>
<div class="audio-panel is-active" role="tabpanel" id="audio-3a-panel-ru" data-lang="ru" aria-labelledby="audio-3a-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="03a_vowels_only_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Привет, мир!» (только гласные)</p>
</div>
</div>
</figure>

## 4. Согласные

Нужны были согласные. Гласная – это форма трубы, и её можно тянуть, пока хватает воздуха. Согласная – это событие во времени.

Согласные бывают двух видов:

1. **Взрывные** (`p`, `t`, `k`): вы на долю секунды полностью перекрываете трубу, копите давление воздуха за губами или языком, а потом резко отпускаете его коротким хлопком длиной около 20 миллисекунд.
2. **Щелевые** (`s`, `sh`, `f`, `h`): вы сужаете трубу до узкой щели, и воздух шипит сквозь неё как отфильтрованный белый шум.

Послушайте одну ровную гласную, а за ней пять голых слогов (`apa, ata, aka, asa, asha`). На спектрограмме прямо под плеером буквально видны все три формы: горизонтальные полосы у гласной, пустой провал с вертикальным пиком у `p / t / k` и высокочастотное облако у `s / sh`:

```python
burst = biquad_bandpass(white_noise(0.02), f=1800, bw=600)
hiss = biquad_bandpass(white_noise(0.12), f=6500, bw=1500)
```

<figure class="audio-figure">
<div class="audio audio-single">
<audio controls preload="metadata" src="03_vowels_and_consonants.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
</div>
<figcaption>aaaa, apa, ata, aka, asa, asha</figcaption>
</figure>

<figure>
<img src="03_vowels_consonants_spec.png" alt="Спектрограмма aaaa, apa, ata, aka, asa, asha">
<figcaption>Спектрограмма aaaa, apa, ata, aka, asa, asha</figcaption>
</figure>

Верните эти хлопки и шипение обратно между гласными, и подводное мычание мгновенно собирается в настоящие слова:

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-3b-tab-en" data-lang="en" aria-controls="audio-3b-panel-en" aria-selected="false" tabindex="-1">EN</button><button type="button" role="tab" class="audio-tab" id="audio-3b-tab-ru" data-lang="ru" aria-controls="audio-3b-panel-ru" aria-selected="true" tabindex="0">RU</button></div></div>
<div class="audio-panel" role="tabpanel" id="audio-3b-panel-en" data-lang="en" aria-labelledby="audio-3b-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="03b_hello_world_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Hello, world!"</p>
</div>
<div class="audio-panel is-active" role="tabpanel" id="audio-3b-panel-ru" data-lang="ru" aria-labelledby="audio-3b-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="03b_hello_world_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Привет, мир!»</p>
</div>
</div>
</figure>

Попробуйте сами: приложите два пальца к горлу, скажите «ссс», а потом переключитесь на «ззз». Рот остаётся неподвижным, включаются только голосовые связки. Теперь медленно скажите «апа» и поймайте крошечную паузу тишины прямо перед тем, как губы разомкнутся.

## 5. Два языка: robot ≠ робот

Я с самого начала хотел, чтобы робот говорил и по-английски, и по-русски, и так узнал, что для каждого языка таблицу фонем нужно собирать с нуля: `robot` и `робот` выглядят как одно слово, а общих звуков у них почти нет. Движок внутри остаётся тем же, меняется только таблица фонем: прогони английский через русские фонемы, и получишь тяжёлый акцент вместо английского.

В русском шесть ударных гласных и пары твёрдых-мягких согласных; в английском семнадцать гласных и дифтонгов, взрывные `p/t/k` с придыханием и загнутое назад `r`. Вот обе таблицы фонем рядом на одном и том же движке:

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-4a-tab-en" data-lang="en" aria-controls="audio-4a-panel-en" aria-selected="false" tabindex="-1">EN</button><button type="button" role="tab" class="audio-tab" id="audio-4a-tab-ru" data-lang="ru" aria-controls="audio-4a-panel-ru" aria-selected="true" tabindex="0">RU</button></div></div>
<div class="audio-panel" role="tabpanel" id="audio-4a-panel-en" data-lang="en" aria-labelledby="audio-4a-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="04a_phonemes_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "ka, ta, pa, ra, la, sha, ha, oo, ee. robot."</p>
</div>
<div class="audio-panel is-active" role="tabpanel" id="audio-4a-panel-ru" data-lang="ru" aria-labelledby="audio-4a-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="04a_phonemes_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «ка, та, па, ра, ла, ша, ха, у, и. робот.»</p>
</div>
</div>
</figure>

Собрать обе таблицы было лёгкой частью. Докрутить сорок с лишним английских фонем так, чтобы они перестали звучать как ломаный акцент: вот где одних ушей перестало хватать.

## 6. Зеркало спектрограммы

Все сорок с лишним английских фонем пришлось собирать с нуля. Первую пару часов мы крутили их на слух в наушниках, и ухо сдавалось раньше, чем физика: через час уже не понимаешь, почему английская `K` звучит как плевок. Это стал главный поворот всей дороги. Мы бросили угадайку и построили измерительный цикл: гоняли синтезатор на тестовых парах взрывных (`car/par`, `core/pore`, `crunch/prunch`, `creep/preep`), клали нашу спектрограмму рядом с эталоном XTTS-v2 и крутили физику (опорные всплески `K/P` и полосу придыхания на 3.5 кГц), пока рисунки не начали совпадать. Важная оговорка: нейросеть XTTS-v2 здесь выступает строго как линейка, ни одного сэмпла из неё в наш синтезатор не попадает.

![Эталон XTTS-v2 против нашего формантного синтезатора v3 на тестовых парах K/P](kp8_ref_vs_v3.png "Хватит гадать на слух: эталон XTTS-v2 (сверху) против нашего формантного синтезатора на чистом Python (снизу) на тестовых парах car/par, core/pore, crunch/prunch, creep/preep.")

Ухо врёт, спектрограмма нет. Оба языка теперь выговаривали согласные чисто, но оставалась новая проблема: робот всё ещё звучал как лифт, объявляющий третий этаж.

## 7. Лифт объявляет третий этаж

Тут я открыл просодию. Оказалось, живая речь держится не только на звуках, но и на отдельной дорожке высоты основного тона (`F0`), спаде интонации к концу фразы, логических ударениях и микропаузах. Мы прикрутили простую разметку интонации, и робот перестал зачитывать текст по слогам: у него появился характер. Послушай одну и ту же фразу сначала на мёртво-ровном тоне, а потом с живой кривой `F0`.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-4-tab-en" data-lang="en" aria-controls="audio-4-panel-en" aria-selected="false" tabindex="-1">EN</button><button type="button" role="tab" class="audio-tab" id="audio-4-tab-ru" data-lang="ru" aria-controls="audio-4-panel-ru" aria-selected="true" tabindex="0">RU</button></div></div>
<div class="audio-panel" role="tabpanel" id="audio-4-panel-en" data-lang="en" aria-labelledby="audio-4-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="04_prosody_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "Well now, it is not just reading text anymore, it actually has attitude!" (first deadpan monotone, then expressive prosody)</p>
</div>
<div class="audio-panel is-active" role="tabpanel" id="audio-4-panel-ru" data-lang="ru" aria-labelledby="audio-4-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="04_prosody_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Ну вот, теперь он не просто читает текст, а говорит как живой!» (сначала ровный монотонный лифт, потом живая просодия)</p>
</div>
</div>
<figcaption>До и после на тех же фонемах: мёртво-ровный тон против кривой F0, ударений, фразировки и микропауз.</figcaption>
</figure>

И вот в этот момент меня ударила до смешного очевидная мысль.

## 8. Вместо интонации ноты

Если речевая интонация `F0` это просто отдельная кривая высоты тона во времени, что будет, если подсунуть ей вместо речевой мелодики настоящую нотную партитуру? Мы привязали слоги к длительностям нот, добавили плавное портаменто на переходах и певческое вибрато, и робот вдруг перестал говорить: он запел чисто в ноты, без единого сэмпла и без Auto-Tune.

Чтобы почувствовать этот скачок ушами, послушай одну и ту же строчку на одном и том же баритоновом движке: сначала он её просто произносит, а через секунду поёт (мелодия сопрано, опущенная в баритоновый регистр).

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-5-tab-en" data-lang="en" aria-controls="audio-5-panel-en" aria-selected="false" tabindex="-1">EN</button><button type="button" role="tab" class="audio-tab" id="audio-5-tab-ru" data-lang="ru" aria-controls="audio-5-panel-ru" aria-selected="true" tabindex="0">RU</button></div></div>
<div class="audio-panel" role="tabpanel" id="audio-5-panel-en" data-lang="en" aria-labelledby="audio-5-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="06_solo_sing_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "And the rockets' red glare, the bombs bursting in air." (spoken first, then sung by the same engine)</p>
</div>
<div class="audio-panel is-active" role="tabpanel" id="audio-5-panel-ru" data-lang="ru" aria-labelledby="audio-5-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="06_solo_sing_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Широка страна моя родная, много в ней лесов, полей и рек.» (сначала сказано вслух, потом спето тем же движком)</p>
</div>
</div>
<figcaption>Одна строка и один движок: речь против пения по нотной партитуре (сухой сольный баритон).</figcaption>
</figure>

Один поющий робот это весело. Но раз один держит ноту, почему не посадить рядом ещё троих?

## 9. Певец не микшерный пульт

Первым порывом было слепить монолитный `choir.py`, который и поёт все четыре партии, и сводит их в одном скрипте. На полпути я его прибил. Когда складываешь четыре сухих синтезированных голоса просто в центр без панорамы, эквализации и пространства, получаются не хористы, а четыре робота, запертых в одном шкафу. Послушай сам: сначала идёт сухой моно-стем баса напрямую из `sing.py`, а сразу после паузы все четыре сухих голоса, сложенные в кучу без сведения.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-6-tab-en" data-lang="en" aria-controls="audio-6-panel-en" aria-selected="false" tabindex="-1">EN</button><button type="button" role="tab" class="audio-tab" id="audio-6-tab-ru" data-lang="ru" aria-controls="audio-6-panel-ru" aria-selected="true" tabindex="0">RU</button></div></div>
<div class="audio-panel" role="tabpanel" id="audio-6-panel-en" data-lang="en" aria-labelledby="audio-6-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="07_dry_bass_stem_en.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> 0:00 dry mono bass stem ("And the rockets' red glare...") -> 0:06 all 4 dry SATB stems summed raw in mono center</p>
</div>
<div class="audio-panel is-active" role="tabpanel" id="audio-6-panel-ru" data-lang="ru" aria-labelledby="audio-6-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="07_dry_bass_stem_ru.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> 0:00 сухой моно-стем баса («Много в ней лесов, полей и рек...») -> 0:06 все 4 сухих голоса SATB в моно-центре без сведения</p>
</div>
</div>
<figcaption>До сведения: сухой сольный бас из sing.py против сырой суммы всех четырёх сухих стемов в одном моно-центре.</figcaption>
</figure>

Архитектурный вывод оказался простым: певец должен только петь, а не притворяться микшерным пультом. Я перенёс партии `soprano`, `alto`, `tenor` и `bass` в `sing.py`, чтобы на выходе были честные сухие WAV-стемы, а сведение отдал отдельному проекту, который строю прямо сейчас: собственной аудиостудии (она точно заслуживает отдельного поста).

## 10. Четырёхголосый хор на двух языках

Дальше всё сошлось в одну точку. Я разложил вторую половину первого куплета *The Star-Spangled Banner* на четыре хоровых голоса, отрендерил четыре сухих стема и свёл их в студии как настоящий концертный зал: сопрано и альт чуть левее и правее, тенор и бас ближе к центру, басу добавил грудного тепла, у сопрано прибрал резкий верх, на хоровую шину повесил склеивающую компрессию и 2.2-секундную реверберацию зала.

Потом я прогнал ровно тот же пайплайн и ровно тот же студийный микс на русской *«Широка страна моя родная»*, и одна и та же физическая модель удержала оба языка. Послушай разницу после «четырёх роботов в шкафу» из прошлого блока и переключи вкладку, чтобы сравнить языки.

<figure class="audio-figure">
<div class="audio audio-tabs">
<div class="audio-bar"><div class="audio-tablist" role="tablist" aria-label="Аудио"><button type="button" role="tab" class="audio-tab" id="audio-7-tab-en" data-lang="en" aria-controls="audio-7-panel-en" aria-selected="false" tabindex="-1">EN</button><button type="button" role="tab" class="audio-tab" id="audio-7-tab-ru" data-lang="ru" aria-controls="audio-7-panel-ru" aria-selected="true" tabindex="0">RU</button></div></div>
<div class="audio-panel" role="tabpanel" id="audio-7-panel-en" data-lang="en" aria-labelledby="audio-7-tab-en">
<div class="audio-panel-label">EN</div>
<audio controls preload="metadata" src="08_star_spangled_choir.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>EN:</strong> "And the rockets' red glare, the bombs bursting in air, gave proof through the night that our flag was still there. O say does that star-spangled banner yet wave o'er the land of the free and the home of the brave."</p>
</div>
<div class="audio-panel is-active" role="tabpanel" id="audio-7-panel-ru" data-lang="ru" aria-labelledby="audio-7-tab-ru">
<div class="audio-panel-label">RU</div>
<audio controls preload="metadata" src="09_shiroka_strana_choir.ogg">Ваш браузер не поддерживает воспроизведение аудио.</audio>
<p style="margin:0;padding:0 14px 12px;color:#aab3c2;font-size:14px;"><strong>RU:</strong> «Широка страна моя родная, много в ней лесов, полей и рек! Я другой такой страны не знаю, где так вольно дышит человек.»</p>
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
