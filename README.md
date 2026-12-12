# Мозг Титанчика для Cosmic Cannon

Нейросеть для Титанчика — маленького титана-помощника из мода **Cosmic Cannon** (Minecraft Java 26.3, Fabric).
Это отдельное дополнение: без него мод работает, Титанчик просто спит.

Сейчас здесь **мозг 1.1.0** (12.12.2026): он знает обновление 2.11.0 — метание молота и новые чары, локатор биомов,
радиоактивный дождь, новые биомы космоса, Тирана Бездны, полёт на титане.

## Скачать (входить в GitHub не нужно)

GitHub не принимает в репозиторий файлы больше 100 МБ, поэтому мозг (500 МБ) лежит здесь шестью кусками
`cosmic-cannon-titanchik-brain-1.1.0.jar.p1` … `.p6`.

1. Зелёная кнопка **Code** → **Download ZIP**. Скачается `titan-brain-main.zip` (около 500 МБ);
   на Mac он сам распакуется в папку `titan-brain-main` в «Загрузках» (если нет — дважды нажми на zip).
   Если в «Загрузках» уже есть старая папка `titan-brain-main`, сначала удали её.
2. Открой «Терминал» (Программы → Утилиты → Терминал), вставь одну строку и нажми Enter:

   ```
   cd ~/Downloads/titan-brain-main && cat cosmic-cannon-titanchik-brain-1.1.0.jar.p? > cosmic-cannon-titanchik-brain-1.1.0.jar && shasum -a 256 cosmic-cannon-titanchik-brain-1.1.0.jar
   ```

3. Код в ответ должен быть точно таким:
   `71f29093fdb5d9577402e071208b35ce2073b72db2c50e780b16f49b56cfa836`
   Другой — значит, что-то скачалось не до конца: скачай zip ещё раз.

## Как поставить
1. В лаунчере Millida: сборка → «Моды» → **удали старый `cosmic-cannon-titanchik-brain-1.0.0.jar`** — два мозга
   вместе игра не загрузит (у них одно имя мода).
2. «Файл» → выбери собранный `cosmic-cannon-titanchik-brain-1.1.0.jar`. Нужен мод Cosmic Cannon 2.10.0 или новее;
   лучше всего 2.11.1 — в ней справка, на которой мозг учился.
3. Запусти игру. Титанчик — клавиша U или предмет «Карманный Титанчик».
4. Быстрее он отвечает с аргументом Java `--add-modules=jdk.incubator.vector` (не обязательно).

Работает прямо на компьютере, без интернета. Серверу не нужен.

## Что нового в 1.1.0
- Дообучен поверх 1.0.0: 190 шагов на 4412 диалогах (всё про 2.11.0, больше рецептов, предметов и обычного
  Майнкрафта) и ещё 102 шага, где ответы, которые он должен знать наизусть, повторены трижды.
- Проверка настоящим движком мода на 61 вопросе (каждый в новом чате, одна и та же справка 2.11.1, оценка вручную):
  1.1.0 — верно 33, частично 17, неверно 11; 1.0.0 — 31, 11, 19.
- Слабые места: немецкие ответы часто с ошибками; на шутки и оскорбления иногда отвечает странно; может ошибиться в
  споре о том, где какая руда; путает рецепт маяка; на «можно покатать брата на титане?» отвечает «нет», хотя можно
  («Поднять людей»).

## Старый мозг 1.0.0
Он остался в истории репозитория: [zip с мозгом 1.0.0](https://github.com/danmark-gd/titan-brain/archive/bff7e62ff8283cdb313fd446edd80d17ef8f0ca0.zip),
куски `cosmic-cannon-titanchik-brain-1.0.0.jar.p?`, SHA-256
`b051b27683c77510a26ef3b78dbc301a6b41223e48d9f2c5b91056ed298ef7ff`.

## Что внутри
- `titan/brain.bin` — открытая модель Qwen3-0.6B от команды Qwen (лицензия Apache-2.0), дообученная на справке мода
  и сжатая для Java-движка мода (внимание 8 бит, слои MLP 4 бита).
- `LICENSE` — Apache License 2.0; `NOTICE` — что изменено по сравнению с исходной моделью (оба файла внутри jar).

## Как сделано
Мозг дообучен и собран с помощью ИИ-ассистента по заданию автора мода (DanmarkGD2050).

---

**English.** Titanchik's brain 1.1.0 for the Cosmic Cannon mod (Minecraft Java 26.3, Fabric): Qwen3-0.6B
(Apache-2.0), fine-tuned on the mod's guide (now with update 2.11.0) and quantized for the mod's own Java engine.
GitHub does not take files over 100 MB, so the jar is split into six parts: download the ZIP, then join them with
`cat cosmic-cannon-titanchik-brain-1.1.0.jar.p? > cosmic-cannon-titanchik-brain-1.1.0.jar` (SHA-256 above), remove
brain 1.0.0 from `mods` (same mod id) and put the new jar next to Cosmic Cannon 2.10.0 or newer (2.11.1 is best).
Works offline; not needed on servers. Brain 1.0.0 stays in the history (link above).
