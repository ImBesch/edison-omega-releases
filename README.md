# DuelLab for YGO Omega

Trainiere in YGO Omega gegen lokale Bots für Edison und Tengu oder baue eigene Tengu-Decks. DuelLab läuft unter Windows x64. Über **Hell** und **Dunkel** oben rechts wechselst du den Farbmodus.

**[Windows-Installer herunterladen](https://github.com/ImBesch/edison-omega-releases/releases/latest/download/DuelLab-Setup-x64.exe)** · [Versionshinweise und SHA256SUMS.txt](https://github.com/ImBesch/edison-omega-releases/releases/latest)

## Decklisten und Botwechsel

Wähle unter **Format** zwischen **Edison** und **Tengu**. Beide Formate speichern ihre Deckauswahl und Protokolle getrennt. **Liste** zeigt die Karten der jeweiligen Stufe-3-Liste mit Stückzahlen. Du kannst nach englischem Kartennamen oder Kartennummer suchen. **Deckliste kopieren** übernimmt auch bei aktiver Suche das vollständige Deck.

**Zufallsbot starten** zieht aus den angehakten Decks. Wählst du das gezogene Deck vor dem Duell ab, lost der Deckpool automatisch aus den verbleibenden Decks neu. Bei leerem Pool wähle erst wieder ein Deck aus. Änderungen an anderen Decks lassen die aktuelle Ziehung bestehen.

Warte mit **Ready Up** auf **Verbunden**. Falls Omega den Wechsel am bestehenden Platz ablehnt, entferne auf den Hinweis hin den **AI_Custom**-Platz und füge ihn neu hinzu. Die neue Ziehung bleibt vorgemerkt. Ab der ersten Spielabfrage, etwa der Startspielerwahl, ist der Gegner für das Duell festgelegt. Dann gelten die Häkchen für den nächsten Botstart.

Für eine neue Ziehung nach dem Duell den bisherigen Bot stoppen, in Omega einen frischen **AI_Custom**-Platz anlegen und den Zufallsbot erneut starten.

## Tengu · 34 Decks

Auf **Stufe 3** plant der Bot bei geeigneten Eröffnungen mögliche Folgezüge und gegnerische Antworten voraus. Er berücksichtigt öffentlich sichtbare Karten und beobachtete Spielweisen. Unbekannte Handkarten und die künftige Ziehreihenfolge kennt er dabei nicht.

Bei Fallen, Handfallen und feldweiten Effekten wägt er Ziele, Kosten und mögliche Verluste ab. Bei der Überarbeitung flossen auch gezielte Prüfungen zu Infernity, Junk Doppel und X-Saber ein. Die Änderungen wurden in nachgestellten Situationen und im Simulator geprüft. Einzelne Fehlentscheidungen bleiben möglich. Die Ergebnisse erlauben keine verlässliche Aussage über die Stärke gegen menschliche Gegner. Die Stufen 1 und 2 sowie die Decklisten bleiben unverändert.

Wähle **Tengu** im Deckpool und markiere mindestens ein Deck. Erstelle in Omega unter **Local → Host** einen Raum mit **TenguPlant**, **Master Rule 2**, **Single**, 8.000 LP und fünf Startkarten. Füge über **AI_Custom → Add Bot** einen Platz hinzu. Klicke im Deckpool auf **Zufallsbot starten** und nach dem Verbinden in Omega auf **Ready Up**.

Bei einem abweichenden Deckcode oder unerwarteten eigenen Karten bei der ersten Beobachtung in Zug 1 zeigt der Deckpool eine Warnung. Damit lässt sich nicht jede Abweichung im Duell erkennen. Prüfe die Raumeinstellungen selbst. Der Bot kann sie nicht vollständig erkennen.

## Eigene Tengu-Decks bearbeiten

Öffne **Meine Decks** und wähle eine Vorlage, ein leeres Deck oder eine lesbare CSV-Sicherung unter **Omega-Decks**. Die jüngste Sicherung kann Änderungen aus Omega verzögert enthalten. Über **Code einfügen** oder **CSV öffnen** kannst du einen Export direkt übernehmen. Den Sicherungsordner kannst du unter ⚙ ändern.

**Als Kopie bearbeiten** legt einen lokalen Entwurf an. Die Quelle bleibt erhalten. DuelLab sichert den Entwurf automatisch. **Speichern** übernimmt deine Änderungen, **Speichern unter** legt eine weitere Variante an.

Durchsuche 4.590 Karten auf Deutsch oder Englisch, markiere Favoriten und speichere Suchfilter. Linksklick fügt eine Kopie hinzu, Umschalt + Klick auf einen Treffer legt sie ins Side Deck. Rechtsklick im Deck entfernt eine Kopie. Ziehe Karten zum Verschieben und aktiviere **Kompakt**, um gleiche Karten mit ihrer Stückzahl anzuzeigen.

Der Editor prüft die Grenzen für Main, Extra und Side. Du kannst auch unvollständige Decks speichern. **Freier Modus** erlaubt nach einer Warnung den Export bei Regelverstößen. Fünf Karten mit ungeklärter historischer Omega-Fassung tragen einen Prüfhinweis. Bei 95 Karten erscheint der Effekttext auf Englisch.

Wähle **Für Omega kopieren** und danach **Import** im Omega-Deckmanager. Über den Pfeil daneben erhältst du auch eine Omega-CSV mit Name und Tags, eine YDK-Datei oder eine Textliste. Omega fasst Main und Extra im Deckcode zusammen. Ist die Zuordnung wegen unbekannter IDs unklar, verwende YDK oder die Textliste. Ob ein Deck zum Duell zugelassen wird, entscheidet Omega.

Unter **⚙ → Kartendetails** wählst du bei **Kartendesign** zwischen S10 (Standard), S11 und Anime. S10 orientiert sich am klassischen Kartenrahmen. S11 zeigt ein größeres Motiv. Die Auswahl bleibt gespeichert. Anime zeigt keine Namen oder Effekttexte auf der Karte. Die Details erscheinen separat.

Der Editor verwendet bevorzugt Motive und Rahmen aus deiner lokalen Omega-Installation. Symbole stammen aus den Omega-Ressourcen. DuelLab setzt Titel und Texte auf die Karte. Die Quelldateien bleiben unverändert. Fehlen Rahmendaten, erscheint eine vereinfachte Karte. Für fehlende Motive stehen der JPG-Cache und das optionale Nachladen über YGOPRODeck zur Verfügung. Die Deckliste wird dabei nicht übermittelt. Kartenbilder können jünger sein als die historischen Effekttexte. Unter ⚙ kannst du den Omega-Pfad auswählen und das Online-Nachladen sperren.

## Deckbuilder und Ansicht anpassen

Die Kartensuche zeigt alle Treffer beim Scrollen. Stelle die Kartengröße in Suche und Deck getrennt mit den Reglern oder Strg + Mausrad ein. Ziehe die Trennleisten, um die Bereiche anzupassen. DuelLab merkt sich die Größen und Breiten. Lange Effekte scrollst du direkt im Kartentext. Mit Mittelklick oder **Fixieren** hältst du eine Vorschau fest.

Mit **Sortieren** ordnest du Main, Extra und Side getrennt nach Kartenart, nach Stufe bzw. Rang oder alphabetisch. Strg+Z macht den Schritt rückgängig. **Statistik** zeigt Kartenarten, Stufen und Xyz-Ränge für einzelne Bereiche oder das ganze Deck. **Testhand** zieht fünf oder sechs Karten aus dem Main Deck. **Neu ziehen** verwendet wieder das vollständige Main Deck. In schmalen Fenstern liegen die drei Aktionen unter **Werkzeuge**.

Unter **⚙ → Deckbuilder** kannst du die Kartengröße im Deck automatisch anpassen lassen. Die Automatik ist zunächst aus. Bei wenig Platz kannst du weiter scrollen. Beim Ausschalten kehrt die manuelle Größe zurück. **Layout zurücksetzen** stellt Standardbreiten und Kartengrößen wieder her und schaltet die Automatik aus.

Unter Windows 11 passt sich die Titelleiste dem hellen oder dunklen DuelLab-Farbmodus an.

## Edison · 59 Decks

| Gruppe | Decks | Stand der KI |
|---|---:|---|
| Competitive | 11 | Eigene Strategien pro Deck. Die KI vergleicht mehrere Spielzüge und berücksichtigt mögliche Unterbrechungen. Auch hier sind Fehlentscheidungen möglich. |
| Rogue | 20 | Alle zehn Rogue- und zehn Contender-Decks nutzen eigene Strategien für Kombos, Zielwahl und Reaktionen. |
| Casual | 24 | Auf Fortgeschritten mit Kombos spielt jedes Deck mit einer eigenen Strategie. Die geprüften Kartentausche sind automatisch aktiv. |
| Custom | 4 | Gadgets, Stun, Blackwing und Lightsworn haben eigene, separat optimierte Strategien. Die neue Tiefensuche ist auf Competitive beschränkt. |

## Erste Edison-Partie

1. Installiere YGO Omega separat. Öffne anschließend **DuelLab-Setup-x64.exe**. Die benötigte .NET-Desktop-Laufzeit ist enthalten.
2. Starte **DuelLab for YGO Omega** im Startmenü. Die elf Competitive-Decks sind vorausgewählt. Klicke einzelne Decks oder ganze Gruppen an. Die Auswahl wird lokal gespeichert.
3. Richte in Omega unter **Local → Host** ein Edison-Duell mit Master Rule 1 und Single ein. Wähle dein Deck und füge über **AI_Custom → Add Bot** einen Platz hinzu.
4. Klicke im Deckpool auf **Zufallsbot starten**. Sobald **Verbunden** erscheint, wähle in Omega **Ready Up**. Lass das Fenster während des Duells geöffnet.

## Edison-Casual-Decks auswählen

Klicke ein Deck an, um es in deinen Pool aufzunehmen. Ein zweiter Klick entfernt es wieder. Mit **Alle** und **Keine** neben der Überschrift wählst du die ganze Gruppe an oder ab.

Jedes der 24 Decks spielt mit seinem optimierten KI-Profil. Bei [elf Decks](https://github.com/ImBesch/edison-omega-releases/releases/tag/v1.4.0) ist der geprüfte Kartentausch aktiv. Die übrigen 13 behalten ihre Kartenliste. Frühere Listenvorgaben und Ausnahmen entfallen. Deine Deckauswahl und Partien bleiben erhalten.

## Entscheidungen markieren

Mit **Protokoll** kannst du vor dem Start die lokale Aufzeichnung einschalten. **Zug markieren** merkt sich die letzte gemeldete Botentscheidung mit Zugnummer und Uhrzeit. Unter **Ordner öffnen** findest du das Protokoll und die zugehörigen Markierungen. Die Dateien können das Botdeck auch bei verborgenem Gegner verraten. Die Aufzeichnung ist standardmäßig aus. Es werden keine Protokolle hochgeladen.

## Aktualisierungen

Ab Version 1.1.0 prüft die App beim Start im Hintergrund die neueste stabile Version auf GitHub. Dafür sind weder ein Konto noch Git erforderlich. Bei einer neuen Version entscheidest du, ob das Setup heruntergeladen und geöffnet werden soll. Die App prüft die Datei anhand der von GitHub gemeldeten Größe und SHA-256-Prüfsumme. Du kannst auch links auf **Updates prüfen** klicken.

Wenn DuelLab bereits läuft, beende nach dem Duell den Bot und wähle **Updates prüfen** im Training. Nach deiner Bestätigung lädt DuelLab das Update herunter, sichert den Entwurf und schließt sich für die Installation. Das Setup wartet auf das Ende der laufenden App. Falls du den Installer manuell startest, schließe DuelLab bei Aufforderung selbst.

Bei älteren Versionen installiere das aktuelle Setup einmal manuell über die bestehende Installation. Deine Deckauswahl bleibt erhalten.

Wenn du bereits Edison Deckpool verwendest, findet dessen Updateprüfung den Installer weiterhin unter dem bisherigen Dateinamen. Das Setup aktualisiert deine vorhandene Installation.

Beim ersten Start als DuelLab werden die Daten aus den beiden bisherigen lokalen Anwendungsordnern nach `%LOCALAPPDATA%\DuelLab for YGO Omega` übernommen. Dazu gehören auch Builder-Daten und Updates. Bei gleichnamigen Dateien bleibt die vorhandene Zieldatei aktiv. Die zusätzliche Version liegt unter **Migrationskonflikte aus …** im neuen Datenordner.

Das Setup ist nicht mit einem Windows-Publisherzertifikat signiert. Zum manuellen Vergleich mit **SHA256SUMS.txt** kannst du im Downloadordner PowerShell verwenden.

```powershell
Get-FileHash .\DuelLab-Setup-x64.exe -Algorithm SHA256
```

Dieses Projekt ist ein unabhängiges Hilfsprogramm. YGO Omega ist separat erhältlich.
