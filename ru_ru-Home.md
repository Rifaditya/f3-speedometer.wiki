# Портал Вики Спидометра

🇷🇺 **Русский** | [[🇺🇸 English|Home]]

Добро пожаловать в официальную Вики мода **Спидометр (Speedometer)**! Спидометр — это легковесный клиентский Fabric-мод со **100% нулевыми внешними зависимостями**, предназначенный для отображения скорости передвижения игрока и сущностей прямо на экране отладки F3 в **блоках в секунду (б/с)**.

> 📌 **Отказ от ответственности по исходному коду**: Документация в этой Вики отражает **текущее состояние исходного кода в репозитории**, которое может включать невыпущенные коммиты или функции в разработке.

---

## 📊 Инфоблок обзора мода

| Property | Details |
| :--- | :--- |
| **Mod Name** | Спидометр (`Speedometer`) |
| **Mod ID** | `speedometer` |
| **Collection Track** | **Vanilla Outsider Collection** |
| **Target Minecraft Version** | **26.2** (`>=26.2-`) |
| **Environment** | **Client-Side Only** (`client`) |
| **Dependencies** | **Fabric Loader** (`>=0.15.0`) |
| **Лицензия** | **Dasik Source-on-Request License (DSRL v1.0)** |
| **Author / Developer** | **Dasik (Rifaditya)** |

---

## 💡 Философия дизайна и назначение

В ванильном Minecraft механика движения рассчитывается покадрово за каждый такт (20 тиков = 1 секунда). В Minecraft 26.3+ была добавлена строка `player_speed`, отображающая скорость в `блоках/тик`. Однако игроки и администраторы серверов привыкли измерять скорость в **блоках в секунду (б/с)**.

**Спидометр (Speedometer)** устраняет этот разрыв, сохраняя ванильную эстетику:

1. **Zero External Dependencies**: Fabric Loader 以外の追加ライブラリは一切不要です。
2. **Native F3 Registration**: Minecraft 26.2+ の `DebugScreenEntries` エンジンに直接登録されます。
3. **Smart Consolidation**: バニラ 26.3+ の `player_speed` 行と賢く 1 行に統合します。
4. **Detailed Vector Breakdown**: 合計 3D 速度、水平地上速度 (**H**)、垂直速度 (**V**) を分離表示します。

---

## 📦 Поддерживаемые версии Minecraft

* [[Руководство по Minecraft 26.2|ru_ru-Minecraft-26.2-Guide]]
* [[Совместимость версий и жизненный цикл|ru_ru-Version-Compatibility]]

---

## 🎮 Руководства для игроков и функции

* [[Математика скорости и векторы|ru_ru-Velocity-Math-and-Vectors]]
* [[Интеграция с экраном отладки F3|ru_ru-F3-Debug-Integration]]
* [[Умное объединение и макеты|ru_ru-Smart-Consolidation-and-Layouts]]
* [[Физика транспорта и верховой езды|ru_ru-Vehicle-and-Riding-Physics]]
* [[Динамическое форматирование HUD|ru_ru-Dynamic-HUD-Formatting]]
* [[Отслеживание камеры и сущностей|ru_ru-Camera-and-Entity-Tracking]]
* [[Исправление скорости в состоянии покоя|ru_ru-Ground-Rest-Fixes]]
* [[Интеграция с достижениями|ru_ru-Advancements]]
* [[Игровые правила (GameRules)|ru_ru-GameRules]]
* [[Команды|ru_ru-Commands]]
* [[Настройка и параметры|ru_ru-Configuration]]
* [[Вывод HUD и диагностика|ru_ru-HUD-and-Diagnostics]]

---

## 💻 Справочник разработчика и технические детали

* [[Настройка окружения и сборка|ru_ru-Developer-Setup-and-Building]]
* [[Архитектура пакетов и миксины|ru_ru-Architecture-and-Mixins]]
* [[API и интеграция аддонов|ru_ru-API-and-Addon-Integration]]
* [[Архитектура с нулевыми зависимостями|ru_ru-Zero-Dependency-Design]]
* [[Производительность и рендеринг|ru_ru-Performance-and-Rendering]]
* [[Устранение неполадок и FAQ|ru_ru-Troubleshooting-and-FAQ]]
