# Мозг Титанчика для Cosmic Cannon

Нейросеть для Титанчика — маленького титана-помощника из мода **Cosmic Cannon** (Minecraft Java 26.3, Fabric).
Это отдельное дополнение: без него мод работает, Титанчик просто спит.

## Скачать (входить в GitHub не нужно)

GitHub не принимает в репозиторий файлы больше 100 МБ, поэтому мозг (500 МБ) лежит здесь шестью кусками
`cosmic-cannon-titanchik-brain-1.0.0.jar.p1` … `.p6`.

1. Зелёная кнопка **Code** → **Download ZIP**. Скачается `titan-brain-main.zip` (около 500 МБ);
   на Mac он сам распакуется в папку `titan-brain-main` в «Загрузках» (если нет — дважды нажми на zip).
2. Открой «Терминал» (Программы → Утилиты → Терминал), вставь одну строку и нажми Enter:

   ```
   cd ~/Downloads/titan-brain-main && cat cosmic-cannon-titanchik-brain-1.0.0.jar.p? > cosmic-cannon-titanchik-brain-1.0.0.jar && shasum -a 256 cosmic-cannon-titanchik-brain-1.0.0.jar
   ```

3. Код в ответ должен быть точно таким:
   `b051b27683c77510a26ef3b78dbc301a6b41223e48d9f2c5b91056ed298ef7ff`
   Другой — значит, что-то скачалось не до конца: скачай zip ещё раз.

## Как поставить
1. Положи собранный `cosmic-cannon-titanchik-brain-1.0.0.jar` в папку `mods` рядом с модом Cosmic Cannon 2.10.0
   или новее (в лаунчере Millida: сборка → «Моды» → «Файл»).
2. Запусти игру. Титанчик — клавиша U или предмет «Карманный Титанчик».
3. Быстрее он отвечает с аргументом Java `--add-modules=jdk.incubator.vector` (не обязательно).

Работает прямо на компьютере, без интернета. Серверу не нужен.

## Что внутри
- `titan/brain.bin` — открытая модель Qwen3-0.6B от команды Qwen (лицензия Apache-2.0), дообученная на справке мода
  и сжатая для Java-движка мода (внимание 8 бит, слои MLP 4 бита).
- `LICENSE` — Apache License 2.0; `NOTICE` — что изменено по сравнению с исходной моделью (оба файла внутри jar).

## Как сделано
Мозг дообучен и собран с помощью ИИ-ассистента по заданию автора мода (DanmarkGD2050).

---

**English.** Titanchik's brain for the Cosmic Cannon mod (Minecraft Java 26.3, Fabric): Qwen3-0.6B (Apache-2.0),
fine-tuned on the mod's guide and quantized for the mod's own Java engine. GitHub does not take files over 100 MB, so
the jar is split into six parts: download the ZIP, then join them with
`cat cosmic-cannon-titanchik-brain-1.0.0.jar.p? > cosmic-cannon-titanchik-brain-1.0.0.jar` (SHA-256 above) and put
the jar into `mods` next to Cosmic Cannon 2.10.0 or newer. Works offline; not needed on servers.
