# Geschwindigkeitsmesser Wiki Portal

🇩🇪 **Deutsch** | [[🇺🇸 English|Home]]

Willkommen im offiziellen Wiki für den **Geschwindigkeitsmesser (Speedometer)**! Speedometer ist eine leichtgewichtige Client-Mod für Minecraft Fabric mit **100% null externen Abhängigkeiten**, die die Echtzeit-Geschwindigkeit von Spielern und Entitäten in **Blöcken pro Sekunde (b/s)** direkt im F3-Debug-Bildschirm anzeigt.

> 📌 **Quellcode-Haftungsausschluss**: Die Dokumentation in diesem Wiki spiegelt den **aktuellen Quellcode-Status im Repository** wider, der noch unveröffentlichte Entwicklungsfunktionen enthalten kann.

---

## 📊 Mod-Übersichts-Infobox

| Property | Details |
| :--- | :--- |
| **Mod Name** | Geschwindigkeitsmesser (`Speedometer`) |
| **Mod ID** | `speedometer` |
| **Collection Track** | **Vanilla Outsider Collection** |
| **Target Minecraft Version** | **26.2** (`>=26.2-`) |
| **Environment** | **Client-Side Only** (`client`) |
| **Dependencies** | **Fabric Loader** (`>=0.15.0`) |
| **Lizenz** | **Dasik Source-on-Request License (DSRL v1.0)** |
| **Author / Developer** | **Dasik (Rifaditya)** |

---

## 💡 Designphilosophie & Zweck

Im Vanilla-Minecraft werden Bewegungen pro Tick berechnet (20 Ticks = 1 Sekunde). In Minecraft 26.3+ wurde `player_speed` in `Blöcken/Tick` eingeführt. Spieler und Administratoren messen Geschwindigkeiten jedoch üblicherweise in **Blöcken pro Sekunde (b/s)**.

Der **Geschwindigkeitsmesser (Speedometer)** schlägt diese Brücke unter Wahrung der Vanilla-Ästhetik:

1. **Zero External Dependencies**: Fabric Loader 以外の追加ライブラリは一切不要です。
2. **Native F3 Registration**: Minecraft 26.2+ の `DebugScreenEntries` エンジンに直接登録されます。
3. **Smart Consolidation**: バニラ 26.3+ の `player_speed` 行と賢く 1 行に統合します。
4. **Detailed Vector Breakdown**: 合計 3D 速度、水平地上速度 (**H**)、垂直速度 (**V**) を分離表示します。

---

## 📦 Unterstützte Minecraft-Versionen

* [[Minecraft 26.2 Leitfaden|de_de-Minecraft-26.2-Guide]]
* [[Versionskompatibilität & Lebenszyklus|de_de-Version-Compatibility]]

---

## 🎮 Spieler- & Funktionsleitfäden

* [[Geschwindigkeitsmathematik & Vektoren|de_de-Velocity-Math-and-Vectors]]
* [[F3-Debug-Bildschirm Integration|de_de-F3-Debug-Integration]]
* [[Intelligente Konsolidierung & Layouts|de_de-Smart-Consolidation-and-Layouts]]
* [[Fahrzeug- & Reitphysik|de_de-Vehicle-and-Riding-Physics]]
* [[Dynamische HUD-Formatierung|de_de-Dynamic-HUD-Formatting]]
* [[Kamera- & Entitätsverfolgung|de_de-Camera-and-Entity-Tracking]]
* [[Korrekturen für Stillstand auf Blöcken|de_de-Ground-Rest-Fixes]]
* [[Fortschritte-Integration|de_de-Advancements]]
* [[Spielregeln (GameRules)|de_de-GameRules]]
* [[Befehle|de_de-Commands]]
* [[Konfiguration & Optionen|de_de-Configuration]]
* [[HUD-Ausgabe & Diagnose|de_de-HUD-and-Diagnostics]]

---

## 💻 Entwickler- & Technische Referenz

* [[Entwickler-Setup & Kompilierung|de_de-Developer-Setup-and-Building]]
* [[Architektur & Mixin-Übersicht|de_de-Architecture-and-Mixins]]
* [[API & Addon-Integration|de_de-API-and-Addon-Integration]]
* [[Null-Abhängigkeiten-Design|de_de-Zero-Dependency-Design]]
* [[Leistung & Rendering-Benchmarks|de_de-Performance-and-Rendering]]
* [[Fehlerbehebung & FAQ|de_de-Troubleshooting-and-FAQ]]
