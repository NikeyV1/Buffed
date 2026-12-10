# Systemübersicht

Diese Seite gibt eine **kompakte Übersicht über die grundlegenden Mechaniken** des Buff SMP, ohne Inhalte aus den Buff-, Essence- oder Ritualseiten zu wiederholen.

Hier werden insbesondere das **Punkte-System**, Buff-Progression, Shops und allgemeine Regeln beschrieben.

---

## ⚙️ Allgemeine Regeln

- Jeder Spieler besitzt **genau einen Buff**
- Buffs besitzen **aktive Fähigkeiten** (Rechtsklick / Sneaken + Rechtsklick)
- Manche Buffs haben **passive Effekte**
- Aktive Fähigkeiten haben feste **Cooldowns**
- **Legendary Buffs** sind deutlich stärker und einzigartig
- **Essences:**
    - Können im Shop gekauft oder durch ein erfolgreiches Ritual aktiviert werden
    - Verstärken den Buff erheblich
    - Sichtbar durch Partikel unter dem Spieler

---

## 💠 Punkte- & Buff-System

Das frühere Lebenssystem wurde durch ein **Punkte-System** ersetzt. Jeder Spieler besitzt ein persönliches Punktekonto.

### Startpunkte
- Beim **ersten Join** startest du mit **5 Punkten**

---

### Buff-Zustand abhängig von Punkten
- **Punkte > 0:** Buff funktioniert vollständig
- **Punkte = 0:** Letzter Puffer, Buff ist noch aktiv
- **Punkte < 0:** Aktive Buff-Fähigkeiten sind **deaktiviert**
- **Untergrenze:** **−5 Punkte**

---

### Punkteänderungen durch Kills & Sterben

#### 🗡️ Spieler töten

- Bei einem Opfer mit mindestens **3 Punkten** erhält der Killer **+3 Punkte**.
- Bei einem Opfer mit **0 bis 2 Punkten** erhält der Killer **+2 Punkte**.
- Bei einem Opfer mit negativen Punkten erhält der Killer **+1 Punkt**.
- Bei einem Opfer auf **−5 Punkten** gibt es keinen Punktetransfer.

#### ☠️ Sterben

Der Punkteverlust hängt vom aktuellen Punktestand ab:

**Wenn der Spieler ≥ 0 Punkte hat:**

- Ab **3 Punkten**: **−3 Punkte**.
- Bei **1 oder 2 Punkten**: **−2 Punkte**, der Kontostand wird dabei bei 0 begrenzt.
- Bei genau **0 Punkten**: **−2 Punkte**; dadurch kann der Kontostand auf −2 fallen.

---

### Unter 0 Punkten
- Spieler mit negativen Punkten verlieren pro Tod **−1 Punkt**.
- Das System stoppt bei **−5 Punkten** (kein weiterer Verlust).

---

## 🛒 Shop-System (`/points shop`)

Der Punkte-Shop ist in drei Bereiche aufgeteilt:

- **Buff Tokens:** je nach Buff **6, 8 oder 10 BuffPoints**. Dragon und Trickster werden nicht als Shop-Token angeboten.
- **Buff Essences:** je nach Buff **12, 20, 24 oder 30 BuffPoints**.
- **Buff Items:** unter anderem Ritual-Pergament (8), Revive Beacon (20), Buff-Fragment (1), Reroll Book (3), Buff Swapper (5), Player Tracker (5) und Netherite-Barren (2).

### Buff-Fragmente

Ein **Buff-Fragment** wird für normale Buff-Token benötigt. Es kostet **1 BuffPoint** im Shop; Belohnungskisten können ebenfalls Fragmente enthalten. Für ein normales Buff-Token brauchst du **2 Fragmente**, **6 Diamantblöcke** und das jeweilige Basis-Item. Das Dragon-Token verwendet ein separates Rezept. Der Trickster besitzt im aktuellen Plugin-Code kein Token-Crafting-Rezept.

Die vollständigen Rezepte und die noch ausstehenden neuen Rezeptbilder stehen im [Rezept-Guide](/buffsmp/recipes.md).

---

## ⌨️ Commands

Kurzer Überblick über zentrale Commands des Buff-Systems:

- **`/settings`**
  Persönliche Einstellungen, z. B. Aktivierung/Deaktivierung der **Cooldown-Anzeige**.

- **`/bufflist`**
  Zeigt alle Buffs und ob sie bereits per Ritual freigeschaltet wurden.
  Dient der Übersicht über den aktuellen Server-Fortschritt.

- **`/buffinfo`**
  Zeigt eine Erklärung zum eigenen Buff.

- **`/event`**
  Zeigt das aktuelle Quest-Event und seinen Fortschritt.

- **`/points`**
  Verwaltung des Punktesystems:
  Punktestand einsehen, **Shop öffnen**, Punkte ausgeben oder bezahlen.

- **`/streak`**
  Zeigt Tagesziel, Wochenfortschritt, Meilensteine und verfügbare Belohnungskisten.

---

## 💎 Wichtige Buff-Items

- **Revive Beacon:** Belebt gebannte Spieler wieder; selten erhältlich und wird beim Einsatz verbraucht.
- **Warden Shard:** Droppt zu 30 % von einem getöteten Warden; benötigt für den Warden Buff.
- **Buff-Fragment:** Shop- und Kistenbelohnung; Zutat für normale Buff-Token.
- **Reroll Book:** Tauscht den aktuellen Buff gegen einen anderen zufälligen Buff aus dem Reroll-Pool. Das eigene Buff-Item muss im Inventar sein und wird beim Tausch verbraucht.
- **Tokens:** Ermöglichen die gezielte Auswahl eines Buffs. Normale Tokens gibt es im Shop oder über das jeweilige Crafting-Rezept.
- **Buff Swapper:** Tauscht aktive Buffs inklusive zugehöriger Buff-Items zwischen zwei Spielern.

> **Belohnungen**
> Tages- und Wochenziele, aktive Spielzeit-Meilensteine und Kisten sind im [Belohnungs-Guide](/buffsmp/rewards.md) erklärt.

### 🧭 Player Tracker

#### Nutzung
- **Rechtsklick** mit dem Kompass → öffnet Übersicht aller Online-Spieler
- **Spieler auswählen** → Kompass zeigt für **30 Minuten** auf diesen Spieler
- Der Tracker ist für eine einmalige Nutzung vorgesehen; ein bereits benutzter Kompass wird beim erneuten Benutzen entfernt.
- Das Tracking endet nach 30 Minuten oder wenn Jäger oder Ziel stirbt beziehungsweise den Server verlässt. Das Ziel erhält anschließend eine 30-minütige Tracking-Sperre.

#### Teleport-Funktion
- Bei einem Ziel in derselben Welt ist der Teleport erst ab **300 Blöcken Entfernung** möglich; bei unterschiedlichen Welten wird diese Entfernungsprüfung nicht angewandt.
- **Einschränkung:** Teleport-Funktion erst **5 Minuten nach Start des Trackings** verfügbar

#### Dimensionen
- Befindet sich das Ziel in der **Overworld**, darf es diese Dimension nicht mehr verlassen, solange das Tracking aktiv ist

Die Regeln zum Verhalten im Kampf stehen in den [BuffSMP Rules](/buffsmp/rules.md).
