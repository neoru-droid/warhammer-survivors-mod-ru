<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.github.io/en/games/warhammer-survivors/)

# Warhammer Survivors - Armory Cogitator v1.3 [EN / RU]

In-game Armory Cogitator overlay `v1.3` for **Warhammer Survivors** (`v2.1.4`, Steam & GOG, build `60192660478431275`), plus Cheat Engine table (`.CT`) and starter `SaveData`. Instant `EN / RU` switcher in the top bar, automatic **Warhammer 40,000** / **Age of Sigmar** themes, Steam Deck `80%` scale, `L3 + R3` gamepad support, and `Alt+0` instant reset.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.github.io/en/games/warhammer-survivors/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/warhammer-survivors-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/f91c309c-1582-4060-8b03-157e42ad5b24)

![Armory Cogitator v1.3 for Warhammer Survivors](docs/screenshots/cover_playground.png)

## Features (v1.3)

- **Evolutions & Live DPS**: real-time weapon evolution graph (shows ready chests vs missing passives/levels), 1-click evolution crafting, per-slot live DPS meter, and optional corner mini-HUD.
- **Arsenal & Tarot**: spawn, level up, and remove 194 weapons and passives, activate 20 Emperor's Tarot / Realm Arcana cards with instant search, `40K / AoS` filters, and expand weapon slots (`6 -> 12`).
- **Battlefield & Meta**: 7 reversible combat modes (`Alt+1..7`: Immortality, XP x3, Gold x3, Damage x3, Speed x1.5, Map Magnet, No Cooldown) with `Alt+0` reset, guaranteed evolution chest, `+1` level, map vacuum, Exterminatus, and Bad Moon.
- **Treasury & Collection**: `+100,000` gold, `99` rerolls/skips/banishes, unlock 51 heroes, 16 stages, 20 Tarot cards, and 170 Citadel paint pots (achievements untouched).
- **Controls & Saves**: auto-pause, fast chest skip, flash & damage number toggles, Steam Deck `1280x800` (`80%`) / `1080p` / `4K` scaling, offline `SaveData` backup/restore, `F1` / `ESC` / `L3 + R3`.
- **Extras**: `WarhammerSurvivors_RU_v1.1.CT` (6 reversible Cheat Engine scripts) and starter `SaveData` (`600,000` gold, 51 heroes, 16 stages, 20 Tarot cards, 169 Citadel paints, 0 achievements).

## Install

1. **Windows / Vortex**: close the game, extract `WarhammerSurvivors-Cogitator-v1.3.zip`, and copy `winhttp.dll` next to `WarhammerSurvivors.exe`. Press `F1` (or `L3 + R3` on gamepad) in-game; switch `EN / RU` in the top bar.
2. **Steam Deck / Linux (Proton)**: extract the archive, run `sh install-steamdeck.sh`, and set Steam launch options to:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```
3. **Uninstall**: delete `winhttp.dll` (and optional `WarhammerSurvivorsCogitator.ini`) from the game folder.
4. **Cheat Engine .CT & starter save**: open `WarhammerSurvivors_RU_v1.1.CT` in Cheat Engine `7.5+` (`WarhammerSurvivors.exe`); back up your save and copy `SaveData` to `<Steam>\userdata\<ID>\3669620\remote\` or `%LOCALAPPDATA%\GOG.com\Galaxy\Applications\59520636985326232\Storage\Shared\Files\`.

## Links

- [English Showcase (demo & screenshots)](https://neoru-droid.github.io/en/games/warhammer-survivors/)
- [All games catalog](https://neoru-droid.github.io/en/)
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# Warhammer Survivors - Когитатор Оружейной v1.3 [EN / RU]

Внутриигровой Когитатор Оружейной `v1.3` (встроенный переключатель языка `EN / RU` в шапке) для **Warhammer Survivors** (`v2.1.4`, Steam и GOG, билд `60192660478431275`). Оформление автоматически подстраивается под выбранную вселенную: **Warhammer 40,000** и **Warhammer Age of Sigmar**.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.github.io/games/warhammer-survivors/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/warhammer-survivors-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/f91c309c-1582-4060-8b03-157e42ad5b24) · [Telegram @neoru_droid](https://t.me/neoru_droid)

## Возможности (v1.3)

- **Эволюции и ДПС**: живой граф рецептов эволюций (показывает, что готово к сундуку, а какой пассивки или уровня не хватает), сборка готовой эволюции в 1 клик, живой ДПС-метр по каждому слоту и компактный мини-HUD.
- **Арсенал и Таро**: выдача, прокачка и удаление 194 видов оружия и пассивок + активация 20 карт Таро Императора и Арканов прямо в забеге с русским поиском (`ё = е`), фильтрами `40K / AoS` и расширением слотов оружия (`6 -> 12`).
- **Поле боя**: 7 обратимых боевых режимов (`Alt+1..7`: Бессмертие, Опыт x3, Золото x3, Урон x3, Скорость x1.5, Магнит карты, Без перезарядки) со сбросом `Alt+0`, сундук эволюции, `+1` уровень, сбор всего опыта и монет на карте, запуск Экстерминатуса и Злой Луны.
- **Казна и Коллекция**: `+100 000` золота, по `99` рероллов/пропусков/изгнаний, открытие 51 героя, 16 арен, 20 карт Таро и 170 баночек с краской Citadel без затронутых достижений.
- **Удобства и экраны**: автопауза при открытии окна, быстрый пропуск анимации сундуков, переключатели вспышек экрана и цифр урона, локальный бэкап и восстановление `SaveData`, автоподстройка масштаба под `1280x800` (Steam Deck `80%`), `1080p` и `4K`, геймпад (`L3 + R3`).
- **Дополнительно в релизе**: таблица `WarhammerSurvivors_RU_v1.1.CT` (6 обратимых скриптов для Cheat Engine, включая магнит лута и монет x5) и стартовое сохранение `SaveData` (`600 000` золота, 51 герой, 16 арен, 20 Таро, 169 красок Citadel, 0 достижений).

## Скриншоты из игры

| Эволюции и живой ДПС (Warhammer 40,000) | Каталог 194 пушек и 20 карт Таро |
| :---: | :---: |
| ![Эволюции и живой ДПС в бою 40K](docs/screenshots/mod_01_live_dps_40k.png) | ![Каталог оружия и карт Таро на русском](docs/screenshots/mod_02_arsenal_tarot.png) |

| Боевые режимы, события арены и мета-прогресс | Автотема Age of Sigmar |
| :---: | :---: |
| ![Боевые режимы и мета-прогресс](docs/screenshots/mod_03_battlefield_meta.png) | ![Интерфейс в стиле Age of Sigmar](docs/screenshots/mod_04_aos_theme.png) |

| Настройки масштаба и бэкап SaveData | Таблица Cheat Engine (6 скриптов) |
| :---: | :---: |
| ![Настройки масштаба и локальный бэкап сохранения](docs/screenshots/mod_05_settings_save.png) | ![Таблица Cheat Engine для Warhammer Survivors](docs/screenshots/ce_live.png) |

## Установка

### Windows

1. Закрой игру.
2. Распакуй `WarhammerSurvivors-Cogitator-v1.3.zip` и скопируй `winhttp.dll` в папку с `WarhammerSurvivors.exe`.
3. В игре нажми `F1` (или `L3 + R3` на геймпаде), `ESC` закрывает окно, `Alt+0` сбрасывает активные режимы.

### Steam Deck / Linux (Proton)

1. Распакуй архив и выполни `sh install-steamdeck.sh`.
2. Добавь в параметры запуска игры в Steam:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Таблица .CT и стартовое сохранение

- **Таблица Cheat Engine**: открой `WarhammerSurvivors_RU_v1.1.CT` в Cheat Engine `7.5+`, выбери процесс `WarhammerSurvivors.exe` и включай нужные строки по одной (опыт x3, золото x3, скорость героя x1.5, ослабление и замедление врагов, магнит лута и монет x5).
- **Стартовое сохранение**: сделай копию своего `SaveData` и замени файл в `<Steam>\userdata\<ID>\3669620\remote\` (Steam) или `%LOCALAPPDATA%\GOG.com\Galaxy\Applications\59520636985326232\Storage\Shared\Files\` (GOG Galaxy).

### Удаление

Удали `winhttp.dll` (и при желании `WarhammerSurvivorsCogitator.ini`) из папки с игрой.

## Проверка VirusTotal

| Файл | Результат | Отчёт |
| :--- | :---: | :--- |
| `WarhammerSurvivors-Cogitator-v1.3.zip` | 0 / 67 | [Открыть](https://www.virustotal.com/gui/file/b3fc53bea7df42972dde44089aca7824cc3d61cba4a8a80d636845a9fba43bb3) |
| `WarhammerSurvivors-CheatTable-RU-v1.1.zip` | 0 / 64 | [Открыть](https://www.virustotal.com/gui/file/0dbda875cb8513fb50a3fc49a3a80893406ae65e04995babd6ac9bcca851fa9f) |
| Стартовое сохранение (`SaveData`) | 0 / 63 | [Открыть](https://www.virustotal.com/gui/file/906f813d13f06db104a6975ca8012d711fd8008f9619f11ad49455dcb86c4390) |
