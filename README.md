# Мозг Титанчика для Cosmic Cannon

Нейросеть для Титанчика — маленького титана-помощника из мода **Cosmic Cannon** (Minecraft Java 26.3, Fabric).
Это отдельное дополнение: без него мод работает, Титанчик просто спит.

Сейчас здесь **мозг 1.2.0** (12.12.2026): он знает обновление 2.12 «Чары и инструменты» — Гравитационный удар,
Бога метеоров и ещё 10 чар, новые вещи и блоки, заброшенные лаборатории — и что умеют старые вещи мода.

## Скачать (входить в GitHub не нужно)

GitHub не принимает в репозиторий файлы больше 100 МБ, поэтому мозг (500 МБ) лежит здесь шестью кусками
`cosmic-cannon-titanchik-brain-1.2.0.jar.p1` … `.p6`.

1. Зелёная кнопка **Code** → **Download ZIP**. Скачается `titan-brain-main.zip` (около 500 МБ);
   на Mac он сам распакуется в папку `titan-brain-main` в «Загрузках» (если нет — дважды нажми на zip).
   Если в «Загрузках» уже есть старая папка `titan-brain-main`, сначала удали её.
2. Открой «Терминал» (Программы → Утилиты → Терминал), вставь одну строку и нажми Enter:

   ```
   cd ~/Downloads/titan-brain-main && cat cosmic-cannon-titanchik-brain-1.2.0.jar.p? > cosmic-cannon-titanchik-brain-1.2.0.jar && shasum -a 256 cosmic-cannon-titanchik-brain-1.2.0.jar
   ```

3. Код в ответ должен быть точно таким:
   `c415341a6d6c6f18289eac4d16fc7141ac52ee66c45fff79d7838ad530917019`
   Другой — значит, что-то скачалось не до конца: скачай zip ещё раз.

## Как поставить
1. В лаунчере Millida: сборка → «Моды» → **удали старый мозг** (`cosmic-cannon-titanchik-brain-1.1.0.jar` или
   1.0.0) — два мозга вместе игра не загрузит (у них одно имя мода).
2. «Файл» → выбери собранный `cosmic-cannon-titanchik-brain-1.2.0.jar`. Нужен мод Cosmic Cannon 2.10.0 или новее;
   лучше всего 2.12.1 — в ней справка, на которой мозг учился, и исправления движка.
3. Запусти игру. Титанчик — клавиша U или предмет «Карманный Титанчик».
4. Быстрее он отвечает с аргументом Java `--add-modules=jdk.incubator.vector` (не обязательно).

Работает прямо на компьютере, без интернета. Серверу не нужен.

## Что нового в 1.2.0
- Дообучен поверх 1.1.0: 148 шагов на 3091 диалоге (408 про 2.12 и про то, что умеют вещи, — каждый трижды; 568 про
  предметы; 1299 старых — чтобы не забыл прежнее).
- Проверка настоящим движком мода на 111 вопросах (каждый в новом чате, одна и та же справка 2.12.1, оценка вручную):
  1.2.0 — верно 70, частично 24, неверно 17; 1.1.0 — 67, 23, 21. Про 2.12: 24 / 2 / 0 против 20 / 4 / 2; про 2.12
  словами, которых не было в обучении: 18 / 2 / 4 против 15 / 3 / 6; старые вопросы: 28 / 20 / 13 против 32 / 16 / 13.
- Слабые места: на «кто тебя создал?» может ответить без автора; выдумывает список всех чар мода; путает рецепт маяка
  с маяком возврата; немецкие ответы часто с ошибками; на шутки и оскорбления иногда отвечает странно.

## Старые мозги
Они остались в истории репозитория:
- 1.1.0 — [zip с мозгом 1.1.0](https://github.com/danmark-gd/titan-brain/archive/4744c23f76dc9e05ebb864c364e823b3bae05936.zip),
  куски `cosmic-cannon-titanchik-brain-1.1.0.jar.p?`, SHA-256
  `71f29093fdb5d9577402e071208b35ce2073b72db2c50e780b16f49b56cfa836`;
- 1.0.0 — [zip с мозгом 1.0.0](https://github.com/danmark-gd/titan-brain/archive/bff7e62ff8283cdb313fd446edd80d17ef8f0ca0.zip),
  куски `cosmic-cannon-titanchik-brain-1.0.0.jar.p?`, SHA-256
  `b051b27683c77510a26ef3b78dbc301a6b41223e48d9f2c5b91056ed298ef7ff`.

## Что внутри
- `titan/brain.bin` — открытая модель Qwen3-0.6B от команды Qwen (лицензия Apache-2.0), дообученная на справке мода
  и сжатая для Java-движка мода (внимание 8 бит, слои MLP 4 бита).
- `LICENSE` — Apache License 2.0; `NOTICE` — что изменено по сравнению с исходной моделью (оба файла внутри jar).

## Как сделано
Мозг дообучен и собран с помощью ИИ-ассистента по заданию автора мода (DanmarkGD2050).

---

**English.** Titanchik's brain 1.2.0 for the Cosmic Cannon mod (Minecraft Java 26.3, Fabric): Qwen3-0.6B
(Apache-2.0), fine-tuned on the mod's guide (now with update 2.12 "Enchantments & Tools" and what every item does) and
quantized for the mod's own Java engine. GitHub does not take files over 100 MB, so the jar is split into six parts:
download the ZIP, then join them with
`cat cosmic-cannon-titanchik-brain-1.2.0.jar.p? > cosmic-cannon-titanchik-brain-1.2.0.jar` (SHA-256 above), remove
the older brain from `mods` (same mod id) and put the new jar next to Cosmic Cannon 2.10.0 or newer (2.12.1 is best).
Works offline; not needed on servers. Brains 1.1.0 and 1.0.0 stay in the history (links above).
