# Мозг Титанчика для Cosmic Cannon

Нейросеть для Титанчика — маленького титана-помощника из мода **Cosmic Cannon** (Minecraft Java 26.3, Fabric).
Это отдельное дополнение: без него мод работает, Титанчик просто спит.

**Скачать:** раздел **Releases** справа → `cosmic-cannon-titanchik-brain-1.0.0.jar` (500 МБ). Входить в GitHub не нужно.

## Как поставить
1. Положи `cosmic-cannon-titanchik-brain-1.0.0.jar` в папку `mods` рядом с модом Cosmic Cannon 2.10.0 или новее
   (в лаунчере Millida: сборка → «Моды» → «Файл»).
2. Запусти игру. Титанчик — клавиша U или предмет «Карманный Титанчик».
3. Быстрее он отвечает с аргументом Java `--add-modules=jdk.incubator.vector` (не обязательно).

Работает прямо на компьютере, без интернета. Серверу не нужен.

## Что внутри
- `titan/brain.bin` — открытая модель Qwen3-0.6B от команды Qwen (лицензия Apache-2.0), дообученная на справке мода
  и сжатая для Java-движка мода (внимание 8 бит, слои MLP 4 бита).
- `LICENSE` — Apache License 2.0; `NOTICE` — что изменено по сравнению с исходной моделью.
- SHA-256 файла: `b051b27683c77510a26ef3b78dbc301a6b41223e48d9f2c5b91056ed298ef7ff`

## Как сделано
Мозг дообучен и собран с помощью ИИ-ассистента по заданию автора мода (DanmarkGD2050).

---

**English.** Titanchik's brain for the Cosmic Cannon mod (Minecraft Java 26.3, Fabric): Qwen3-0.6B (Apache-2.0),
fine-tuned on the mod's guide and quantized for the mod's own Java engine. Put the jar into `mods` next to
Cosmic Cannon 2.10.0 or newer. Works offline; not needed on servers.
