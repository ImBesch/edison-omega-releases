# Edison Deckpool

Lokaler KI-Gegner für YGO Omega unter Windows x64. Stelle aus 59 Decks in den Gruppen Competitive, Rogue, Casual und Custom deinen eigenen Zufallspool zusammen.

**[Aktuellen Windows-Installer herunterladen](https://github.com/ImBesch/edison-omega-releases/releases/latest/download/Edison-Deckpool-Setup-x64.exe)** · [Versionshinweise und SHA256SUMS.txt](https://github.com/ImBesch/edison-omega-releases/releases/latest)

## Erste Partie

1. Installiere YGO Omega separat. Öffne anschließend **Edison-Deckpool-Setup-x64.exe**. Die benötigte .NET-Desktop-Laufzeit ist enthalten.
2. Starte **Edison Deckpool** im Startmenü. Die elf Competitive-Decks sind vorausgewählt. Klicke einzelne Decks oder ganze Gruppen an. Die Auswahl wird lokal gespeichert.
3. Richte in Omega unter **Local → Host** ein Edison-Duell mit Master Rule 1 und Single ein. Wähle dein Deck und füge über **AI_Custom → Add Bot** einen Platz hinzu.
4. Klicke im Deckpool auf **Zufallsbot starten**. Sobald **Verbunden** erscheint, wähle in Omega **Ready Up**. Lass das Fenster während des Duells geöffnet.

## Aktualisierungen

Ab Version 1.1.0 prüft die App beim Start im Hintergrund die neueste stabile Version auf GitHub. Dafür sind weder ein Konto noch Git erforderlich. Bei einer neuen Version entscheidest du, ob das Setup heruntergeladen und geöffnet werden soll. Die App prüft die Datei anhand der von GitHub gemeldeten Größe und SHA-256-Prüfsumme. Du kannst auch links auf **Updates prüfen** klicken.

Bei älteren Versionen installiere das aktuelle Setup einmal manuell über die bestehende Installation. Deine Deckauswahl bleibt erhalten.

Das Setup ist nicht mit einem Windows-Publisherzertifikat signiert. Zum manuellen Vergleich mit **SHA256SUMS.txt** kannst du im Downloadordner PowerShell verwenden.

```powershell
Get-FileHash .\Edison-Deckpool-Setup-x64.exe -Algorithm SHA256
```

Dieses Projekt ist ein unabhängiges Hilfsprogramm. YGO Omega ist separat erhältlich.
