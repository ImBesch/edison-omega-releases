# Edison Deckpool

Lokaler KI-Gegner für YGO Omega unter Windows x64. Stelle deinen eigenen Zufallspool zusammen.

> **Version 1.4.0**
>
> Alle 59 Decks sind spielbar. Alle 24 Casual-Decks haben jetzt eigene KI-Profile. Bei elf davon kannst du die Deckliste wählen. Für die ersten Trainingsduelle empfehlen wir die vorausgewählte Gruppe Competitive.

| Gruppe | Decks | Stand der KI |
|---|---:|---|
| Competitive | 11 | Eigene Strategien pro Deck. Die KI vergleicht mehrere Spielzüge und berücksichtigt mögliche Unterbrechungen. Auch hier sind Fehlentscheidungen möglich. |
| Rogue | 20 | Alle zehn Rogue- und zehn Contender-Decks nutzen eigene Strategien für Kombos, Zielwahl und Reaktionen. |
| Casual | 24 | Auf Fortgeschritten mit Kombos spielt jedes Deck mit einer eigenen Strategie. Alle Originallisten bleiben verfügbar. |
| Custom | 4 | Gadgets, Stun, Blackwing und Lightsworn haben eigene, separat optimierte Strategien. Die neue Tiefensuche ist auf Competitive beschränkt. |

**[Aktuellen Windows-Installer herunterladen](https://github.com/ImBesch/edison-omega-releases/releases/latest/download/Edison-Deckpool-Setup-x64.exe)** · [Versionshinweise und SHA256SUMS.txt](https://github.com/ImBesch/edison-omega-releases/releases/latest)

## Erste Partie

1. Installiere YGO Omega separat. Öffne anschließend **Edison-Deckpool-Setup-x64.exe**. Die benötigte .NET-Desktop-Laufzeit ist enthalten.
2. Starte **Edison Deckpool** im Startmenü. Die elf Competitive-Decks sind vorausgewählt. Klicke einzelne Decks oder ganze Gruppen an. Die Auswahl wird lokal gespeichert.
3. Richte in Omega unter **Local → Host** ein Edison-Duell mit Master Rule 1 und Single ein. Wähle dein Deck und füge über **AI_Custom → Add Bot** einen Platz hinzu.
4. Klicke im Deckpool auf **Zufallsbot starten**. Sobald **Verbunden** erscheint, wähle in Omega **Ready Up**. Lass das Fenster während des Duells geöffnet.

## Casual-Listen in 1.4.0

Unter **Vorgabe für Casual** wählst du **Original** oder **Optimiert, sofern verfügbar**. Neuinstallationen bevorzugen optimierte Listen. Beim Update bleibt ohne gespeicherte Vorgabe die Originalliste aktiv. Deine bisherige Deckauswahl und deine Partien bleiben erhalten.

Du kannst zum Beispiel für die ganze Gruppe **Original** wählen und nur bei Crystal Beast **Optimiert** einstellen. Mit **Automatisch** folgt das Deck wieder der Gruppenvorgabe. Unter dem Decknamen siehst du die Liste für den nächsten Start. Jedes Deck zählt bei der Auslosung einmal.

Für [elf Decks gibt es je einen Kartentausch](https://github.com/ImBesch/edison-omega-releases/releases/tag/v1.4.0). Die übrigen 13 Casual-Decks nutzen immer die Originalliste.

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
