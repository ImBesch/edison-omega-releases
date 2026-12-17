# Edison Deckpool

Lokaler KI-Gegner für YGO Omega unter Windows x64. Stelle deinen eigenen Zufallspool zusammen.

> **Version 1.5.5** · Alle 34 Tengu-Decks auf Stufe 3 prüfen Angriffsreihenfolgen, wählen Karten und Effekte gezielter aus und passen ihre Antworten an öffentlich beobachtete Spielzüge im laufenden Duell an.

## Decklisten und Botwechsel

Wähle unter **Format** zwischen **Edison** und **Tengu**. Beide Formate speichern ihre Deckauswahl und Protokolle getrennt. **Liste** zeigt die Karten der jeweiligen Stufe-3-Liste mit Stückzahlen. Du kannst nach englischem Kartennamen oder Kartennummer suchen. **Deckliste kopieren** übernimmt auch bei aktiver Suche das vollständige Deck.

**Zufallsbot starten** zieht aus den angehakten Decks. Wählst du das gezogene Deck vor dem Duell ab, lost der Deckpool automatisch aus den verbleibenden Decks neu. Bei leerem Pool wähle erst wieder ein Deck aus. Änderungen an anderen Decks lassen die aktuelle Ziehung bestehen.

Warte mit **Ready Up** auf **Verbunden**. Falls Omega den Wechsel am bestehenden Platz ablehnt, entferne auf den Hinweis hin den **AI_Custom**-Platz und füge ihn neu hinzu. Die neue Ziehung bleibt vorgemerkt. Ab der ersten Spielabfrage, etwa der Startspielerwahl, ist der Gegner für das Duell festgelegt. Dann gelten die Häkchen für den nächsten Botstart.

Für eine neue Ziehung nach dem Duell den bisherigen Bot stoppen, in Omega einen frischen **AI_Custom**-Platz anlegen und den Zufallsbot erneut starten.

## Tengu · 34 Decks

Alle 34 Decks nutzen die gemeinsame Zugbewertung. Die zehn Competitive-Decks sind in Feinabstimmung. Die deckeigenen Strategien der zehn Rogue-, zehn Casual- und vier Custom-Decks sind auf dem Basisstand.

Wähle **Tengu** im Deckpool und markiere mindestens ein Deck. Erstelle in Omega unter **Local → Host** einen Raum mit **TenguPlant**, **Master Rule 2**, **Single**, 8.000 LP und fünf Startkarten. Füge über **AI_Custom → Add Bot** einen Platz hinzu. Klicke im Deckpool auf **Zufallsbot starten** und nach dem Verbinden in Omega auf **Ready Up**.

Bei einem abweichenden Deckcode oder unerwarteten eigenen Karten bei der ersten Beobachtung in Zug 1 zeigt der Deckpool eine Warnung. Damit lässt sich nicht jede Abweichung im Duell erkennen. Prüfe die Raumeinstellungen selbst. Der Bot kann sie nicht vollständig erkennen. Die KI wird weiter abgestimmt. In einzelnen Omega-Partien griff ein anderes Monster an als von der KI ausgewählt. Auch der Kontrollwechsel eines Monsters ist noch nicht abschließend geprüft.

## Edison · 59 Decks

| Gruppe | Decks | Stand der KI |
|---|---:|---|
| Competitive | 11 | Eigene Strategien pro Deck. Die KI vergleicht mehrere Spielzüge und berücksichtigt mögliche Unterbrechungen. Auch hier sind Fehlentscheidungen möglich. |
| Rogue | 20 | Alle zehn Rogue- und zehn Contender-Decks nutzen eigene Strategien für Kombos, Zielwahl und Reaktionen. |
| Casual | 24 | Auf Fortgeschritten mit Kombos spielt jedes Deck mit einer eigenen Strategie. Die geprüften Kartentausche sind automatisch aktiv. |
| Custom | 4 | Gadgets, Stun, Blackwing und Lightsworn haben eigene, separat optimierte Strategien. Die neue Tiefensuche ist auf Competitive beschränkt. |

**[Aktuellen Windows-Installer herunterladen](https://github.com/ImBesch/edison-omega-releases/releases/latest/download/Edison-Deckpool-Setup-x64.exe)** · [Versionshinweise und SHA256SUMS.txt](https://github.com/ImBesch/edison-omega-releases/releases/latest)

## Erste Edison-Partie

1. Installiere YGO Omega separat. Öffne anschließend **Edison-Deckpool-Setup-x64.exe**. Die benötigte .NET-Desktop-Laufzeit ist enthalten.
2. Starte **Edison Deckpool** im Startmenü. Die elf Competitive-Decks sind vorausgewählt. Klicke einzelne Decks oder ganze Gruppen an. Die Auswahl wird lokal gespeichert.
3. Richte in Omega unter **Local → Host** ein Edison-Duell mit Master Rule 1 und Single ein. Wähle dein Deck und füge über **AI_Custom → Add Bot** einen Platz hinzu.
4. Klicke im Deckpool auf **Zufallsbot starten**. Sobald **Verbunden** erscheint, wähle in Omega **Ready Up**. Lass das Fenster während des Duells geöffnet.

## Edison-Casual-Decks auswählen

Klicke ein Deck an, um es in deinen Pool aufzunehmen. Ein zweiter Klick entfernt es wieder. Mit **Alle** und **Keine** neben der Überschrift wählst du die ganze Gruppe an oder ab.

Jedes der 24 Decks spielt mit seinem optimierten KI-Profil. Bei [elf Decks](https://github.com/ImBesch/edison-omega-releases/releases/tag/v1.4.0) ist der geprüfte Kartentausch aktiv. Die übrigen 13 behalten ihre Kartenliste. Frühere Listenvorgaben und Ausnahmen entfallen. Deine Deckauswahl und Partien bleiben erhalten.

## Entscheidungen markieren

Mit **Protokoll** kannst du vor dem Start die lokale Aufzeichnung einschalten. **Zug markieren** merkt sich die letzte gemeldete Botentscheidung mit Zugnummer und Uhrzeit. Unter **Ordner öffnen** findest du das Protokoll und die zugehörigen Markierungen. Die Dateien können das Botdeck auch bei verborgenem Gegner verraten. Die Aufzeichnung ist standardmäßig aus. Es werden keine Protokolle hochgeladen.

## Aktualisierungen

Ab Version 1.1.0 prüft die App beim Start im Hintergrund die neueste stabile Version auf GitHub. Dafür sind weder ein Konto noch Git erforderlich. Bei einer neuen Version entscheidest du, ob das Setup heruntergeladen und geöffnet werden soll. Die App prüft die Datei anhand der von GitHub gemeldeten Größe und SHA-256-Prüfsumme. Du kannst auch links auf **Updates prüfen** klicken.

Bei älteren Versionen installiere das aktuelle Setup einmal manuell über die bestehende Installation. Deine Deckauswahl bleibt erhalten.

Das Setup ist nicht mit einem Windows-Publisherzertifikat signiert. Zum manuellen Vergleich mit **SHA256SUMS.txt** kannst du im Downloadordner PowerShell verwenden.

```powershell
Get-FileHash .\Edison-Deckpool-Setup-x64.exe -Algorithm SHA256
```

Dieses Projekt ist ein unabhängiges Hilfsprogramm. YGO Omega ist separat erhältlich.
