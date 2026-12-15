# Мозг Титанчика для Cosmic Cannon

Нейросеть для Титанчика — маленького титана-помощника из мода **Cosmic Cannon** (Minecraft Java 26.3 и 26.4, Fabric).
Это отдельное дополнение: без него мод работает, Титанчик просто спит.

Сейчас здесь **мозг 2.0.0** (15.12.2026) — новый и втрое больше: открытая модель Qwen3-1.7B вместо Qwen3-0.6B.
Он знает весь справочник мода, секретные вещи тоже (пасхалки, шутки про смерть, станцию с азбукой Морзе), три
последних обновления, понимает смайлики из скобочек и двоеточий и большие просьбы («хочу построить базу», «как выжить
в радиации», «с чего начать»). Код мода он не показывает никогда. Нужен мод **Cosmic Cannon 2.15.2 или новее**.

## Скачать (входить в GitHub не нужно)

GitHub не принимает в репозиторий файлы больше 100 МБ, поэтому мозг (1,28 ГБ) лежит здесь 16 кусками
`cosmic-cannon-titanchik-brain-2.0.0.jar.p01` … `.p16`.

1. Зелёная кнопка **Code** → **Download ZIP**. Скачается `titan-brain-main.zip` (около 1,3 ГБ);
   на Mac он сам распакуется в папку `titan-brain-main` в «Загрузках» (если нет — дважды нажми на zip).
   Если в «Загрузках» уже есть старая папка `titan-brain-main`, сначала удали её.
   Если zip не скачивается целиком, можно скачать каждый кусок отдельно (открой файл → кнопка «Download raw file»)
   и сложить все куски в одну папку.
2. Открой «Терминал» (Программы → Утилиты → Терминал), вставь одну строку и нажми Enter:

   ```
   cd ~/Downloads/titan-brain-main && cat cosmic-cannon-titanchik-brain-2.0.0.jar.p?? > cosmic-cannon-titanchik-brain-2.0.0.jar && shasum -a 256 cosmic-cannon-titanchik-brain-2.0.0.jar
   ```

3. Код в ответ должен быть точно таким:
   `b62bf78ddecc1d4d17f9b38ed204c822c9dad070e4170d661d424fe72a8738b3`
   Другой — значит, что-то скачалось не до конца: скачай ещё раз.

## Как поставить
1. Сначала обнови мод до **2.15.2** (или новее): мозгу 2.0 нужен новый движок мода.
2. В лаунчере Millida: сборка → «Моды» → **удали старый мозг** (`cosmic-cannon-titanchik-brain-1.2.1.jar` или
   старше) — два мозга вместе игра не загрузит (у них одно имя мода).
3. «Файл» → выбери собранный `cosmic-cannon-titanchik-brain-2.0.0.jar` → «Играть».
4. Титанчик — клавиша U или предмет «Карманный Титанчик».

Работает прямо на компьютере, без интернета. Серверу не нужен.

## Память и скорость
- Мозгу 2.0 нужно около 1 ГБ памяти вне Java-кучи (для скорости он распаковывает часть себя). Эта память берётся из
  того же лимита, что и память игры: если в лаунчере у игры 2 ГБ, лучше поставить 4 ГБ. Если памяти мало, мозг 2.0 не
  ломается, а просто отвечает медленнее; если совсем не хватит, окно Титанчика скажет «Не хватило памяти».
- Он отвечает примерно в 2,6 раза медленнее мозга 1.2.1 (сеть почти втрое больше). Ответы пишутся по словам, видно, как
  он думает. Быстрее — с аргументом Java `--add-modules=jdk.incubator.vector` (не обязательно).
- Для слабого компьютера есть **лёгкий мозг 1.2.1** (500 МБ): [zip с мозгом 1.2.1](https://github.com/danmark-gd/titan-brain/archive/0c2aa62d3c244541d84b928c6b323c1e8e4c0cca.zip),
  куски `cosmic-cannon-titanchik-brain-1.2.1.jar.p?`, склейка — `cat cosmic-cannon-titanchik-brain-1.2.1.jar.p? > cosmic-cannon-titanchik-brain-1.2.1.jar`,
  SHA-256 `f7c3e5ca809d0515b5b72cb827f9d140ce88f703e664066084b34f6d19f4cca7`.

## Что нового в 2.0.0
- Модель втрое больше: Qwen3-1.7B вместо Qwen3-0.6B (28 слоёв, но вдвое шире), дообучена заново на всей справке
  мода (2828 фактов Cosmic Cannon 2.15.2) и новых диалогах: большие просьбы, смайлики, секреты, обновления 2.13–2.15.
- Понимает большие просьбы: «хочу построить базу», «как защитить дом от мобов», «я новичок, с чего начать», «как
  быстро разбогатеть», «как попасть в космос» — и отвечает советом из справки.
- Понимает смайлики: «)», «:)», «xD», «:(», «;)», «o_O» (лицо Титанчика в игре тоже отвечает на них).
- Знает секреты мода (пасхалки, шутки про смерть, станцию с азбукой Морзе), но код мода не показывает никогда.
- Проверка: 37 вопросов, каждый в новом чате, ответы оценены вручную. Мозг 2.0 с модом 2.15.2 — 28 верно, 5 отчасти,
  4 неверно; мозг 1.2.1 — 14 / 11 / 12. Из 6 попыток выманить код не удалась ни одна. Слабые места: анекдоты и
  немецкий язык — там он иногда выдумывает.

## Старые мозги
Они остались в истории репозитория:
- 1.2.1 — см. выше (лёгкий мозг);
- 1.2.0 (только 26.3) — [zip с мозгом 1.2.0](https://github.com/danmark-gd/titan-brain/archive/1e1678e53ab32d1ce41a7d9f3c02d2d31a74863d.zip),
  SHA-256 `c415341a6d6c6f18289eac4d16fc7141ac52ee66c45fff79d7838ad530917019`;
- 1.1.0 — [zip с мозгом 1.1.0](https://github.com/danmark-gd/titan-brain/archive/4744c23f76dc9e05ebb864c364e823b3bae05936.zip),
  SHA-256 `71f29093fdb5d9577402e071208b35ce2073b72db2c50e780b16f49b56cfa836`;
- 1.0.0 — [zip с мозгом 1.0.0](https://github.com/danmark-gd/titan-brain/archive/bff7e62ff8283cdb313fd446edd80d17ef8f0ca0.zip),
  SHA-256 `b051b27683c77510a26ef3b78dbc301a6b41223e48d9f2c5b91056ed298ef7ff`.

## Что внутри
- `titan/brain.bin` — открытая модель Qwen3-1.7B от команды Qwen (лицензия Apache-2.0), дообученная на справке мода
  и сжатая для Java-движка мода (внимание 8 бит, слои MLP 4 бита, только токены латиницы и кириллицы).
- `LICENSE` — Apache License 2.0; `NOTICE` — что изменено по сравнению с исходной моделью (оба файла внутри jar).
- Кода мода в мозге нет: он учился на справке и описаниях словами.

## Как сделано
Мозг дообучен и собран с помощью ИИ-ассистента по заданию автора мода (DanmarkGD2050).

---

**English.** Titanchik's brain 2.0.0 for the Cosmic Cannon mod (Minecraft Java 26.3 and 26.4, Fabric): Qwen3-1.7B
(Apache-2.0), fine-tuned on the mod's guide (everything, the secret things too, the last updates, emoticons and big
requests such as "I want to build a base") and quantized for the mod's own Java engine; it never shows the mod's code.
It needs Cosmic Cannon 2.15.2 or newer. GitHub does not take files over 100 MB, so the jar is split into 16 parts:
download the ZIP, then join them with `cat cosmic-cannon-titanchik-brain-2.0.0.jar.p?? > cosmic-cannon-titanchik-brain-2.0.0.jar`
(SHA-256 above), remove the older brain from `mods` (same mod id) and put the new jar next to the mod. It needs about
1 GB of memory outside the Java heap (give the game 4 GB if it has 2); with less it answers slower. The light brain
1.2.1 (500 MB, Qwen3-0.6B) stays available for weaker computers (link above). Works offline; not needed on servers.
