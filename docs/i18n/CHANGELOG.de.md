# Änderungsprotokoll

<p align="center">
  <a href="../../CHANGELOG.md">English</a> ·
  <a href="CHANGELOG.zh-CN.md">简体中文</a> ·
  <a href="CHANGELOG.zh-TW.md">繁體中文</a> ·
  <a href="CHANGELOG.ja.md">日本語</a> ·
  <a href="CHANGELOG.ko.md">한국어</a> ·
  Deutsch ·
  <a href="CHANGELOG.es.md">Español</a> ·
  <a href="CHANGELOG.fr.md">Français</a> ·
  <a href="CHANGELOG.it.md">Italiano</a> ·
  <a href="CHANGELOG.nl.md">Nederlands</a>
</p>

Alle wichtigen Änderungen an AppPad werden in dieser Datei dokumentiert.
Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), und das Projekt folgt der [semantischen Versionierung](https://semver.org/).

> Dies ist eine Übersetzung von [CHANGELOG.md](../../CHANGELOG.md). Bei Abweichungen gilt die englische Fassung.

## v1.9.1  - 2026-12-26

### Geändert
- Workflows: Anzeige der Bildlaufleiste verbessert.
- Zwischenablage: Anzeige der Bildlaufleiste verbessert.

## v1.9.0  - 2026-12-26

### Hinzugefügt
#### Workflows
- Globale Tastenkürzel für Apps lassen sich in Workflows schnell festlegen.
- Workflows zeigen jetzt auch globale Tastenkürzel an.

## v1.8.9  - 2026-12-25

### Geändert
- Workflows: Countdown-Workflow verbessert.

## v1.8.8  - 2026-12-25

### Changed
- App-Kurzbefehle: Verhalten der Kurzbefehle verbessert.

## v1.8.7  - 2026-12-24

### Changed
- Einstellungen: Standardeinstellungen verbessert.

## v1.8.6  - 2026-12-24

### Geändert
- AppPad: Speichernutzung optimiert.

## v1.8.5  - 2026-12-21

### Geändert
- Zwischenablage: Liegt ein kopiertes Bild im Datenordner einer anderen App (z. B. WeChat) und kann nicht gelesen werden, erklärt die Vorschau jetzt, wie sich das mit dem vollständigen Festplattenzugriff beheben lässt.

### Behoben
- Zwischenablage: Der Speicherverbrauch wächst nicht mehr weiter an, wenn viele Bilder durchgesehen werden, etwa Suchergebnisse mit Text in Bildern. Er wird freigegeben, sobald das Fenster geschlossen wird.

## v1.8.4  - 2026-12-03

### Geändert
- Launchpad: Suche verbessert.

## v1.8.3  - 2026-12-01

### Geändert
- Workflows: Verbesserter Rechner, der jetzt Tausendertrennzeichen (z. B. 29,000), Eingaben in voller Breite und Währungszeichen versteht.

## v1.8.2  - 2026-11-29

### Fixed
- Launchpad: Beim Schließen mit Esc wird jetzt sanft ausgeblendet, genau wie beim Klicken auf eine leere Stelle.

## v1.8.1  - 2026-11-28

### Behoben
- Tastenkürzel: Ein Problem wurde behoben, bei dem Tastenkürzel nicht richtig funktionierten.

## v1.8.0  - 2026-11-28

### Changed
- Tastenkürzel: Das Tastenkürzel einer App öffnet jetzt genau diese Kopie, sodass verschiedene Versionen derselben App jeweils ein eigenes Kürzel haben können.

### Fixed
- Tastenkürzel: Die App-Liste und die zugewiesenen Kürzel werden jetzt sofort aktualisiert, wenn Apps installiert oder entfernt werden.
- Tastenkürzel: Kürzel werden bei mehreren installierten Versionen einer App nicht mehr vertauscht oder gehen verloren, und entfernte Apps werden korrekt als nicht gefunden angezeigt.

## v1.7.9  - 2026-11-27

### Behoben
- Launchpad: Mehrere Probleme mit Symbolen behoben. Apps, die in mehreren Versionen installiert sind, werden jetzt korrekt angezeigt.

## v1.7.8 - 2026-11-26

### Geändert
- Zwischenablage: Die Schaltfläche „Gesichert“ neben dem Suchfeld ist jetzt eine runde ⭐️-Schaltfläche ohne Text.

### Behoben
- Zwischenablage: Die Symbole für Text, Bild und Datei richten sich jetzt nach der Suche, sodass Typen ohne passende Einträge richtig abgeblendet werden, auch in „Gesichert“.

## v1.7.7 - 2026-11-25

### Changed
- Zwischenablage: Einträge unter „Gesichert“ zeigen jetzt einen Stern, sodass sich „Gesichert“ leicht vom Verlauf unterscheiden lässt.

## v1.7.6  - 2026-11-25

### Behoben
- Zwischenablage: ⌘⇧⌫ löscht einen Eintrag jetzt vollständig, auch gespeicherte, sowohl im Verlauf als auch in der Ansicht „Gespeichert“.

## v1.7.5  - 2026-11-24

### Hinzugefügt

#### Allgemein
- Panelabstand: Abstand links/rechts, oben und unten der Panels Zwischenablage und Workflows jeweils in Prozent der Panelbreite einstellbar. Das Layout passt sich so der Bildschirmgröße an und wirkt auch auf Displays mit niedriger Auflösung ausgewogen.

### Geändert
- Zwischenablage / Workflows: Liste und Vorschau folgen jetzt den abgerundeten unteren Ecken des Panels.

## v1.7.4  - 2026-11-23

### Behoben
- Launchpad: Ein Klick auf eine leere Fläche direkt nach dem Ablegen eines Symbols funktioniert jetzt sofort, ohne zu warten, bis das Symbol an seinem Platz ist.
- Launchpad: Im Bearbeitungsmodus wachsen und schrumpfen die Löschen-Symbole jetzt beim Öffnen und Schließen eines Ordners gemeinsam mit den Symbolen.

## v1.7.3  - 2026-11-16

### Fixed
- Einstellungen: Beim Scrollen mit dem Mausrad über der Seitenleiste folgt die Markierung jetzt der angezeigten Seite.

## v1.7.2

### Behoben
- Workflows: Beginnt eine Eingabe mit einem Anführungszeichen, wird an die Websuche jetzt nur der Text nach dem ersten Anführungszeichen übergeben.

## v1.7.1

### Geändert
- Einstellungen: Das Layout des Einstellungsfensters wurde für ein einheitlicheres Erscheinungsbild überarbeitet.

## v1.7.0

### Geändert
- OCR: Schnellere und flüssigere Texterkennung.

## v1.6.9

### Added

#### Workbench
- Wenn die Workflow-Suche keine Treffer liefert, werden jetzt eine App-Markt-Kategorie und die App-Markt-Website angeboten.

### Changed
- Zwischenablage: Die Anzeige gespeicherter Zwischenablage-Einträge wurde verbessert.

### Fixed
- Einstellungen: Ein Problem mit dem Avatar-Cache im Konto wurde behoben.

## v1.6.8

### Hinzugefügt

#### Fenster
- Fenstergröße auf das obere linke, untere linke, obere rechte oder untere rechte Viertel des Bildschirms ändern.

#### Workflows
- Workflows können jetzt Apps steuern: ausblenden, öffnen, beenden und die Fenstergröße festlegen.

## v1.6.7

### Fixed
- Launchpad: Das Flackern des Docks beim Verschieben von Symbolen wurde behoben.

## v1.6.6

### Geändert
- Launchpad: Die Vier-Finger-Zusammenziehgeste wurde verbessert und reagiert nun flüssiger und präziser.

## v1.6.5

### Geändert
- Launchpad: Das Öffnen mit der Vier-Finger-Pinch-Geste ist schneller und flüssiger.
- Launchpad: Öffnet mit dem Hintergrundbild als Hintergrund schneller.

### Behoben
- Launchpad: Kurzes Ruckeln beim Öffnen per Pinch-Geste direkt nach dem Start oder nach dem Wechsel auf einen anderen Bildschirm behoben.

## v1.6.4

### Geändert
- Konto: Nach einem Netzwerkausfall versucht AppPad es im Hintergrund mehrere Stunden lang erneut, sodass Anmeldung und Lizenz sich von selbst wiederherstellen.

## v1.6.3

### Geändert
- Konto: Du bleibst zuverlässig angemeldet; kurze Netzwerk- oder Serverprobleme melden dich nicht mehr ab.

### Behoben
- Konto: AppPad konnte dich im Hintergrund unbemerkt abmelden.

## v1.6.2

### Geändert
- Launchpad: Das Öffnen per Vier-Finger-Geste läuft flüssiger, auch nach längerer Nichtnutzung.
- Launchpad: Öffnet schneller nach dem Wechsel auf einen anderen Bildschirm.

### Behoben
- Launchpad: Das erste Öffnen nach dem Wechsel zwischen hellem und dunklem Erscheinungsbild stockt nicht mehr.

## v1.6.1

### Geändert
- Launchpad: Blättern zwischen Seiten und das Öffnen per Vier-Finger-Geste laufen flüssiger.

### Behoben
- Launchpad: Das erste Blättern zu jeder Seite nach dem Öffnen ruckelt nicht mehr.

## v1.6.0

### Geändert
- Zwischenablage: Die Filter für Text, Bilder und Dateien bleiben immer sichtbar. Typen, für die die ausgewählten Apps keine Einträge haben, werden blass angezeigt und lassen sich trotzdem anklicken (die Liste ist dann einfach leer).
- Zwischenablage: Beim Auswählen von Apps oder Typen werden die anderen nicht mehr blass; die Auswahl wird nur noch durch die Hervorhebung angezeigt.
- Zwischenablage: Gedrückt gehaltenes ⌘ zeigt keine Zahlen-Badges mehr in der Liste; die Hinweise ⌘1–⌘0 bleiben wie bisher.

### Behoben
- Zwischenablage: Die Filterleiste springt beim Wechseln der Apps nicht mehr hin und her.

## v1.5.9

### Geändert
- Workflows: Skripte laufen in einer strengeren Sandbox und können Apps, Dateien und Links nicht mehr selbst öffnen oder Kurzbefehle ausführen. Verwende für Links einen Schritt „URL öffnen“ und für Kurzbefehle einen Schritt „Kurzbefehl“.
- Workflows: Schritte „URL öffnen“ öffnen keine Dateien mehr und führen keine Kurzbefehle mehr aus; alle anderen Links funktionieren wie bisher.
- Workflows: Skripte können keine anderen Apps steuern (macOS erlaubt das nicht) und fragen daher nicht mehr nach Automation-Zugriff.
- Workflows: Von KI-Assistenten geschriebene Workflows halten sich an diese Regeln.

### Behoben
- Workflows: AppleScript-Schritte ließen sich nicht ausführen, selbst ganz einfache.
- Workflows: Manche Shell-Skripte, die mehrzeiligen Text schreiben, ließen sich nicht ausführen.

### Hinweis
- Wenn einer deiner eigenen Workflows in einem Skript Apps oder Links öffnet oder einen Kurzbefehl ausführt, ersetze diesen Teil durch einen Schritt „URL öffnen“ oder „Kurzbefehl“.

## v1.5.8

### Geändert
- Backup: Integrierte Workflows werden nicht mehr gesichert und beim Wiederherstellen übersprungen; sie kommen immer mit der App.

### Behoben
- Workflows: Die integrierten Workflows zum Hinzufügen/Entfernen in Claude Desktop erscheinen nach einem Update nicht mehr doppelt.
- Backup: Das Wiederherstellen eines älteren Backups fügt veraltete integrierte Workflows nicht mehr als Drittanbieter-Workflows hinzu.

### Hinweis
- Der Ein/Aus-Status und die Panel-Kurzbefehle integrierter Workflows werden nicht mehr aus Backups wiederhergestellt.

## v1.5.7

### Behoben
- Launchpad: Das erste Öffnen eines Ordners nach dem Start ruckelt nicht mehr; Ordner öffnen sich sofort flüssig.

## v1.5.6

### Hinzugefügt

#### Launchpad
- Mit gedrückter linker Maustaste auf einer freien Fläche ziehen, um umzublättern; Drücken und Ziehen auf dem Trackpad funktioniert ebenso. Ordner und Suchergebnisse lassen sich genauso blättern.

### Geändert
- Launchpad: Das Mausrad nach unten blättert jetzt zur nächsten Seite, unabhängig von der Systemeinstellung für natürliches Scrollen; der neue Schalter „Natürliches Blättern mit dem Mausrad“ unter „Schnelles Blättern“ (standardmäßig aus) kehrt die Richtung um.
- Einstellungen: „Schnelles Blättern mit dem Trackpad“ heißt jetzt „Schnelles Blättern“ und beschleunigt auch das Blättern mit dem Mausrad: Weiterdrehen blättert über mehrere Seiten.

### Behoben
- Launchpad: Mäuse mit sanftem Scrollen konnten mit dem Mausrad nicht umblättern.

## v1.5.5

### Hinzugefügt

#### Workflow-Markt
- Workflows aus dem Workflow-Markt auf youmindhub.com mit einem Klick installieren. Vor dem Hinzufügen zeigt AppPad, was der Workflow tut und welche Berechtigungen er braucht.
- Einstellungen › Workflows hat ein neues Banner, das den Workflow-Markt öffnet, mit einem Link zum Veröffentlichen eigener Workflows.

### Geändert
- Workflows: Workflows aus dem Workflow-Markt sind mit „Workflow-Markt“ und ihrem Autor gekennzeichnet.
- Workflows: „Workflow-Updates prüfen“ aktualisiert auch Workflows aus dem Workflow-Markt und meldet, wenn einer dort nicht mehr verfügbar ist.

### Hinweis
- Installationslinks der alten Workflow-Markt-Seite funktionieren nicht mehr. Öffne den Workflow erneut auf youmindhub.com.

## v1.5.4

### Hinzugefügt

#### Workflows
- Neuer integrierter Workflow „Systemeinstellungen öffnen“: Gib „system displays“ ein, um direkt zu diesem Bereich zu springen; ohne Bereich öffnen sich die Systemeinstellungen.
- Gib einen Bereichsnamen wie „display“ oder „wlan“ ein, und passende Bereiche der Systemeinstellungen erscheinen als eigene Zeilen; mit Return öffnen.
- Bereichsnamen funktionieren in allen Sprachen von AppPad, auch Bereiche unter Datenschutz & Sicherheit wie Kamera, Mikrofon und Bildschirmaufnahme.

## v1.5.3

### Geändert
- Über: Der Link zur offiziellen Website verweist jetzt auf die neue Adresse.

## v1.5.2

### Geändert
- Updates: Im Fenster „Aktuell“ blendet die OK-Beschriftung während des Countdowns sanft aus und ist in jeder Sprache verschwunden, bevor die schrumpfende Taste sie erreicht.

## v1.5.1

### Geändert
- KI-Assistenten: Von KI geschriebene Skript-Workflows nutzen jetzt die Standard-Shell des Mac und laufen dadurch zuverlässiger.
- Updates: Im Fenster „Auf dem neuesten Stand“ schrumpft die Beschriftung der OK-Taste während des Countdowns jetzt zusammen mit der Taste.

### Behoben
- KI-Assistenten: Das Scrollen im Prüfdialog beim Speichern eines Workflows durch die KI ruckelt nicht mehr.

## v1.5.0

### Geändert
- Einstellungen: „Schnelles Blättern“ ist von „Allgemein“ in den Tab „AppPad“ umgezogen, in einen eigenen Abschnitt „Schnelles Blättern mit dem Trackpad“.

### Behoben
- Launchpad: Apps, deren Kennung sich mit jeder Version ändert (z. B. SEGGER J-Link), bleiben nach einem Update in ihren Ordnern, statt sich über die Seiten zu verteilen.
- Backup: Beim Wiederherstellen wird der erkannte Text von Bildern in der Zwischenablage mit zurückgeholt, sodass die Suche weiterhin Text in Bildern findet. Bilder aus älteren Backups werden direkt nach der Wiederherstellung erkannt.

## v1.4.9

### Geändert
- Zwischenablage: Filtersymbole blenden jetzt beim Klicken sanft ein und aus und gleiten an ihren Platz.
- Willkommensanleitung: Die Seite zu App-Kurzbefehlen zeigt jetzt den Finder mit ⌃⌘E als Beispiel.

## v1.4.8

### Hinzugefügt

#### Zwischenablage
- Nach Typ filtern: Text, Bilder oder Dateien, über die Tasten neben „Gesichert“ oder ⌃1 / ⌃2 / ⌃3.
- Text in Bildern wird auf diesem Mac erkannt, daher findet die Suche auch Text in Bildschirmfotos. Der erkannte Text erscheint unter der Bildvorschau und kann ausgewählt und kopiert werden. Abschaltbar unter Einstellungen › Zwischenablage.

### Geändert
- Zwischenablage: Ist in der Vorschau Text ausgewählt, kopiert ⌘C nur die Auswahl und das Fenster bleibt offen.
- Zwischenablage: Als JPEG, HEIC, GIF oder WebP kopierte Bilder werden jetzt ebenfalls erfasst.

### Behoben
- Zwischenablage: Aus WeChat kopierte Bilder wurden nicht erfasst.

### Hinweis
- Vorhandene Bilder werden nach dem Update nach und nach im Hintergrund erkannt.

## v1.4.7

### Geändert
- Account: Der Name dieses Macs ist jetzt standardmäßig das Mac-Modell (z. B. MacBook Pro 16); zum Umbenennen doppelklicken, mit Klick außerhalb oder Return sichern.
- Account: E-Mail und Open ID lassen sich jetzt auswählen und per Rechtsklick kopieren.

### Behoben
- Account: Das Account-Symbol in der Seitenleiste der Einstellungen wird beim Auswählen nicht mehr zu einem vollflächig blauen Kreis.
- Account: Die Taste „Geräte verwalten …“ ist jetzt vertikal an ihrer Zeile ausgerichtet.

## v1.4.6

### Geändert
- Updates: Ein geladenes Update startet AppPad nicht mehr neu, solange das Anmeldefenster geöffnet ist.

### Behoben
- Updates: AppPad lässt sich jetzt auch abgemeldet aktualisieren. „Nach Updates suchen …“ (⌘U) steht in der Menüleiste und im Anmeldefenster, sodass ein Serverproblem, das die Anmeldung verhindert, trotzdem per Update behoben werden kann.

## v1.4.5

### Behoben
- Konto: Der Fehler „Der Lizenzschlüssel fehlt in diesem Build“ nach der Anmeldung wurde behoben.

## v1.4.4

### Hinzugefügt

#### Konto
- Anmeldung mit deinem YouMindHub-Konto unter Einstellungen › Konto.
- Kostenlose Testphase beim ersten Start; danach Kauf zur weiteren Nutzung von AppPad.

### Hinweis
- AppPad ist jetzt eine kostenpflichtige App für 4,99 $.

## v1.4.3

### Hinzugefügt

#### Zwischenablage
- Mit ⌥1–8 nach der passenden App filtern; mit ⌘-Klick oder ⌘⌥1–8 nach mehreren Apps gleichzeitig. Halte ⌥ gedrückt, um die Nummern zu sehen. Bis zu 8 App-Filter werden angezeigt.

### Behoben
- Launchpad: Ordner ruckeln beim ersten Öffnen nach dem Start oder nach längerer Inaktivität nicht mehr.

## v1.4.2

### Hinzugefügt

#### Einstellungen
- Neuer Tab „Spenden“ über „Über“: AppPad per WeChat-QR-Code unterstützen.

## v1.4.1

### Hinzugefügt

#### Workflows
- Ohne Treffer bietet das Panel jetzt anpassbare Zeilen an: standardmäßig 10, bis zu 15. Wähle für jede Zeile eine Kategorie und eine Website, ziehe zum Neuordnen, entferne mit −.
- 14 Kategorien (KI, Websuche, Shopping, Soziale Netzwerke, Fachliteratur, Videos, Musik, Karten & Reisen, Übersetzung, Nachrichten u. a.) mit beliebten globalen und regionalen Websites sowie eigenen URLs.
- Jede Zeile zeigt das Symbol der jeweiligen Website.

### Geändert
- Workflows: Die Liste ersetzt die festen Zeilen für Websuche / KI fragen; deine bisherige Auswahl bleibt erhalten.

### Hinweis
- Website-Symbole werden einmalig von der jeweiligen Website geladen und auf deinem Mac zwischengespeichert.

## v1.4.0

### Added

#### Workflows
- Wenn nichts passt, bietet das Panel die Zeilen „KI fragen“ und „Websuche“ mit dem gesamten eingegebenen Text an; ↩ oder Tab öffnet die ausgewählte Zeile (standardmäßig KI zuerst).
- Eine Webadresse wie apple.com zeigt oben eine angeheftete Zeile „Website öffnen“.
- Die Websuche verwendet standardmäßig die Suchmaschine des Browsers (Safari, Chrome, Edge, Brave, Firefox u. a.).

#### Einstellungen
- Workflows › Wenn nichts passt: Browser, Suchmaschine, KI (ChatGPT, ChatGPT Search, Google AI Mode, Perplexity, Claude, Grok, Copilot, Le Chat, 秘塔 AI 搜索) oder eigene URL wählen sowie festlegen, welche Zeile zuerst kommt.

### Note
- Claude, Grok und Copilot fügen die Frage nur ein; sende sie selbst auf der Seite ab. Gemini unterstützt keine Links, verwende stattdessen Google AI Mode.

## v1.3.9

### Changed
- Launchpad: Beim Ablegen eines Symbols wird nicht mehr die ganze Seite neu aufgebaut, Verschieben und Gruppieren bleiben flüssig.

### Fixed
- Launchpad: Ein weiteres Symbol lässt sich jetzt aufnehmen, während das vorherige noch animiert wird – ohne Flackern oder Hängenbleiben.
- Launchpad: Ein Ordner öffnet sich jetzt sofort, wenn er direkt nach dem Ablegen einer App angeklickt wird.
- Launchpad: Symbole, die noch an ihren Platz gleiten, lassen sich dort anklicken und ziehen, wo sie gerade angezeigt werden.

## v1.3.8

### Added

#### Workflows
- Ausführen-Taste (⌘S) im Workflow-Fenster: führt den ausgewählten Workflow aus, lässt das Fenster offen und zeigt das Ergebnis unter „Letzte Ausführung“.
- Integrierte Workflows lassen sich jetzt in den Einstellungen ansehen (schreibgeschützt).

### Changed
- Workflows: Fehlt ein erforderliches Argument, wird der Hinweis beim Ausführen mit einem Warnsymbol markiert und kurz geschüttelt.

### Fixed
- Launchpad: Das Layout wird nicht mehr gelöscht, wenn ein .pkg-Update oder eine Neuinstallation länger dauert.

## v1.3.7

### Changed
- Gesicherte Clips: Das Namensfeld reicht jetzt bis zum Datum, der Inhalt ist am Namen ausgerichtet; in „Inhalt bearbeiten“ sind Titel und Name am Text ausgerichtet.

### Fixed
- Einstellungen: Das Einstellungsfenster kommt jetzt nach vorne, wenn es aus Launchpad, Workflows, Zwischenablage oder der Menüleiste geöffnet wird.
- Gesicherte Clips: ⌘Q und „AppPad beenden“ funktionieren jetzt auch, während „Inhalt bearbeiten“ oder eine Bestätigung geöffnet ist.

## v1.3.6

### Added

#### Einstellungen
- Neuer Schalter „Pfeile zum Wechseln der Bereiche anzeigen“ unter Allgemein: blendet die Pfeile ← / → neben den Titeln von Zwischenablage und Workflows ein oder aus. ⌘⇧K / ⌘⇧J wechseln weiterhin die Bereiche.
- Neuer Schalter „Tastenkurzbefehl-Hinweise anzeigen“ unter Allgemein: blendet die Hinweiszeile unter den Titeln von Zwischenablage und Workflows ein oder aus. Wenn deaktiviert, steht der Titel auf einer Linie mit dem Suchfeld.
- Beide sind standardmäßig aktiviert.

## v1.3.5

### Added

#### Launchpad
- Optionaler Tastaturkurzbefehl zum Öffnen von Launchpad (standardmäßig ⌥Leertaste, standardmäßig aus): Erneut drücken schließt es. Einschalten und ändern unter Einstellungen › AppPad › Mit Kurzbefehl öffnen; eingeschaltet erscheint er auch im Menüleistenmenü.

#### Willkommensanleitung
- Auf der Seite zur Zusammenzieh-Geste lassen sich jetzt der Launchpad-Kurzbefehl einschalten und eine aktive Ecke für Launchpad wählen.

### Changed
- Backup: Backups der Kurzbefehle enthalten jetzt auch den Launchpad-Kurzbefehl.

## v1.3.4

### Added

#### Launchpad
- Schnelles Blättern (Einstellungen › Allgemein, standardmäßig aus): Schon ein kurzes Wischen mit zwei Fingern blättert um, und ein Wischen kann mehrere Seiten weiterblättern. Wischen nach oben/unten folgt den Fingern genauso.
- Bei aktivem schnellem Blättern lassen sich die Seiten durch Ziehen an den Seitenpunkten stufenlos verschieben; beim Loslassen rastet die nächste Seite ein. Funktioniert auch in Ordnern.

### Changed
- Launchpad: Das nächste Symbol lässt sich schon ziehen, während das vorherige noch an seinen Platz fliegt (z. B. in einen Ordner) – kein Warten mehr auf das Ende der Animation.

## v1.3.3

### Added

#### Aktive Ecken
- Neue aktive Ecken unter Einstellungen › AppPad: Jede Bildschirmecke kann AppPad, Workflows oder die Zwischenablage öffnen oder eine macOS-Aktion ausführen (Mission Control, Programmfenster, Schreibtisch, Mitteilungszentrale, Schnellnotiz, Bildschirmschoner, Bildschirm-Ruhezustand, Bildschirm sperren).
- Halte beim Auswählen einer Aktion ⌘, ⌥, ⌃ oder ⇧ (auch kombiniert) gedrückt, damit die Ecke nur bei gedrückten Tasten reagiert – wie bei macOS.

### Note
- Mitteilungszentrale und Schnellnotiz benötigen die Berechtigung für Bedienungshilfen.
- Ist eine Ecke auch in den aktiven Ecken von macOS belegt, wird beides ausgeführt; AppPad zeigt dann einen Hinweis mit Link zu den Systemeinstellungen.

## v1.3.2

### Added

#### Workflows
- Neue integrierte Aktion „Terminal-Befehl vorausfüllen“: öffnet das Terminal in einem gewählten Ordner mit einem Befehl in der Eingabezeile. Nichts wird ausgeführt, bis du den Zeilenschalter drückst. `{{input}}` wird durch das Argument ersetzt.

### Changed
- Workflows: „Homebrew installieren“ füllt den offiziellen Installationsbefehl jetzt nur im Terminal vor; drücke den Zeilenschalter, um zu starten.
- Workflows: Bevor ein Skript eine andere App steuert, fragt AppPad zuerst macOS um Erlaubnis, sodass die App unter „Datenschutz & Sicherheit › Automation“ erscheint. Wird der Zugriff verweigert, stoppt der Workflow mit einer klaren Meldung.
- KI-Assistenten: KI kann Workflows schreiben, die Terminal-Befehle vorausfüllen; auch die Homebrew-Installation per KI füllt den Befehl nur vor.

### Note
- Fragt das Terminal beim Schließen des Fensters, ob laufende Prozesse beendet werden sollen, füge `zsh` in den Terminal-Einstellungen (Profile › Shell › Vor dem Schließen fragen) zu den ignorierten Prozessen hinzu.

## v1.3.1

### Added

#### Workflows
- Neuer integrierter Workflow „App Store durchsuchen“: `mas` oder `appstore` gefolgt von Suchbegriffen öffnet die Ergebnisse direkt im App Store.

### Fixed
- Workflow-Panel: ⌘1–⌘0 auf einem Workflow mit Argument wählt ihn jetzt aus und trägt seinen Namen ein, bereit für das Argument, statt nichts zu tun.

## v1.3.0

### Fixed
- Zwischenablage: In AppPad kopierte Rechnerergebnisse zeigen jetzt das AppPad-Symbol als Quell-App statt eines leeren Platzhalters.

## v1.2.9

### Added

#### Workflows
- Jeder Workflow zeigt seine Herkunft: Integriert (grün), Eigene (blau, von dir geschrieben oder von einem KI-Assistenten gespeichert) oder Drittanbieter (orange, mit der Website, von der er stammt, oder „Importierte Datei“).
- Das Workflow-Fenster markiert Drittanbieter-Zeilen mit einem orangefarbenen Symbol; die Vorschau zeigt den vollständigen Link und den Importzeitpunkt.
- Berechtigungsabfragen zeigen die Herkunft des Workflows, Ausführungsbestätigungen bei Drittanbieter-Workflows.

### Changed
- Workflows: Werden Schritte oder Berechtigungen eines integrierten oder Drittanbieter-Workflows geändert, wird er als „Bearbeitet“ markiert; ein Drittanbieter-Workflow bleibt auch nach dem Bearbeiten Drittanbieter.
- Workflows: Wird ein Workflow durch einen aus einer anderen Quelle ersetzt, fragt AppPad erneut nach seinen Berechtigungen.

### Fixed
- Workflows: Importierte Workflows konnten integrierte über deren ID ersetzen; sie werden jetzt übersprungen.
- Backup: Beim Wiederherstellen werden integrierte Workflows nicht mehr überschrieben; nur Ein/Aus-Status und Fensterkurzbefehl werden übernommen.

### Note
- Nicht integrierte Workflows, die vor dieser Version hinzugefügt wurden, erscheinen als „Eigene“, da ihre Herkunft nicht gespeichert war.

## v1.2.8

### Added

#### KI-Assistenten
- KI-Assistenten können Apps mit Homebrew suchen, installieren und deinstallieren. Installiert werden nur Apps aus dem offiziellen Homebrew-Katalog, die von Apple notarisiert sind (Befehlszeilenwerkzeuge nur aus der App selbst); nach der Installation wird jede App erneut geprüft.
- Jede Installation und Deinstallation fragt vorher nach deiner Bestätigung. Du kannst das unter Einstellungen › KI-Assistenten ausschalten; eine Warnung listet dann die Risiken auf.
- Fehlt Homebrew, bietet AppPad an, das Terminal mit dem offiziellen Installationsbefehl zu öffnen.

#### Workflows
- Neuer integrierter Workflow „Homebrew installieren“.

### Changed
- KI-Assistenten: Von der KI ausgelöste Bestätigungen (Installieren, Deinstallieren, Workflows sichern, Ausführen, Berechtigungen) erscheinen jetzt im Vordergrund, ohne andere AppPad-Fenster nach vorne zu holen.

### Note
- Mit Homebrew deinstallierte Apps werden sofort gelöscht, nicht in den Papierkorb gelegt.
- Formeln und Taps von Drittanbietern werden nicht unterstützt. Homebrew wird nur in /opt/homebrew und /usr/local erkannt.

## v1.2.7

### Added

#### Menüleiste
- „Nach Updates suchen …“ hat jetzt den Kurzbefehl ⌘U.

### Fixed
- Menüleiste: Globale Kurzbefehle (Workflows, Zwischenablage, App- und Fensterkurzbefehle) schließen bei geöffnetem Menü dieses jetzt sofort und werden direkt ausgeführt, statt erst nach dem Schließen des Menüs.
- Menüleiste: Das Öffnen der Einstellungen mit ⌘, aus dem Menü, während Workflows oder die Zwischenablage geöffnet sind, macht den Panel-Hintergrund nicht mehr kurz transparent.

## v1.2.6

### Fixed
- Launchpad: Das Ändern der Zeilen- oder Spaltenanzahl ordnet nicht mehr alle Seiten neu an. Wird das Raster größer, holen sich nur zuvor volle Seiten Symbole vom Anfang der nächsten Seite, nicht volle Seiten bleiben unverändert; wird es kleiner, rücken Symbole, die nicht mehr passen, an den Anfang der nächsten Seite.

## v1.2.5

### Changed
- Launchpad: Apps, die noch aus dem App Store geladen werden, zeigen ihr Symbol jetzt mit 70 % Deckkraft und sind dadurch besser zu erkennen.

### Fixed
- Launchpad: Nach Abschluss eines App-Store-Downloads erschien kurz eine leere, gestrichelte Kachel vor dem App-Symbol. Das Symbol wechselt jetzt direkt.
- Launchpad: Frisch per Homebrew installierte oder in „Programme“ gezogene Apps zeigen nicht mehr zuerst das allgemeine App-Symbol.

## v1.2.4

### Added

#### KI-Assistenten (MCP)
- Claude Desktop mit einem Klick einrichten: Die Tasten „Zu Claude Desktop hinzufügen“ und „Aus Claude Desktop entfernen“ zeigen den aktuellen Status (Hinzugefügt / Nicht hinzugefügt / Nicht installiert). Geändert wird nur der eigene Eintrag von AppPad in claude_desktop_config.json; deine anderen MCP-Server bleiben unverändert.
- Wurde AppPad nach dem Hinzufügen verschoben, zeigt der Status das an und „Zu Claude Desktop hinzufügen“ aktualisiert den Pfad.

#### Workflows
- Neue integrierte Workflows „AppPad zu Claude Desktop hinzufügen“ und „AppPad aus Claude Desktop entfernen“. Gib im Workflow-Fenster „claude“ oder „mcp“ ein, um sie zu finden.

#### Willkommensanleitung
- Die KI-Seite hat jetzt dieselben Tasten zum Hinzufügen und Entfernen für Claude Desktop.

### Note
- Starte Claude Desktop nach dem Hinzufügen oder Entfernen neu, damit die Änderung wirkt.
- Ist Claude Desktop nicht installiert, wird nichts hinzugefügt und AppPad weist dich darauf hin.
- Vor jeder Änderung wird die vorherige Datei daneben als claude_desktop_config.json.apppad-backup gesichert.

## v1.2.3

### Fixed
- Zwischenablage: Gespeicherte Einträge werden jetzt wie der Verlauf nach der letzten Verwendung sortiert. Ein Eintrag rückt nach dem Einsetzen oder Kopieren nach oben, statt in der Reihenfolge des Speicherns zu bleiben.

## v1.2.2

### Changed
- Workflow-Panel: „Letzte Ausführung“ in der Vorschau zeigt jetzt ein Statussymbol im Stil der Argumentprüfung, nur eine Stufe heller: grünes ✓ für erfolgreich, rotes ✕ für fehlgeschlagen, graues – für abgebrochen, mit passender Textfarbe – so erkennst du das letzte Ergebnis auf einen Blick.
- Workflow-Panel: Eine abgebrochene Ausführung wird nicht mehr wie ein Fehler rot angezeigt.

## v1.2.1

### Changed
- Launchpad: Drag-and-drop zwischen Apps und Ordnern wurde optimiert.

### Fixed
- Einstellungen: Es wurde ein Problem behoben, bei dem sich das Einstellungsfenster beim Öffnen mit anderen Fenstern überlappte.

## v1.2.0

### Changed
- Launchpad: Beim Klick auf eine App schließt sich Launchpad jetzt mit derselben Zoom- und Ausblendanimation wie beim Klick auf eine leere Stelle, statt sofort zu verschwinden.

## v1.1.9

### Hinzugefügt
- Launchpad: App-Symbole zeigen jetzt dieselben roten Kennzeichen wie das Dock (ungelesene Anzahl, Updates). Ordner zeigen die Summe der Kennzeichen ihrer Apps oder einen roten Punkt, wenn die Apps darin nur Text-Kennzeichen haben.
- Einstellungen › Allgemein: neuer Schalter „App-Kennzeichen anzeigen“, standardmäßig aktiviert. Die Kennzeichen werden aus dem Dock gelesen und benötigen die Berechtigung für Bedienungshilfen; ohne sie zeigt der Schalter einen Hinweis mit einer Taste, die die Systemeinstellungen öffnet.

## v1.1.8

### Geändert
- Erscheinungsbild: Tastenformen und Schalterfarben überarbeitet.
- Kurzbefehle: Leistung der Kurzbefehlliste verbessert.
- Gesicherte Clips: Umgang mit doppelten Einträgen der Zwischenablage geändert.

### Behoben
- Ein Problem beim Einstellen der Breite der linken Seite wurde behoben.

## v1.1.7

### Geändert
- Erscheinungsbild: Alle Schalter sind jetzt grün, und alle Tasten haben dieselbe Pillenform.
- Deinstallation: Bestätigungsseite zum Löschen überarbeitet.

## v1.1.6

### Hinzugefügt

#### Willkommensanleitung
- Beim ersten Start öffnet AppPad jetzt eine Willkommensanleitung statt des Launchpads: eine kurze Tour durch die Funktionen, gefolgt von einigen Einrichtungsschritten. Jeder Schritt kann übersprungen werden, und Esc oder ⌘W schließt die Anleitung.
- Vier-Finger-Zusammenziehen: ein- oder ausschalten, sehen, welche macOS-Gesten in welcher Reihenfolge deaktiviert werden müssen, und die Trackpad-Einstellungen mit einem Klick öffnen.
- Zwischenablage: Verlauf ein- oder ausschalten, die Kurzbefehle und die nützlichsten Tasten (⌘1–⌘0, ⌘S, ⌘↩) sehen und erfahren, wie ein Klick auf ein App-Symbol nur das zeigt, was aus dieser App kopiert wurde.
- ⌘Space für Workflows: den Spotlight-Kurzbefehl mit einem Klick deaktivieren. Die Änderung wirkt sofort, ohne Abmelden, und lässt sich auf derselben Seite rückgängig machen. Kann sie nicht automatisch vorgenommen werden, verweist die Anleitung auf die Tastatureinstellungen.
- App-Kurzbefehle: mit einem Klick Safari den Kurzbefehl ⌃⌘J zuweisen und ausprobieren, weitere dann unter Einstellungen › App-Kurzbefehle hinzufügen.
- KI schreibt Workflows: KI-Assistenten (MCP) aktivieren, die Einrichtung für Claude Code oder andere Clients kopieren und Beispiel-Prompts ausprobieren. Jeder von der KI geschriebene Workflow braucht weiterhin deine Zustimmung.
- Berechtigungen und Start: Bedienungshilfen erlauben (nötig zum Einsetzen und für die Fenstersteuerung) und „Beim Anmelden starten“ aktivieren, jeweils mit Live-Status.
- Die letzte Seite listet die Kurzbefehle für Launchpad, Zwischenablage, gesicherte Einträge und Workflows; „AppPad öffnen“ führt direkt zum Launchpad.
- Mit zwei Fingern nach links oder rechts streichen oder auf die Punkte unten klicken bzw. daran entlangziehen, um zwischen den Seiten zu wechseln.
- Die Anleitung lässt sich jederzeit über Einstellungen › Über › Willkommensanleitung anzeigen … erneut öffnen.

### Geändert
- Die Willkommensanleitung ersetzt die bisherigen einmaligen Hinweise zum Zusammenziehen und zu Spotlight. Wenn du diese Hinweise bereits gesehen hast, öffnet sich die Anleitung nicht von selbst.
- Automatische Updates warten, bis die Willkommensanleitung geschlossen ist.

## v1.1.5

### Geändert
- Launchpad: Klicke jederzeit auf den Namen eines Ordners, um ihn umzubenennen – nicht nur im Bearbeitungsmodus.

### Behoben
- Launchpad: Der Name eines Ordners verschiebt sich nach dem Umbenennen mit ↩ nicht mehr nach links.

## v1.1.4

### Behoben
- Behoben: Neu installierte Apps (z. B. über Homebrew) konnten ein leeres Symbol anzeigen, bis AppPad neu gestartet wurde.

## v1.1.3

### Hinzugefügt
- Launchpad: Apps, die gerade aus dem App Store geladen werden, erscheinen sofort – abgedunkelt mit Fortschrittsbalken – und werden nach der Installation normal angezeigt.
- Launchpad: Beim Löschen einer App erscheint ein Fortschrittsbalken unter ihrem Symbol; das Symbol verschwindet, sobald der Vorgang abgeschlossen ist.

### Geändert
- Deinstallation: App-Einstellungen und -Daten in den Sandbox-Containern bleiben erhalten, wie beim Löschen im Finder, sodass eine erneute Installation sie wiederherstellt.

### Behoben
- Deinstallation: Apps aus dem App Store und andere Apps im Besitz des Systems können wieder gelöscht werden (der Finder fragt nach deinem Passwort oder Touch ID). Restdateien in `/Library` werden auf dieselbe Weise entfernt.
- Deinstallation: Noch laufende Widgets und Erweiterungen der App verhindern das Löschen nicht mehr.

## v1.1.2

### Geändert
- Launchpad: Das Öffnen und Schließen eines Ordners per Klick ist jetzt zuverlässiger.

## v1.1.1

### Geändert
- Updates: Die Update-Meldung zählt jetzt herunter und schließt sich von selbst, wenn die Zeit abgelaufen ist.

## v1.1.0

### Geändert
- Launchpad: Das Öffnen und Schließen eines Ordners ist jetzt flüssiger und reagiert schneller, da während der Animation pro Bild weniger Arbeit anfällt.

## v1.0.9

### Hinzugefügt

#### Launchpad
- Die Suche findet jetzt auch Ordner nach Namen, einschließlich Pinyin und Anfangsbuchstaben, genau wie Apps.
- Mit `|` oder `||` nach mehreren Dingen gleichzeitig suchen, z. B. zeigt `WeChat | Social` die App und den Ordner zusammen an, sodass du die App direkt in den Ordner ziehen kannst.

### Geändert
- AppPad unterstützt jetzt macOS 15 Sequoia und neuer (bisher macOS 26 Tahoe oder neuer). Liquid-Glass-Steuerelemente sind weiterhin ab macOS 26 verfügbar.

## v1.0.8

### Hinzugefügt

#### Launchpad
- Beim Deinstallieren einer mit Homebrew (`brew install --cask`) installierten App wird sie jetzt auch aus Homebrew entfernt: Nachdem die App und ihre Restdateien im Papierkorb liegen, führt AppPad `brew uninstall --cask` für ihren Cask aus. Ohne Homebrew oder bei Apps, die kein Cask sind, ändert sich nichts.
- Kann Homebrew den Vorgang nicht selbst abschließen (z. B. wenn der Cask ein Administratorpasswort benötigt), zeigt AppPad den im Terminal auszuführenden Befehl samt Taste zum Kopieren an.

#### Workflows
- Im Workflow-Panel beginnt das Ergebnis eines eingegebenen Arguments jetzt mit einem grünen Häkchen, wenn es gültig ist, und mit einem roten Kreuz, wenn nicht.

### Geändert
- Beim Wechsel vom Launchpad zum Zwischenablage- oder Workflow-Panel wird der Schatten des Panels jetzt während der Überblendung eingeblendet statt erst danach.
- Panel-Schatten werden von AppPad gezeichnet und bleiben außerhalb des Panels. Mit transparentem Hintergrund sehen das Zwischenablage- und das Workflow-Panel jetzt genau wie das Launchpad aus – mit derselben Unschärfe und Transparenz und ohne zusätzliche Abdunklung.
- Workflow-Panel: Ein gültiges Argument-Ergebnis wird in der normalen Textfarbe statt in Grün angezeigt; ein ungültiges bleibt rot.
- Wird im Menüleistenmenü Launchpad, Zwischenablage oder Workflows gewählt, während ein anderes Panel geöffnet ist, erfolgt der Wechsel jetzt genauso wie mit ⌘⇧J / ⌘⇧K.

### Behoben
- Beim Wechsel zwischen Zwischenablage- und Workflow-Panel mit ⌘⇧J / ⌘⇧K konnte es kurz flackern.
- Beim Öffnen eines Panels über die Menüleiste, während ein anderes geöffnet war, war kurz der Schreibtisch zu sehen.

## v1.0.7

### Hinzugefügt

#### KI-Assistenten (MCP)
- Claude, Cursor und andere MCP-Clients können deine Workflows auflisten und ausführen und dabei wie im Workflow-Panel ein Argument übergeben. Die Ergebnisse gehen an die KI statt als Mitteilungen.
- KI-Assistenten können auch Workflows für dich schreiben. Jeder neue oder geänderte Workflow wird vollständig angezeigt, einschließlich der Skripte, und erst gespeichert, nachdem du auf „Installieren“ klickst.
- Ausführungen nutzen dieselben Bestätigungen und Berechtigungsabfragen wie das Workflow-Panel. Deaktivierte Workflows bleiben verborgen.
- Neuer Tab „KI-Assistenten (MCP)“ in den Einstellungen, unterhalb von „Workflows“: standardmäßig aktiviert, zeigt den Verbindungsstatus und bietet sofort kopierbare Einrichtungen für Claude Desktop, Cursor und Claude Code.
- Läuft AppPad nicht, startet der KI-Client es im Hintergrund, ohne das Launchpad zu öffnen.

## v1.0.6

### Hinzugefügt

#### Launchpad
- Die Suche behält Ordner bei: Eine App in einem Ordner wird jetzt als ihr Ordner angezeigt. Öffne ihn per Klick oder ↩; die passende App wird hervorgehoben, und ein weiteres ↩ öffnet sie.
- Suchergebnisse lassen sich ziehen: Ziehe eine App aus dem Panel ins Dock oder in den Finder.
- Ordner beim Suchen erstellen: Lege eine App langsam auf ein anderes Ergebnis, um einen neuen Ordner zu erstellen, oder auf einen Ordner, um sie hinzuzufügen. Apps, die aus einem in den Ergebnissen geöffneten Ordner gezogen werden, lassen sich genauso ablegen. Halte am Rand des Panels inne, um zur nächsten oder vorherigen Ergebnisseite zu blättern.

### Geändert
- Bleibt in einem Ordner nur eine App übrig, wächst diese App jetzt langsam aus dem Ordner heraus, statt plötzlich zu erscheinen.
- Beim Suchen bleiben der geöffnete Ordner, die Ergebnisseite und die Auswahl erhalten, wenn sich die Anordnung ändert (Umsortieren in einem Ordner, Umbenennen, Deinstallieren), und die Ergebnisse behalten nach dem Zusammenführen ihre Reihenfolge, statt neu sortiert zu werden.

### Behoben
- Ein Klick während einer Ablegeanimation (z. B. auf einen Ordner, der noch entsteht) konnte das Launchpad schließen.

## v1.0.5

### Hinzugefügt

#### Automatische Updates
- AppPad hält sich jetzt selbst auf dem neuesten Stand. Jeden Tag um 4:00 Uhr sucht es nach einer neuen Version, lädt sie im Hintergrund und installiert sie, sobald kein Panel geöffnet ist; danach startet es unauffällig neu, ohne das Launchpad zu öffnen.
- Prüfung verpasst, weil der Mac im Ruhezustand oder ausgeschaltet war? AppPad holt sie kurz nach dem Aufwachen nach und versucht es alle 30 Minuten erneut, falls das Netzwerk noch nicht bereit ist.
- Neuer Bereich „Updates“ unter Einstellungen › Über: automatische Updates ein- oder ausschalten (standardmäßig ein), Prüfzeit wählen, letzte Prüfung sehen und jetzt prüfen.
- „Nach Updates suchen …“ im Menüleistenmenü.
- Wartet ein Update, während du in den Einstellungen bist, installiert „Neu starten und aktualisieren“ es sofort.
- Updates werden vor der Installation mit einer EdDSA-Signatur überprüft.

### Geändert
- Einstellungen › Über führt Sparkle unter den Danksagungen auf.

### Hinweis
- Versionen vor 1.0.5 können sich nicht selbst aktualisieren: Installiere 1.0.5 einmalig aus der DMG oder mit `brew upgrade --cask apppad`; spätere Versionen kommen dann automatisch.

## v1.0.4

### Hinzugefügt
- Gesicherte Clips: Bei Texteinträgen lässt sich jetzt neben dem Namen auch der Inhalt bearbeiten. Klicke auf den Text, um den Editor zu öffnen; ⌘↩ sichert, Esc bricht ab. Eine Bearbeitung, die einen anderen Eintrag duplizieren würde, wird abgelehnt.

### Geändert
- Gesicherte Clips: Die Taste „Kopieren“ wird nach erfolgreichem Kopieren kurz zu einem grünen Häkchen; die Zeilenhöhe bleibt gleich.

### Behoben
- Gesicherte Clips: Das Kopieren eines Eintrags ändert dessen Quell-App nicht mehr auf AppPad. Das Kopieren zählt jetzt als Nutzung, wie das Einsetzen aus dem Zwischenablage-Panel, und verschiebt den Eintrag an den Anfang des Verlaufs.

## v1.0.3

### Hinzugefügt

#### Zwischenablage
- Neuer Tab „Gesicherte Clips“ in den Einstellungen zum Durchsuchen und Verwalten der gesicherten Sammlung: Symbol der Quell-App, Name, zweizeilige Vorschau und Datum für jeden Eintrag, mit den Tasten „Kopieren“ und „Entfernen“.
- Gesicherte Einträge können einen Namen haben. Namen sind sowohl in den Einstellungen als auch im Zwischenablage-Panel durchsuchbar, und benannte Einträge zeigen ihren Namen in der Liste fett an.
- ⌘↩ auf einem beliebigen Eintrag der Zwischenablage öffnet ihn unter Einstellungen › Gesicherte Clips, mit dem Namensfeld bereit zur Eingabe; nicht gesicherte Einträge werden zuerst gesichert. Auch über das Kontextmenü verfügbar („In Gesicherte Clips bearbeiten“).

#### Backup & Wiederherstellung
- Backups enthalten jetzt die Namen der Einträge. Ältere Backups werden wie bisher wiederhergestellt; beim Zusammenführen bleibt ein auf diesem Mac bereits vergebener Name erhalten.

### Geändert
- Zwischenablage: Einträge werden mit ⌘⇧⌫ gelöscht (bisher ⌘⌫), sodass ⌘⌫ im Suchfeld wieder bis zum Zeilenanfang löscht.
- Zwischenablage: „Im Finder anzeigen“ wurde von ⌘↩ auf ⌘⇧↩ verlegt.

## v1.0.2

### Hinzugefügt

#### Workflows
- Neue Option „Vor dem Ausführen fragen“ im Workflow-Editor: Vor dem Ausführen erscheint eine Bestätigung, egal ob der Workflow im Workflow-Panel oder in den Einstellungen gestartet wird.
- Im Workflow-Panel öffnet sich die Bestätigung innerhalb des Panels: ↩ führt aus, Esc bricht ab, andere Tasten werden ignoriert. Ein gehaltenes oder schnell wiederholtes ↩ bestätigt nie.
- Das Workflow-Format erhält ein optionales Feld `"confirm": true`; bestehende Dateien ohne dieses Feld laufen wie bisher.

### Geändert
- Der integrierte Workflow „Alle Apps beenden“ (v1.4) fragt jetzt nach einer Bestätigung, sodass Tab oder ↩ im Workflow-Panel nicht mehr versehentlich alle Apps beenden können.

## v1.0.1

### Hinzugefügt

#### Backup & Wiederherstellung
- Neuer Tab „Backup“ in den Einstellungen: in eine einzelne `.apppadbackup`-Datei exportieren und auf diesem oder einem anderen Mac wiederherstellen.
- Auswählen, was enthalten sein soll: App-Kurzbefehle (plus die Kurzbefehle für Workflows, Zwischenablage und Fenster), die Launchpad-Anordnung mit Rastergröße, installierte Workflows (mit Symbolen, Panel-Kurzbefehlen und Ein/Aus-Status), Verlauf der Zwischenablage und die gesicherte Sammlung.
- Die Wiederherstellung zeigt den Inhalt eines Backups, bevor etwas geändert wird; wähle die wiederherzustellenden Teile und ob mit dem Vorhandenen zusammengeführt oder es ersetzt werden soll.
- Beim Zusammenführen wird Fehlendes ergänzt: Neuere Workflow-Versionen ersetzen ältere, und Einträge der Zwischenablage werden nach Inhalt abgeglichen, sodass nichts doppelt vorkommt.
- Die Launchpad-Anordnung wird immer ersetzt; auf diesem Mac nicht installierte Apps werden übersprungen, und Apps, die nicht im Backup sind, werden am Ende hinzugefügt.
- Schlüsselbund-Geheimnisse und „Immer erlauben“-Berechtigungen werden nie in ein Backup geschrieben; wiederhergestellte Workflows fragen bei der ersten Ausführung erneut nach Berechtigungen.

## v1.0.0

Erste öffentliche Version. Erfordert macOS 26 Tahoe oder neuer (Universal: Apple Silicon + Intel).

### Hinzugefügt

#### Launchpad
- Das klassische Launchpad ist zurück auf macOS 26+, mit der vertrauten Standardanordnung (weniger genutzte System-Apps im Ordner „Andere“ gruppiert).
- Öffnen per Vier-Finger-Zusammenziehen, über die Menüleiste oder per Klick auf AppPad im Dock (erneuter Klick schließt). Ein Klick bricht die Zusammenzieh-Animation jederzeit ab.
- Blättern per Zwei-Finger-Streichen; Seitenanzeige als Punkte oder Zahlen, antippbar und per Ziehen durchsuchbar mit einer Liquid-Glass-Lupe.
- Sofortsuche wie beim Launchpad unter macOS 15; Ergebnisse sortiert danach, wie oft und wie kürzlich du jede App verwendest.
- Bearbeitungsmodus durch langes Drücken auf ein App-Symbol oder Halten von ⌥ Option: zum Umsortieren ziehen, Apps aufeinander ablegen, um Ordner zu erstellen. Ordner können sich über mehrere Seiten erstrecken.
- Integrierte saubere Deinstallation: Lösche eine App im Bearbeitungsmodus, und AppPad entfernt auch ihre Restdateien.
- Die Fenstergröße folgt dem Bildschirm mit getrennten Prozentwerten für Breite und Höhe; in voller Größe kann es die Menüleiste überdecken und bleibt von der Notch frei.
- Öffnet sich auf dem Bildschirm unter dem Mauszeiger (optional) und bleibt auf dem Space, auf dem es geöffnet wurde, wie das Original-Launchpad.

#### Zwischenablage
- Verlauf der Zwischenablage für Texte und Bilder, dauerhaft gespeichert; Bilder bleiben erhalten, auch wenn die Originaldatei gelöscht wird.
- Gesicherte Sammlung für häufig genutzte Einträge – „Gesichert“ neben dem Suchfeld umschalten; gesicherte Einträge stehen in der Suche an erster Stelle.
- Öffnen mit ⌘. (gesicherte Sammlung: ⌘⌥.), Einsetzen mit ⌘1–⌘0, Vorschaubereich rechts.
- Symbol der Quell-App bei jedem Eintrag, Filter-Chips für deine meistgenutzten Apps und Suchsyntax `AppName::`.
- ⌘↩ zeigt den Quellordner eines Bildes im Finder.
- Verlauf nach Alter bereinigen (letzte Stunde, Tag, Woche … über ein Jahr), ohne die gesicherte Sammlung anzutasten.

#### Workflows
- Workflow-Panel (⌘Space), das Apple-Kurzbefehle, AppleScript und Shell-Skripte ausführt und Apps aus derselben Suche startet.
- Argumente: nach dem ersten Leerzeichen eingeben, z. B. `Set-Timer 10:00`. Tab vervollständigt den ausgewählten Eintrag.
- Integrierte Workflows: Papierkorb entleeren, Timer stellen, Wecker stellen, Lautstärke einstellen, Stummschalten, Alle Apps beenden und ein Rechner mit wissenschaftlicher Notation.
- Berechtigungssystem mit echter Sandbox für Shell- und AppleScript-Workflows: Einmal erlauben / Nicht erlauben / Immer erlauben.
- Workflows aus JSON-Dateien oder Links importieren, mit eindeutigen IDs, Revisionen und mehrsprachigen Namen.
- Mitteilungen bei Erfolg und Fehler pro Workflow.
- Apps und Workflows teilen sich ein gemeinsames Nutzungsranking.

#### Fenstersteuerung
- ⌃⌥← / ⌃⌥→ links / rechts andocken, im Wechsel ½ → ⅓ → ⅔.
- ⌃⌥↩ maximieren, ⌃⌥⌫ wiederherstellen, ⌃⌥⌘↑ / ⌃⌥⌘↓ auf den vorherigen / nächsten Bildschirm verschieben.
- Alle Kurzbefehle sind anpassbar.

#### App-Kurzbefehle
- Globale Tastaturkurzbefehle zum Öffnen beliebiger Apps, mit einer App-Liste von A–Z und Konflikterkennung.

#### Erscheinungsbild & Allgemein
- Suchfeld, Seitenanzeige und Einstellungs-Tabs in Liquid Glass.
- Design: Automatisch / Hell / Dunkel.
- Hintergründe: Weiß, Hellgrau, Dunkelgrau, Hintergrundbild oder eigene Farbe, jeweils mit eigener Transparenz und Unschärfe für helles und dunkles Design. Zwischenablage- und Workflow-Panel können dem Launchpad-Hintergrund folgen.
- ⌘⇧J / ⌘⇧K wechselt mit einer fließenden Überblendung zwischen Launchpad, Zwischenablage und Workflows.
- Nur in der Menüleiste (kein Dock-Symbol, außer du fixierst es), Start beim Anmelden.
- Optionaler Wechsel zur Eingabequelle ABC beim Öffnen jedes Panels.
- Einstellbares Verhalten von Esc (sofort schließen oder zuerst die Suche leeren).
- Lokalisiert in 10 Sprachen: English, Deutsch, Español, Français, Italiano, 日本語, 한국어, Nederlands, 简体中文, 繁體中文.

#### Vertrieb
- Mit Developer ID signiert und von Apple notariell beglaubigt.
- Installation mit Homebrew: `brew tap umindhub/tap && brew trust umindhub/tap && brew install --cask apppad`.
