# Fehlerbehebung & FAQ

Diese Seite enthält Antworten auf häufig gestellte Fragen und Schritte zur Fehlerbehebung.

---

## 📊 FAQ-Infobox

| Frage | Kurzantwort |
| :--- | :--- |
| **Wird Speedometer auf dem Server benötigt?** | **Nein.** Zu 100% clientseitig. |
| **Funktioniert es auf Vanilla-Servern?** | **Ja.** Kompatibel mit Vanilla, Spigot, Paper, Fabric und Forge. |
| **Warum wird im Stillstand 0.00 b/s angezeigt?** | Seit v1.1.0+ über natives `Entity.getKnownSpeed()` behoben. |
| **Wie schalte ich den Anzeigemodus um?** | Drücken Sie im Spiel **`F3 + F6`**. |

---

## ❓ Häufig gestellte Fragen im Detail

### F1: Warum sehe ich sowohl `blocks/tick` als auch `b/s` in derselben Zeile?
Dies ist der **Intelligente Konsolidierungsmodus**. Wenn sowohl das native `player_speed` als auch `speedometer` in `F3 + F6` aktiv sind, werden sie zu einer Zeile vereint.

### F2: Wie kann ich NUR Blöcke pro Sekunde (`b/s`) anzeigen?
1. Drücken Sie **`F3 + F6`**, um das Menü Debug-Optionen zu öffnen.
2. Setzen Sie `player_speed` auf **`OFF`**.
3. Setzen Sie `speedometer` auf **`In Overlay`**.

---

## 🔧 Diagnose-Checkliste

Falls Speedometer nicht in Ihrem F3-Overlay erscheint:
- [ ] Bestätigen Sie, dass sich `speedometer-1.2.12+26.2.jar` im Ordner `.minecraft/mods/` befindet.
- [ ] Stellen Sie sicher, dass Fabric Loader auf Version `0.15.0+` aktualisiert ist.
- [ ] Drücken Sie `F3 + F6` und prüfen Sie, dass `speedometer` NICHT auf `OFF` steht.
- [ ] Stellen Sie sicher, dass der `F3`-Debug-Bildschirm aktiv ist.

---

## 🔗 Verwandte Seiten

* [[Intelligente Konsolidierung & Layouts|de_de-Smart-Consolidation-and-Layouts]]
* [[Konfiguration & Optionen|de_de-Configuration]]
* [[Geschwindigkeitsmesser Wiki Portal|de_de-Home]]
