# Altar- & Ritualsystem

Buffs können entweder über ein **Altar-Ritual** oder **direkt ohne Ritual** aktiviert werden.
Beide Varianten werden über einen **Token** gestartet, unterscheiden sich jedoch deutlich in Ablauf, Anforderungen und Belohnungen.

---

## 🎟️ Token-Nutzung (Auswahlmenü)

- **Rechtsklick mit einem Token** auf den Altar öffnet je nach Buff- und Freischaltungsstatus eine GUI mit zwei Optionen:
    1. **Einmaliges Ritual starten**
    2. **Buff ohne Ritual aktivieren**

Ist der Ziel-Buff bereits freigeschaltet und ein anderer Buff aktiv, erfolgt der direkte Tausch ohne Auswahlmenü. Legendary-Tokens werden ebenfalls direkt getauscht. Für ein erneutes Ritual des bereits getragenen, freigeschalteten Buffs wird ein Ritual-Pergament im Inventar benötigt.

---

## 🗿 Option 1: Ritual starten *(einmalig)*

Diese Variante entspricht dem klassischen **Altar-Ritual** und zählt als **Ritual-Freischaltung** des Buffs.

### Voraussetzungen

- **1 Token** *(wird verbraucht)*
- Für ein erneutes Ritual eines bereits freigeschalteten Buffs wird ein **Ritual-Pergament** verbraucht.
- Das **alte Buff-Item** muss sich im Inventar befinden
- Mindestens **6 Spieler** müssen online sein; bei aktiviertem Spawn-Protection-Plugin zählen geschützte Spieler nicht mit.
- Es darf kein anderes Ritual laufen; Legendary-Buffs können nicht per Ritual aktiviert werden.
- Das Ritual muss laut Plugin-Zeitprüfung bis **22:32 Uhr Berliner Zeit** enden; die angezeigte Nachricht nennt 22:30 Uhr.
- **Ritualdauer:**
    - Normale Buffs → **25 Minuten**
    - Utility Buffs → **18 Minuten**

---

### Ablauf des Rituals

1. **Ritual bestätigen** im Auswahlmenü
2. **Bei Ritualstart** wird der gewählte Buff aktiviert und seine Essence für fünf Tage eingeschaltet. Das alte Buff-Item bleibt zunächst im Inventar.
3. **Während des Rituals**
    - Aufenthalt im 100-Block-Radius um den Altar
        - Verlassen des Bereichs → 30 Sekunden, um zurückzukehren
    - **Tod** des Spielers → Ritual wird sofort abgebrochen
    - Campen ist nicht erlaubt
    - Eine **Bossbar** zeigt die verbleibende Ritualzeit an
4. **Ritualabschluss**
    - **Altes Buff-Item vorhanden**
        - Altes Buff-Item wird entfernt
        - Neuer Buff wird vergeben
    - Der Buff wird gegebenenfalls freigeschaltet und die zugehörige Essence erneut für fünf Tage aktiviert.
    - **Kein altes Buff-Item vorhanden**
        - Ritual scheitert

Bei einem Fehlschlag stellt das Plugin den vorherigen Buff wieder her, sofern er zwischenzeitlich nicht anderweitig verändert wurde. Auch die vorherige Essence wird unter dieser Voraussetzung wiederhergestellt. Hat das Ritual mindestens zehn Minuten gedauert, gilt anschließend ein Ritual-Cooldown von einer Stunde.

---

## ⚡ Option 2: Buff ohne Ritual aktivieren

- Der Buff wird sofort aktiviert
- Das alte Buff-Item muss im Inventar sein und wird beim Tausch entfernt; der Token wird verbraucht.
- **Kein Ritual**, **keine Wartezeit**, **keine Gegner-Anforderung**
- Zählt nicht als Ritual-Freischaltung
- **Keine Erstfreischaltungs-Belohnung**
  *(keine 5-Tage-Essence)*

---

## 💬 Discord-Integration

- Start und Ende von Ritualen können über einen konfigurierten Discord-Webhook angekündigt werden. Der Ziel-Channel hängt von der Serverkonfiguration ab.
- Direkte Aktivierungen von Legendary-Buffs können ebenfalls angekündigt werden.
