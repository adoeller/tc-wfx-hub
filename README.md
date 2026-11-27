# WFX Hub

Version **0.1.1**.

WFX Hub ordnet andere Total-Commander-Dateisystemplugins in einer eigenen
Root-Ebene und verschachtelten virtuellen Ordnern. Es lädt die Originale an
ihrem vorhandenen Pfad; ihre Dateien und TCs normale Registrierungen werden
dabei nicht verändert.

## Verwendung

Die Installation in Total Commander erfolgt ausschließlich manuell durch den
Nutzer. `pluginst.inf` liegt für TCs Paketinstallation bereit. Beim Zusammenstellen
eines Installationsarchivs diese Datei direkt auf die oberste Archivebene legen,
zusammen mit beiden WFX-Dateien, beiden Hilfsprozessen und dem Ordner `languages`.
Das vorhandene Archiv wird nicht automatisch aktualisiert.

Die INF registriert `wfx_hub.wfx`; das gleichnamige `.wfx64` ist die 64-Bit-Variante.
Vorgeschlagener Installationsordner: `plugins\wfx\wfx_hub`. Beschreibungen:
Englisch, Deutsch, Russisch und Ukrainisch. Die INF verwendet ANSI/Windows-1251
ohne BOM; die englischen und deutschen Zeilen sind ASCII, die kyrillischen
Zeilen verwenden die Codepage ihrer TC-Sprachdateien. Eine produktive
`wfx_hub.ini` gehört nicht ins Installationspaket.

Je Architektur diese Dateien zusammen belassen:

| Total Commander | Plugin | Hilfsprozess |
|---|---|---|
| 32 Bit | `wfx_hub.wfx` | `wfx_hub_host.exe` |
| 64 Bit | `wfx_hub.wfx64` | `wfx_hub_host64.exe` |

Zusätzlich den Ordner `languages` mitführen. Bei Updates gehören WFX-DLL und
Helper aus demselben Build zusammen. Der Hub-Eintrag heißt standardmäßig
`WFX Hub`. Der virtuelle Befehlseintrag `@WFX Hub` öffnet die Einstellungen
mit Enter, Doppelklick oder F3;
auch der Properties-Aufruf auf der Hub-Root öffnet sie.
Der Eintrag wird ohne Systemattribut und damit ohne dessen Ausrufezeichen-Overlay
angezeigt. Er besitzt keinen kopierbaren Inhalt: Auch ein Einzel-Download dieses
Befehlseintrags öffnet die Einstellungen, ohne eine Datei zu erzeugen. TC bietet
dem WFX dafür kein separates F3-Flag. Mehrfachkopien und Verschieben öffnen
die Einstellungen nicht.

In den Einstellungen gewünschte WFX per Checkbox aktivieren. Neue Funde sind
immer deaktiviert. OK speichert, Abbrechen verwirft alle Änderungen einschließlich
eines erneuten Suchlaufs. Aktivierte Plugins erscheinen zunächst auf der Root.

- **F7** erzeugt virtuelle Ordner; Unterordner sind möglich.
- **Eigenschaften / Alt+Enter** auf einem eigenen virtuellen Ordner öffnet die
  Auswahl seines Ordnerbilds.
- **F6, Umbenennen und Drag-and-drop im Modus Verschieben** ändern die Hierarchie.
  Bei linkem Ziehen in TC dafür **Umschalt/Shift** gedrückt halten; normales
  Ziehen ist laut TC-Hilfe ein Kopiervorgang.
  Die Original-DLLs bleiben an ihrem Ort.
  Auch TCs rekursiver Ordner-Verschiebeablauf verschiebt die WFX-Zuordnung
  samt Unterbaum und Ordnerbildern; die Plugin-Inhalte werden dafür nicht kopiert.
- **F5/Kopieren** virtueller Ordner und WFX-Einträge wird zunächst nicht unterstützt.
  Auch beim rekursiven Kopier-Fallback entstehen keine leeren virtuellen Zielordner;
  die WFX-Zuordnung an der Quelle bleibt erhalten.
  Reguläre Dateien können nicht in die eigene virtuelle Ebene hochgeladen werden.
- **Entfernen** eines WFX-Eintrags fragt nach und deaktiviert ausschließlich das
  Plugin. Seine Zuordnungen bleiben gespeichert.
- **Entfernen** eines virtuellen Ordners fragt nach, blendet den gesamten
  Teilbaum aus und deaktiviert enthaltene WFX. Die Struktur bleibt gespeichert.
  Beim Aktivieren eines WFX erscheinen dessen bisherige Einträge samt benötigtem
  Ordnerpfad wieder. Andere deaktivierte WFX bleiben verborgen. F7 mit dem Namen
  eines archivierten Ordners stellt dessen Ordnerstruktur wieder her, ohne WFX
  zu aktivieren. Nein lässt die Hierarchie unverändert.

Innerhalb eines eingebundenen WFX arbeiten Dateioperationen und dessen eigene
Dialoge auf seinen wirklichen Inhalten. Ein solcher innerer Löschvorgang wird
an das WFX weitergegeben; die Deaktivierungsregel gilt für unsere Ordnerebene.
Direktes RenMov zwischen unterschiedlichen WFX wird nicht angeboten; normale
TC-Transfers können über Download/Upload erfolgen.

## Eigene Ordnerbilder

Bei einem eigenen virtuellen Ordner Eigenschaften öffnen (Alt+Enter), dann eine
PNG-/ICO-Datei oder eine DLL auswählen. DLLs, EXE-Dateien und WFX können mehrere
eingebettete Icons enthalten: Die Bildliste zeigt eine Vorschau der vorhandenen
Ressourcen; das gewünschte Icon anklicken und mit OK übernehmen.

Erst OK importiert das Bild. PNG und eigenständige ICO werden bytegleich kopiert;
aus einer DLL wird nur das gewählte Gruppenicon als eigenständige ICO mit seinen
Bildgrößen extrahiert. Das Lesen der DLL-Ressourcen führt deren Programmcode
nicht aus. Die ursprünglichen Dateien werden nicht verändert und werden nach
dem Import nicht mehr benötigt.

Die Kopien liegen unter **`assets` direkt neben `wfx_hub.wfx` / `wfx_hub.wfx64`**,
auch wenn die eigene INI anderswo liegt. `[Node.N] Icon=` speichert nur eine
relative Zuordnung wie `assets\<SHA-256>.png`. Identische Kopien werden gemeinsam
verwendet; vorhandene Asset-Dateien werden nicht überschrieben.

Verschieben, Archivieren und Wiederherstellen des Ordners erhält sein Bild.
Abbrechen lässt Bild und Einstellungen unverändert. „Standardbild“ setzt die
Zuordnung zurück; bereits importierte Dateien bleiben im Assets-Ordner erhalten.
Fehlende oder beschädigte Bilder verwenden bei der Anzeige das Standardicon.
Die Eigenschaften und Bilder innerhalb fremder WFX bleiben bei deren Original.

Die Bildauswahl folgt Sprache, Theme und DPI-Einstellung des Hubs. Eingabebilder
sind auf 32 MiB und 4096 Pixel je Seite begrenzt; die Anzeige rendert bis 512 Pixel
mit erhaltenem Seitenverhältnis und Transparenz.

## Hub- und Original-Pluginicons

WFX Hub besitzt ein eigenes Hub-Icon und ein passendes Einstellungs-Zahnrad für
`@WFX Hub` und das Einstellungsfenster. Die mehrgrößigen ICOs sind in der DLL
eingebettet; dafür müssen keine zusätzlichen Bilddateien installiert werden.
Editierbare SVG-Quellen und Vorschauen liegen im Projekt unter `icons/`.

Aktivierte WFX-Einträge übernehmen ihr ursprüngliches erstes DLL-Icon, genauso
wie der direkte TC-Netzwerkeintrag. Das geschieht als reines Ressourcenlesen,
ohne das fremde WFX dafür zu initialisieren. Enthält seine DLL kein Icon, wird
sein Root-Iconcallback als Fallback verwendet.

Innerhalb eines WFX kommen Datei- und Ordnericons aus dessen Iconcallback.
ANSI-/Unicode-Cachekennungen werden weitergereicht und pro Plugin getrennt;
gleiche Kennungen verschiedener WFX können sich dadurch nicht überschreiben.
Alpha-Transparenz sowie Farb-/AND- und Monochrom-/XOR-Masken bleiben erhalten.
Verzögerte Abfragen folgen dem Vergleich mit WFX Isolate: ein unzulässiges
Delayed-Ergebnis im Hintergrund wird einmal auf dem Helper-Hauptthread ohne
Background-Flag wiederholt. Eigene HICONs werden bei DPI-Wechsel und Schließen
freigegeben. Das Isolate-Projekt ist weiterhin keine Laufzeitabhängigkeit.

## Erkennung und INIs

Die Suche läuft ausschließlich rekursiv unter `%COMMANDER_PATH%\plugins\wfx`.
`.wfx` und `.wfx64` desselben Basisnamens werden zu einem Plugin zusammengefasst.
Verzeichnisumleitungen/Junctions werden nicht verfolgt. Eine Registrierung in
TC ist nicht erforderlich. Der Zustand der normalen TC-Registrierung steuert
die unabhängige Aktivierung im Hub nicht.

Die laufende TC-Instanz liefert `%COMMANDER_INI%` als tatsächliche Haupt-INI.
Aus deren `[FileSystemPlugins]` werden Namen und Registrierungen gelesen.
`RedirectSection=0`, `RedirectSection=1` mit `[Configuration] AlternateUserIni`
sowie konkrete Pfade werden ausgewertet, einschließlich Umgebungsvariablen und
relativer Pfade zur Haupt-INI. **Nach TCs Originalhilfe gelten Umleitungen nur
in der Haupt-INI; sekundäre RedirectSection-Einträge werden ignoriert.** Die
GUI zeigt Haupt-INI und tatsächlich verwendete WFX-Sektionsdatei an.
Die Konfigurationsdateien fremder WFX werden für die Erkennung nicht ausgewertet.

Der Hub liest vorhandenes `wfx_hub.ini` neben seiner DLL bevorzugt. Ohne diese
Datei verwendet er `wfx_hub.ini` im Verzeichnis des von TC gelieferten
`FsSetDefaultParams.DefaultIniName`. Ohne solche Defaultparameter bleibt der
eigene DLL-Ordner der Fallback. Die GUI und Hierarchieaktionen speichern atomar
über eine temporäre Datei und vorherige Validierung. Die Referenzdatei
`wfx_hub_default.ini` wird zur Laufzeit nicht gelesen.

Die Original-WFX werden erst bei Bedarf jeweils in einem eigenen Hilfsprozess
initialisiert. Modulpfad, DLL-Suche und dessen Arbeitsverzeichnis zeigen auf den
Originalordner. Eine vorhandene `<Originalbasisname>.ini` dort erhält Vorrang
bei der Weitergabe der Defaultparameter; sonst bleibt TCs Default-INI-Pfad.
Feste eigene INI-Namen und benachbarte Ressourcen des Originals bleiben erreichbar.
Eine gleichzeitig direkt in TC geladene Instanz erhält ihre eigene Initialisierung.

## Sprache, Theme und DPI

Sprache: automatisch (Standard), Deutsch, Englisch, Russisch oder Ukrainisch.
Automatisch wird TCs `LanguageINI` berücksichtigt; eine leere Einstellung
bedeutet TCs eingebautes Englisch. Ohne TC-INI wird die Windows-Sprache verwendet.
Fehlende Sprachen und einzelne fehlende Texte fallen auf Englisch zurück.

Neue Sprache hinzufügen: `languages/en.lng` als `<BCP-47-Sprachcode>.lng` kopieren,
in UTF-8 speichern, `[Language] Name` und `[Strings]` übersetzen. Der Dateiname
liefert die Sprachkennung; keine Codeänderung oder zentrale Registrierung nötig.

Theme: automatisch (Standard), hell oder dunkel. Automatisch liest der Dialog
beim Öffnen TCs tatsächlich geltende `[Configuration] DarkMode`-Einstellung:
0=hell, 1=Windows-App-Theme, 2=dunkel. Ohne TC-INI gilt Windows. WFX hat keinen
WLX-`ListSendCommand`-Theme-Callback. Schrift und Layout verwenden Windows-DPI
und die System-Dialogschrift; DPI-Wechsel erstellen Fonts und Layout neu.

## Schnittstelle und Grenzen

Basis: [offizielles WFX-SDK](https://ghisler.github.io/WFX-SDK/fsplugin.h.htm).
ANSI- und Unicode-Plugins, Listen-/Suchhandles, Get/Put, RenMov, Attribute,
Zeitstempel, Ausführen/Properties, Symlink-Rückgaben, Request-, Progress-, Log-
und Crypt-Callbacks werden weitergereicht. Suchhandles bleiben an ihr Backend
und seine Prozessgeneration gebunden. Fremde Remote-Pfade unterhalb des Mounts
werden unverändert weitergegeben. Rekursive Operationen, die in unserer
virtuellen Ebene beginnen, dürfen keine echten Backendinhalte löschen oder
herunterladen; dazu wird TCs dokumentierte Status-Klammer verwendet.

Content-Felder werden mit Plugin-Präfix zusammengeführt. Ihre Indizes bleiben
während einer DLL-Lebensdauer stabil, auch beim Deaktivieren. Eine fremde
Default-Spaltenansicht kann nicht pro Verzeichnis als globale Hub-Defaultansicht
ausgegeben werden. Hintergrundtransfers werden nicht beworben; konkurrierende
oder reentrante Aufrufe werden mit einem Fehler statt einer Blockierung beantwortet.
Der Hub ist ein normales Dateisystemplugin, kein temporäres lokales Dateipanel.
Die internen Grenzen betragen 256 Plugins, 1024 Hierarchieeinträge einschließlich
archivierter Einträge und 512 Content-Felder mit maximal 128 Feldern je WFX.

Icons und Vorschaubilder werden als begrenzte DIB-Daten übertragen und im
TC-Prozess neu erzeugt, maximal 512×512. Keine fremden GDI-Handles über die
Prozessgrenze. Geänderte Icon-Cachekennungen bleiben innerhalb ihres Backend-
Namensraums erhalten.
Große oder nicht unterstützte Bilder verwenden TCs Fallback.

Passwörter bleiben flüchtig in IPC-Puffern. Getrennte Namensräume verhindern
Kollisionen zwischen WFX im Hub. Bereits unter einer direkten TC-Registrierung
gespeicherte TC-Masterpasswort-Einträge werden nicht automatisch übernommen;
das Original kann erneut nach Zugangsdaten fragen. Original-INI-Dateien werden
weiterhin durch das Original selbst verwaltet.

Ein Helperfehler beendet den betreffenden Aufruf ohne automatische Wiederholung
einer Mutation. Der nächste Aufruf kann den Helper neu starten. Zeitlimits sind
derzeit fest: Initialisierung 15 s, Aufruf-Inaktivität 120 s, geordnetes Beenden
3 s; sichtbare Dialoge und Callbacks erlauben Nutzereingaben. Der normale
Unloading-Hook beendet Helper geordnet; beim tatsächlichen DLL-Detach schließt
ein kurzer Fallback die Job-Handles ohne Warten unter dem Loader Lock.
Vom Original gestartete Kindprozesse können zum selben Job gehören und beim
Beenden des Helpers mitbeendet werden. Eine weitere Hub-/Isolate-Wrapperinstanz
als Backend wird zur Vermeidung rekursiver Wrapperketten abgewiesen.

## Bauen und testen

Native C-/WinAPI-Implementierung ohne LCL. Daher Zig C statt Lazarus als
Buildwerkzeug, für Win32 und Win64 gleichwertig:

Die gemeinsame Datei-/Produktversion von Plugin und Hilfsprozess steht in
`src/hub_version.h`; `pluginst.inf` führt dieselbe Versionsnummer für den
Installationsdialog.

```powershell
& .\build.ps1 -Tests
& .\test\run-tests.ps1 -SkipBuild
```

Die Tests erzeugen ausschließlich isolierte DLL-/INI-Kopien und synthetische
Testdaten unter `test`. Getestete Builds, Ergebnisse und verbleibende Grenzen
stehen in `STATUS.md`. Installierte Plugins, produktive TC-Konfiguration und
Archive werden durch Build oder Tests nicht ersetzt.
